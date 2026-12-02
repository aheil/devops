# Traefik Schritt-für-Schritt-Übungen

In diesen Übungen setzen Sie die Inhalte der [Traefik-Vorlesung](./) praktisch um. Sie beginnen mit einem einzelnen Dienst hinter Traefik und bauen daraus schrittweise einen kleinen Stack mit mehreren Diensten, HTTPS, Middlewares und Lastverteilung.

## Voraussetzungen

* Docker und Docker Compose (Plugin `docker compose`), siehe [Docker-Compose-Einheit](../docker-compose/)
* `curl`
* Die Ports 80, 443 und 8080 sind auf Ihrem Rechner frei

Prüfen Sie die Installation:

```sh
docker --version
docker compose version
```

Legen Sie ein Arbeitsverzeichnis an:

```sh
mkdir -p traefik-lab
cd traefik-lab
```

**Hinweis zu Hostnamen:** Die Übungen verwenden Namen wie `whoami.localhost`. Diese werden von den meisten Systemen automatisch auf `127.0.0.1` aufgelöst. Falls `curl` den Namen nicht auflöst, verwenden Sie stattdessen:

```sh
curl -H "Host: whoami.localhost" http://127.0.0.1/
```

Auf Windows können Sie alle Befehle in Git Bash oder WSL ausführen.

{% hint style="info" %}
Starten Sie `curl` unter Windows mit `curl.exe`
{% endhint %}

***

## Aufgabe 1: Traefik starten und das Dashboard ansehen

### Schritt 1: Compose-Datei anlegen

Erstellen Sie `docker-compose.yml`:

```yaml
services:
  traefik:
    image: traefik:v3
    command:
      - --api.insecure=true
      - --providers.docker=true
      - --providers.docker.exposedbydefault=false
      - --entrypoints.web.address=:80
    ports:
      - "80:80"
      - "8080:8080"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
```

### Schritt 2: Starten

```sh
docker compose up -d
```

### Lassen Sie sich den laufenden Container anzeigen

```bash
docker container ls 
```

<div align="left"><figure><img src="../.gitbook/assets/Bildschirmfoto 2026-12-02 um 11.13.03.png" alt=""><figcaption></figcaption></figure></div>

Prüfen Sie das Log File des Containers&#x20;

```bash
docker logs {container-id}
```

### Prüfen

* Öffnen Sie `http://localhost:8080/dashboard/` im Browser. Sie sehen das Traefik-Dashboard.
* `curl -i http://localhost/` liefert `404 page not found`.

**Fragen:** Warum liefert Port 80 einen 404-Fehler und nicht etwa „Connection refused“? Welche EntryPoints zeigt das Dashboard an?

***

## Aufgabe 2: Ersten Dienst veröffentlichen

Ergänzen Sie unter `services:` einen zweiten Dienst:

```yaml
  whoami:
    image: traefik/whoami
    labels:
      - traefik.enable=true
      - traefik.http.routers.whoami.rule=Host(`whoami.localhost`)
      - traefik.http.routers.whoami.entrypoints=web
```

```sh
docker compose up -d
curl http://whoami.localhost/
```

### Prüfen

Die Antwort enthält Zeilen wie `Hostname:`, `IP:` und die Anfrage-Header, darunter `X-Forwarded-For` und `X-Forwarded-Host`.

**Fragen:**

* Der `whoami`-Dienst hat keinen Eintrag `ports:`. Warum ist er trotzdem erreichbar?
* Welche `X-Forwarded-*`-Header hat Traefik hinzugefügt, und wofür braucht eine Anwendung sie?
* Suchen Sie den Router `whoami@docker` im Dashboard. Welcher Service ist ihm zugeordnet?

***

## Aufgabe 3: Opt-in verstehen

Ergänzen Sie einen dritten Dienst **ohne** `traefik.enable=true`:

```yaml
  hidden:
    image: traefik/whoami
    labels:
      - traefik.http.routers.hidden.rule=Host(`hidden.localhost`)
```

```sh
docker compose up -d
curl -i http://hidden.localhost/
```

### Prüfen

Die Antwort ist `404`. Der Router taucht im Dashboard nicht auf.

**Änderung:** Fügen Sie `traefik.enable=true` hinzu, starten Sie neu und prüfen Sie erneut. Entfernen Sie den Dienst `hidden` anschließend wieder.

**Frage:** Welches Risiko entstünde mit `exposedbydefault=true` in einem Stack, der auch eine Datenbank enthält?

***

## Aufgabe 4: Routing nach Pfad

Ein Frontend und eine API sollen unter demselben Hostnamen laufen.

### Schritt 1: Frontend anlegen

```sh
mkdir -p site
echo "<h1>Frontend</h1>" > site/index.html
```

Ergänzen Sie:

```yaml
  frontend:
    image: nginx:alpine
    volumes:
      - ./site:/usr/share/nginx/html:ro
    labels:
      - traefik.enable=true
      - traefik.http.routers.frontend.rule=Host(`app.localhost`)
      - traefik.http.routers.frontend.entrypoints=web

  api:
    image: traefik/whoami
    labels:
      - traefik.enable=true
      - traefik.http.routers.api.rule=Host(`app.localhost`) && PathPrefix(`/api`)
      - traefik.http.routers.api.entrypoints=web
```

### Schritt 2: Testen

```sh
docker compose up -d
curl http://app.localhost/
curl http://app.localhost/api/users
```

### Prüfen

* `/` liefert `<h1>Frontend</h1>`.
* `/api/users` liefert die `whoami`-Ausgabe. Achten Sie auf die Zeile `GET /api/users HTTP/1.1`.

**Frage:** Beide Router passen auf `app.localhost/api/users`. Warum gewinnt der API-Router?

***

## Aufgabe 5: Middleware – Präfix entfernen

Die API soll den Pfad ohne `/api` sehen. Ergänzen Sie die Labels des Dienstes `api`:

```yaml
      - traefik.http.middlewares.api-strip.stripprefix.prefixes=/api
      - traefik.http.routers.api.middlewares=api-strip
```

```sh
docker compose up -d
curl http://app.localhost/api/users
```

### Prüfen

Die Anfragezeile in der Antwort lautet jetzt `GET /users HTTP/1.1`. Zusätzlich enthält die Antwort den Header `X-Forwarded-Prefix: /api`.

**Frage:** Wozu könnte eine Anwendung den Header `X-Forwarded-Prefix` nutzen, zum Beispiel beim Erzeugen von Links?

***

## Aufgabe 6: HTTPS und Weiterleitung

### Schritt 1: EntryPoint ergänzen

Erweitern Sie die `command`-Liste von Traefik:

```yaml
      - --entrypoints.websecure.address=:443
      - --entrypoints.web.http.redirections.entrypoint.to=websecure
      - --entrypoints.web.http.redirections.entrypoint.scheme=https
```

Ergänzen Sie bei `ports:` den Eintrag `"443:443"`.

### Schritt 2: Router umstellen

Ändern Sie bei `whoami`, `frontend` und `api` den EntryPoint auf `websecure` und aktivieren Sie TLS, zum Beispiel:

```yaml
      - traefik.http.routers.frontend.entrypoints=websecure
      - traefik.http.routers.frontend.tls=true
```

### Schritt 3: Testen

```sh
docker compose up -d
curl -i http://app.localhost/
curl -k https://app.localhost/
curl -kL http://app.localhost/api/users
```

### Prüfen

* Der erste Aufruf liefert einen Statuscode `301` oder `308` mit `Location: https://app.localhost/`.
* Der zweite Aufruf liefert das Frontend.
* Ohne `-k` meldet `curl` einen Zertifikatsfehler.

**Fragen:** Warum ist das Zertifikat nicht vertrauenswürdig? Wer hat es ausgestellt? (Tipp: `curl -kv https://app.localhost/ 2>&1 | grep -i issuer`) Warum würde Let's Encrypt hier nicht funktionieren?

***

## Aufgabe 7: Dashboard absichern

Das Dashboard soll nicht mehr ungeschützt auf Port 8080 laufen, sondern unter `https://traefik.localhost` mit Passwort.

### Schritt 1: Passwort-Hash erzeugen

```sh
docker run --rm httpd:alpine htpasswd -nb admin uebung
```

Die Ausgabe hat die Form `admin:$apr1$...`. Ersetzen Sie für die Compose-Datei jedes `$` durch `$$`:

```sh
docker run --rm httpd:alpine htpasswd -nb admin uebung | sed -e 's/\$/\$\$/g'
```

### Schritt 2: Traefik umkonfigurieren

* Ersetzen Sie `--api.insecure=true` durch `--api.dashboard=true`.
* Entfernen Sie `"8080:8080"` aus `ports:`.
* Ergänzen Sie beim Dienst `traefik`:

```yaml
    labels:
      - traefik.enable=true
      - traefik.http.routers.dashboard.rule=Host(`traefik.localhost`)
      - traefik.http.routers.dashboard.entrypoints=websecure
      - traefik.http.routers.dashboard.tls=true
      - traefik.http.routers.dashboard.service=api@internal
      - traefik.http.middlewares.admin-auth.basicauth.users=admin:$$apr1$$...
      - traefik.http.routers.dashboard.middlewares=admin-auth
```

Setzen Sie Ihren eigenen Hash ein.

### Prüfen

```sh
curl -k -o /dev/null -w "%{http_code}\n" https://traefik.localhost/dashboard/
curl -k -o /dev/null -w "%{http_code}\n" -u admin:uebung https://traefik.localhost/dashboard/
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/ || echo "nicht erreichbar"
```

**Erwartet:** `401`, dann `200`, dann ist Port 8080 nicht mehr erreichbar.

***

## Aufgabe 8: Lastverteilung beobachten

Skalieren Sie den Dienst `whoami` auf drei Instanzen:

```sh
docker compose up -d --scale whoami=3
for i in 1 2 3 4 5 6; do curl -sk https://whoami.localhost/ | grep Hostname; done
```

### Prüfen

Die Ausgabe zeigt abwechselnd drei verschiedene Hostnamen. Im Dashboard hat der Service `whoami` drei Server.

**Änderung:** Stoppen Sie eine Instanz mit `docker stop <container-id>` und wiederholen Sie die Schleife. Was passiert, und wie schnell reagiert Traefik?

**Frage:** Hätten Sie die Skalierung auch mit einem festen Port-Mapping wie `8081:80` beim Dienst `whoami` durchführen können? Warum nicht?

***

## Aufgabe 9: Rate Limit und Access Log

### Schritt 1: Access Log aktivieren

Ergänzen Sie bei Traefik `--accesslog=true`.

### Schritt 2: Rate Limit für die API

Ergänzen Sie beim Dienst `api`:

```yaml
      - traefik.http.middlewares.api-limit.ratelimit.average=2
      - traefik.http.middlewares.api-limit.ratelimit.burst=2
      - traefik.http.routers.api.middlewares=api-strip,api-limit
```

Die Zeile `routers.api.middlewares` ersetzt die bisherige Zeile; es darf sie nur einmal geben.

### Schritt 3: Testen

```sh
docker compose up -d
for i in $(seq 1 10); do curl -sk -o /dev/null -w "%{http_code} " https://app.localhost/api/; done; echo
docker compose logs --tail 10 traefik
```

### Prüfen

Die ersten Anfragen liefern `200`, danach erscheint `429` (Too Many Requests). Im Access Log sehen Sie zu jeder Anfrage Statuscode, Router und Ziel.

**Frage:** Welche Angriffe oder Fehlerbilder lassen sich mit einem Rate Limit abmildern, welche nicht?

***

## Zusatzaufgabe: Von der Übung zur Hausaufgabe

Die [Traefik-Hausaufgabe](hausaufgabe.md) verlangt einen vollständigen Stack mit eigener statischer Konfigurationsdatei, abgesichertem Dashboard und nachvollziehbarer Prüfung. Bereiten Sie sich vor, indem Sie:

* die `command`-Argumente aus dieser Übung in eine Datei `traefik.yml` übertragen und diese per Volume einbinden,
* eine Middleware mit Sicherheits-Headern (`headers`) definieren und mit `curl -I` prüfen, ob die Header gesetzt werden, und
* die Prüfbefehle aus diesen Übungen in einem kleinen Shell-Skript sammeln.

***

## Aufräumen

```sh
docker compose down
```

Entfernen Sie das Verzeichnis `traefik-lab` nur, wenn Sie es nicht mehr benötigen.
