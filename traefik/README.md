# Traefik

## Lernziele

Nach dieser Vorlesung können Sie:

* erklären, welche Aufgaben ein Reverse Proxy in einer Container-Umgebung übernimmt,
* die Bausteine EntryPoint, Router, Middleware und Service in Traefik einordnen,
* zwischen statischer und dynamischer Konfiguration unterscheiden,
* Container per Docker-Labels automatisch über Traefik erreichbar machen,
* Anfragen anhand von Hostnamen und Pfaden an verschiedene Dienste weiterleiten,
* HTTPS, Weiterleitungen und Zugriffsschutz mit Middlewares konfigurieren und
* Risiken beim Betrieb eines Reverse Proxys benennen.

> **Einstieg:** Sie betreiben mit Docker Compose ein Frontend, eine API und ein Monitoring-Dashboard. Alle drei möchten auf Port 80 bzw. 443 erreichbar sein. Wie lösen Sie das, ohne dass sich die Dienste gegenseitig die Ports wegnehmen – und ohne bei jedem neuen Dienst eine Konfigurationsdatei von Hand anzupassen?

***

## 1. Warum ein Reverse Proxy?

### Das Port-Problem

Aus der [Docker-Compose-Einheit](../docker-compose/) kennen Sie Port-Mappings wie `8080:80`. Jeder Port auf dem Host kann aber nur von einem Prozess belegt werden. Mit mehreren Diensten entstehen schnell Adressen wie:

```
http://server:8080   → Frontend
http://server:8081   → API
http://server:8082   → Dashboard
```

Das ist für Nutzerinnen und Nutzer unpraktisch, schwer abzusichern (jeder Port braucht eine Firewall-Regel und ein eigenes Zertifikat) und skaliert schlecht.

### Die Idee

Ein **Reverse Proxy** nimmt alle eingehenden Anfragen an einer zentralen Stelle entgegen und leitet sie anhand von Regeln an den passenden Dienst im Hintergrund weiter:

```
                         ┌──────────────┐     ┌────────────┐
 https://app.example  ──▶│              │────▶│  Frontend  │
 https://api.example  ──▶│ Reverse Proxy│────▶│  API       │
 https://app.example/ ──▶│  (Port 443)  │────▶│  Dashboard │
        monitor          └──────────────┘     └────────────┘
```

![Reverse Proxy](../.gitbook/assets/devops.02.reverseproxy.de.png)

Typische Aufgaben eines Reverse Proxys:

* **Routing:** Anfragen anhand von Hostname, Pfad oder Header an Dienste verteilen,
* **TLS-Terminierung:** HTTPS an einer Stelle anbieten, Zertifikate zentral verwalten,
* **Lastverteilung:** Anfragen auf mehrere Instanzen eines Dienstes verteilen,
* **Querschnittsfunktionen:** Authentifizierung, Rate Limiting, Header, Weiterleitungen, Logging.

**Abgrenzung:** Ein _Forward Proxy_ handelt im Auftrag der Clients (z. B. ein Firmen-Proxy für den Internetzugang). Ein _Reverse Proxy_ handelt im Auftrag der Server.

### Klassisch vs. dynamisch

Klassische Reverse Proxys wie Nginx oder HAProxy werden über Konfigurationsdateien eingerichtet. Kommt ein neuer Dienst hinzu, muss die Datei angepasst und der Proxy neu geladen werden.

In Container-Umgebungen ändern sich Dienste aber häufig: Container werden gestartet, skaliert, ersetzt und bekommen dabei neue IP-Adressen. **Traefik** ist ein Reverse Proxy, der genau dafür gebaut ist: Er beobachtet eine Plattform wie Docker oder Kubernetes und passt seine Routing-Konfiguration automatisch an.

**Frage an die Runde:** Welche Fehlerquellen entstehen, wenn bei jedem Deployment eine Proxy-Konfiguration manuell nachgezogen werden muss? Wie passt das zum DevOps-Gedanken aus den ersten Einheiten?

***

## 2. Die Bausteine von Traefik

```
 Anfrage ──▶ EntryPoint ──▶ Router ──▶ Middleware(s) ──▶ Service ──▶ Container
             (:80, :443)    (Regel)    (optional)        (Ziele)
```

* **EntryPoint:** Netzwerk-Einstiegspunkt, auf dem Traefik lauscht, zum Beispiel `web` auf Port 80 und `websecure` auf Port 443.
* **Router:** Prüft eine Regel wie ``Host(`app.localhost`)`` oder ``PathPrefix(`/api`)`` und entscheidet, welcher Service die Anfrage bekommt.
* **Middleware:** Verändert oder prüft eine Anfrage, bevor sie weitergeleitet wird – etwa eine HTTPS-Weiterleitung, Basic Auth oder das Entfernen eines Pfad-Präfixes.
* **Service:** Beschreibt, wie die eigentlichen Ziele erreicht werden, zum Beispiel welcher Port im Container angesprochen wird und wie die Last verteilt wird.
* **Provider:** Quelle der Konfiguration, zum Beispiel Docker, Kubernetes oder eine Datei.

**Kleines Beispiel:** Eine Anfrage an `http://whoami.localhost/` trifft auf den EntryPoint `web` (Port 80). Der Router mit der Regel ``Host(`whoami.localhost`)`` passt. Er verweist auf den Service `whoami`, der die Anfrage an Port 80 des passenden Containers weitergibt.

***

## 3. Statische und dynamische Konfiguration

Traefik trennt zwei Arten von Konfiguration:

|                   | Statische Konfiguration                          | Dynamische Konfiguration                       |
| ----------------- | ------------------------------------------------ | ---------------------------------------------- |
| **Was?**          | EntryPoints, Provider, Logs, Dashboard           | Router, Middlewares, Services, TLS-Zertifikate |
| **Wann gelesen?** | Beim Start von Traefik                           | Laufend, ohne Neustart                         |
| **Woher?**        | Kommandozeile, `traefik.yml`, Umgebungsvariablen | Docker-Labels, Dateien, Kubernetes-Ressourcen  |

Statische Konfiguration als Kommandozeilenargumente:

```yaml
command:
  - --entrypoints.web.address=:80
  - --providers.docker=true
  - --providers.docker.exposedbydefault=false
```

Dieselbe Konfiguration als `traefik.yml`:

```yaml
entryPoints:
  web:
    address: ":80"

providers:
  docker:
    exposedByDefault: false
```

Beide Varianten sind gleichwertig; verwenden Sie in einem Projekt aber nur **eine** davon.

**Merksatz:** Alles, was beim Start feststehen muss (welche Ports, welche Quellen), ist statisch. Alles, was sich mit den Anwendungen ändert (welche Dienste unter welcher Adresse), ist dynamisch.

***

## 4. Traefik mit Docker Compose

### Minimales Beispiel

`docker-compose.yml`:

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

  whoami:
    image: traefik/whoami
    labels:
      - traefik.enable=true
      - traefik.http.routers.whoami.rule=Host(`whoami.localhost`)
      - traefik.http.routers.whoami.entrypoints=web
```

Was bedeutet das?

* Traefik liest über den Docker-Socket, welche Container laufen und welche Labels sie tragen.
* `exposedbydefault=false` bewirkt, dass nur Container mit `traefik.enable=true` veröffentlicht werden. Das ist ein sicherer Standard.
* Der `whoami`-Container hat **kein** eigenes Port-Mapping. Er ist nur über Traefik erreichbar.
* Die Labels definieren einen Router namens `whoami` mit einer Host-Regel.
* `--api.insecure=true` macht das Dashboard ohne Schutz auf Port 8080 erreichbar. Das ist **nur für lokale Experimente** geeignet.

Testen:

```sh
docker compose up -d
curl http://whoami.localhost/
```

Namen unter `.localhost` werden von den meisten Systemen und Browsern automatisch auf `127.0.0.1` aufgelöst. Falls nicht, setzen Sie den Host-Header selbst:

```sh
curl -H "Host: whoami.localhost" http://127.0.0.1/
```

### Labels lesen

Labels folgen dem Muster:

```
traefik.http.<art>.<name>.<option>=<wert>
```

| Label                                                      | Bedeutung                                            |
| ---------------------------------------------------------- | ---------------------------------------------------- |
| `traefik.http.routers.whoami.rule=...`                     | Regel für den Router `whoami`                        |
| `traefik.http.routers.whoami.entrypoints=web`              | Router nur auf dem EntryPoint `web`                  |
| `traefik.http.routers.whoami.middlewares=auth@docker`      | Middleware `auth` (aus dem Docker-Provider) anwenden |
| `traefik.http.services.whoami.loadbalancer.server.port=80` | Ziel-Port im Container                               |

Traefik erzeugt für einen Container automatisch einen Service. Den Port müssen Sie nur angeben, wenn der Container mehrere Ports freigibt oder Traefik den richtigen Port nicht erkennen kann. Im Zweifel angeben – das macht die Konfiguration eindeutig.

### Netzwerke

Traefik muss die Container über ein gemeinsames Docker-Netzwerk erreichen können. In einem einzelnen Compose-Projekt ist das automatisch das Standard-Netzwerk. Laufen Traefik und Anwendungen in verschiedenen Compose-Projekten, legen Sie ein gemeinsames externes Netzwerk an und geben es mit `--providers.docker.network=<name>` an.

***

## 5. Routing-Regeln

Router-Regeln können kombiniert werden:

```
Host(`app.localhost`)
Host(`app.localhost`) && PathPrefix(`/api`)
Host(`a.localhost`) || Host(`b.localhost`)
PathPrefix(`/admin`) && Method(`GET`)
Header(`X-Version`, `beta`)
```

Treffen mehrere Router auf eine Anfrage zu, gewinnt standardmäßig der Router mit der **längeren Regel**. ``Host(`app.localhost`) && PathPrefix(`/api`)`` ist länger als ``Host(`app.localhost`)`` und gewinnt daher für `/api/...`. Über `priority` kann die Reihenfolge explizit festgelegt werden.

**Beispiel:** Frontend und API unter einem Hostnamen:

```yaml
  frontend:
    image: nginx:alpine
    labels:
      - traefik.enable=true
      - traefik.http.routers.frontend.rule=Host(`app.localhost`)

  api:
    image: traefik/whoami
    labels:
      - traefik.enable=true
      - traefik.http.routers.api.rule=Host(`app.localhost`) && PathPrefix(`/api`)
```

**Frage an die Runde:** Die API erwartet ihre Routen ohne `/api`-Präfix, also `/users` statt `/api/users`. Was muss zusätzlich passieren?

***

## 6. Middlewares

Middlewares werden **definiert** und anschließend einem Router **zugewiesen**. Mehrere Middlewares werden durch Kommas getrennt und in dieser Reihenfolge ausgeführt.

### Pfad-Präfix entfernen

```yaml
labels:
  - traefik.http.middlewares.api-strip.stripprefix.prefixes=/api
  - traefik.http.routers.api.middlewares=api-strip
```

Eine Anfrage an `/api/users` erreicht den Container als `/users`.

### Basic Auth

```yaml
labels:
  - traefik.http.middlewares.admin-auth.basicauth.users=admin:$$apr1$$...
  - traefik.http.routers.dashboard.middlewares=admin-auth
```

Den Hash erzeugen Sie zum Beispiel mit `htpasswd -nb admin geheim` (Paket `apache2-utils`). In `docker-compose.yml` muss jedes `$` als `$$` geschrieben werden, weil Compose `$` sonst als Variable interpretiert.

Basic Auth überträgt die Zugangsdaten bei jeder Anfrage. Sie darf daher nur über HTTPS eingesetzt werden.

### Weitere häufige Middlewares

| Middleware       | Zweck                                         |
| ---------------- | --------------------------------------------- |
| `redirectscheme` | HTTP auf HTTPS umleiten                       |
| `ratelimit`      | Anzahl der Anfragen pro Zeit begrenzen        |
| `headers`        | Sicherheits-Header setzen, z. B. HSTS         |
| `ipallowlist`    | Zugriff auf bestimmte IP-Bereiche beschränken |
| `compress`       | Antworten komprimieren                        |

Beispiel Rate Limit:

```yaml
labels:
  - traefik.http.middlewares.api-limit.ratelimit.average=10
  - traefik.http.middlewares.api-limit.ratelimit.burst=20
  - traefik.http.routers.api.middlewares=api-strip,api-limit
```

***

## 7. HTTPS und Zertifikate

### EntryPoint für HTTPS

```yaml
command:
  - --entrypoints.web.address=:80
  - --entrypoints.websecure.address=:443
  - --entrypoints.web.http.redirections.entrypoint.to=websecure
  - --entrypoints.web.http.redirections.entrypoint.scheme=https
```

Die letzten beiden Zeilen leiten **alle** HTTP-Anfragen auf HTTPS um. Ein Router wird für TLS aktiviert mit:

```yaml
labels:
  - traefik.http.routers.app.entrypoints=websecure
  - traefik.http.routers.app.tls=true
```

Ohne weitere Angaben verwendet Traefik ein selbstsigniertes Standardzertifikat. Browser warnen dann; mit `curl` lässt sich die Prüfung für Tests mit `-k` überspringen. Für lokale Entwicklung können eigene Zertifikate (z. B. mit `mkcert`) über den File-Provider eingebunden werden.

### Let's Encrypt

Im produktiven Betrieb holt Traefik Zertifikate automatisch über das ACME-Protokoll, zum Beispiel bei Let's Encrypt, und erneuert sie rechtzeitig:

```yaml
command:
  - --certificatesresolvers.le.acme.email=admin@example.org
  - --certificatesresolvers.le.acme.storage=/letsencrypt/acme.json
  - --certificatesresolvers.le.acme.httpchallenge.entrypoint=web
labels:
  - traefik.http.routers.app.tls.certresolver=le
```

Voraussetzung: Der Hostname ist öffentlich per DNS auflösbar und Traefik ist aus dem Internet erreichbar. Mit `*.localhost` funktioniert das **nicht**. Die Datei `acme.json` enthält private Schlüssel und muss in einem Volume liegen, damit Zertifikate einen Neustart überdauern.

***

## 8. Lastverteilung und Health Checks

Startet man mehrere Instanzen desselben Dienstes, verteilt Traefik die Anfragen automatisch (standardmäßig Round Robin):

```sh
docker compose up -d --scale whoami=3
```

Der Dienst `traefik/whoami` gibt seinen Hostnamen zurück. Bei mehreren Aufrufen sehen Sie wechselnde Container-IDs.

Ein Health Check sorgt dafür, dass nur gesunde Instanzen Anfragen bekommen:

```yaml
labels:
  - traefik.http.services.whoami.loadbalancer.healthcheck.path=/health
  - traefik.http.services.whoami.loadbalancer.healthcheck.interval=10s
```

**Bezug zu DevOps:** Lastverteilung und Health Checks sind Grundlagen für Deployments ohne Ausfallzeit, etwa wenn neue Instanzen gestartet werden, bevor alte gestoppt werden.

***

## 9. Dashboard, Logs und Beobachtbarkeit

Das Traefik-Dashboard zeigt alle erkannten Router, Middlewares und Services sowie deren Zustand. Es ist das wichtigste Werkzeug zur Fehlersuche: Erscheint ein Router nicht, hat Traefik die Labels nicht gelesen oder nicht verstanden.

Statt `--api.insecure=true` wird das Dashboard im Betrieb über einen eigenen, geschützten Router veröffentlicht:

```yaml
command:
  - --api.dashboard=true
labels:
  - traefik.enable=true
  - traefik.http.routers.dashboard.rule=Host(`traefik.localhost`)
  - traefik.http.routers.dashboard.service=api@internal
  - traefik.http.routers.dashboard.entrypoints=websecure
  - traefik.http.routers.dashboard.tls=true
  - traefik.http.routers.dashboard.middlewares=admin-auth
```

`api@internal` ist ein von Traefik selbst bereitgestellter Service.

Weitere Hilfen:

* `--log.level=DEBUG` zeigt, welche Konfiguration Traefik erkennt und verwirft.
* `--accesslog=true` protokolliert jede Anfrage mit Statuscode und Ziel.
* `--metrics.prometheus=true` stellt Metriken bereit, die zu den Kennzahlen aus der Einheit zu DORA-Metriken passen (z. B. Fehlerraten).

### Typische Fehler

| Symptom                             | Mögliche Ursache                                                                        |
| ----------------------------------- | --------------------------------------------------------------------------------------- |
| `404 page not found`                | Kein Router passt: Regel, Hostname oder EntryPoint prüfen; fehlt `traefik.enable=true`? |
| `502 Bad Gateway`                   | Router passt, aber der Container ist nicht erreichbar: falscher Port, falsches Netzwerk |
| `504 Gateway Timeout`               | Container antwortet nicht rechtzeitig                                                   |
| Router erscheint nicht im Dashboard | Tippfehler in Labels, Backticks fehlen in der Regel, Container läuft nicht              |

***

## 10. Sicher und vorsichtig arbeiten

* **Docker-Socket:** Wer Zugriff auf `/var/run/docker.sock` hat, kann den Host faktisch kontrollieren. Binden Sie den Socket nur lesend (`:ro`) ein – das schränkt das Risiko ein, beseitigt es aber nicht. In sensiblen Umgebungen wird ein Socket-Proxy vorgeschaltet.
* **Dashboard:** Niemals mit `--api.insecure=true` im Internet betreiben.
* **Opt-in:** `exposedbydefault=false` verhindert, dass versehentlich interne Dienste wie Datenbanken veröffentlicht werden.
* **Ports:** Backend-Container brauchen kein eigenes Port-Mapping. Jeder zusätzlich veröffentlichte Port umgeht den Proxy und seine Schutzmaßnahmen.
* **Geheimnisse:** Passwort-Hashes und `acme.json` gehören nicht unverschlüsselt in ein öffentliches Repository.
* **Versionen:** Verwenden Sie eine feste Hauptversion (`traefik:v3`) statt `latest`. Zwischen Traefik v2 und v3 haben sich einige Optionen geändert; Beispiele aus dem Internet sind nicht immer aktuell.

***

## Zusammenfassung

* Ein Reverse Proxy bündelt eingehende Anfragen und verteilt sie an Dienste im Hintergrund.
* Traefik konfiguriert sich dynamisch anhand von Providern wie Docker und reagiert auf startende und stoppende Container.
* Anfragen durchlaufen EntryPoint → Router → Middlewares → Service.
* Statische Konfiguration (EntryPoints, Provider) wird beim Start gelesen, dynamische Konfiguration (Router, Middlewares, Services) laufend.
* Middlewares übernehmen Querschnittsaufgaben wie HTTPS-Weiterleitung, Authentifizierung und Rate Limiting.
* Traefik kann TLS terminieren und Zertifikate automatisch beziehen.
* Docker-Socket und Dashboard sind sicherheitskritisch und müssen geschützt werden.

### Verständnisfragen

1. Welche Probleme löst ein Reverse Proxy in einer Umgebung mit vielen Containern?
2. Ordnen Sie die Begriffe EntryPoint, Router, Middleware und Service in den Weg einer Anfrage ein.
3. Warum gehört ein neuer Router zur dynamischen, ein neuer EntryPoint aber zur statischen Konfiguration?
4. Was bewirkt `--providers.docker.exposedbydefault=false`, und warum ist das ein sinnvoller Standard?
5. Eine Anfrage liefert `502 Bad Gateway`. Was wissen Sie damit bereits, und wo suchen Sie weiter?
6. Warum sollte Basic Auth nur zusammen mit HTTPS eingesetzt werden?
7. Warum ist das Einbinden des Docker-Sockets in den Traefik-Container ein Sicherheitsrisiko?

### Weiterführende Links

* [Traefik-Dokumentation](https://doc.traefik.io/traefik/)
* [Docker-Provider](https://doc.traefik.io/traefik/providers/docker/)
* [Middlewares im Überblick](https://doc.traefik.io/traefik/middlewares/overview/)
