# Traefik-Hausaufgabe: Einen Multi-Service-Stack veröffentlichen

## Ziel

Erstellen Sie ein Docker-Compose-Projekt, in dem Traefik als einziger öffentlicher Einstiegspunkt mehrere Dienste per HTTPS veröffentlicht. Die Hausaufgabe baut auf den [Schritt-für-Schritt-Übungen](uebungen.md) auf und erweitert diese um eine statische Konfigurationsdatei, eine Middleware-Kette, Health Checks und eine dokumentierte Prüfung.

Am Ende sollen Sie zeigen können, dass:

* ausschließlich Traefik Ports auf dem Host veröffentlicht,
* alle Dienste nur über HTTPS erreichbar sind und HTTP umgeleitet wird,
* Frontend und API anhand von Hostname und Pfad korrekt geroutet werden,
* das Dashboard nur mit Passwort erreichbar ist,
* die API auf mehrere Instanzen verteilt und durch ein Rate Limit geschützt ist und
* der Stack mit einem einzigen Befehl reproduzierbar startet.

## Sicherheitshinweise – bitte vor Beginn lesen

* Arbeiten Sie lokal oder in einer Test-VM. Veröffentlichen Sie den Stack nicht im Internet.
* Traefik erhält Zugriff auf den Docker-Socket. Binden Sie ihn ausschließlich lesend ein.
* Verwenden Sie für das Dashboard ausschließlich das unten vorgegebene Übungspasswort. Verwenden Sie kein Passwort, das Sie anderswo nutzen.

## Rahmenbedingungen

* Docker mit Docker Compose (Plugin `docker compose`)
* Image `traefik:v3` (keine Version 2, nicht `latest`)
* Hostnamen unter `.localhost`, TLS mit dem Standardzertifikat von Traefik (selbstsigniert). Let's Encrypt wird **nicht** verwendet.
* Dashboard-Zugang: Benutzer `admin`, Passwort `Traefik-Labor-2026`

***

## Aufgabe 1: Projektstruktur

Erstellen Sie ein Projektverzeichnis mit mindestens folgender Struktur:

```text
traefik-stack/
├── docker-compose.yml
├── traefik/
│   └── traefik.yml
├── frontend/
│   └── index.html
├── check.sh
└── README.txt
```

Das Projekt muss mit folgendem Befehl vollständig starten:

```sh
docker compose up -d
```

***

## Aufgabe 2: Statische Konfiguration in `traefik.yml`

Konfigurieren Sie Traefik ausschließlich über die Datei `traefik/traefik.yml`. Die Datei wird schreibgeschützt nach `/etc/traefik/traefik.yml` in den Container eingebunden. Im Compose-Dienst `traefik` dürfen **keine** `command`-Argumente stehen.

Anforderungen:

* EntryPoint `web` auf Port 80, der alle Anfragen dauerhaft auf `websecure` umleitet,
* EntryPoint `websecure` auf Port 443,
* Docker-Provider mit `exposedByDefault: false`,
* Dashboard aktiviert, aber **nicht** im unsicheren Modus (`insecure` ist nicht gesetzt oder `false`),
* Access Log aktiviert,
* Log-Level `INFO`.

***

## Aufgabe 3: Dienste

Definieren Sie in `docker-compose.yml` die folgenden Dienste:

| Dienst | Image | Erreichbar unter | Anmerkung |
|---|---|---|---|
| `traefik` | `traefik:v3` | `https://traefik.localhost/dashboard/` | einziger Dienst mit `ports:` (80 und 443) |
| `frontend` | `nginx:alpine` | `https://app.localhost/` | liefert `frontend/index.html` aus |
| `api` | `traefik/whoami` | `https://app.localhost/api/...` | zwei Instanzen |
| `db` | `postgres:16-alpine` | nicht über Traefik | darf nicht veröffentlicht werden |

Für `db` setzen Sie ein Übungspasswort über die Umgebungsvariable `POSTGRES_PASSWORD`. Der Dienst dient nur dazu, zu zeigen, dass interne Dienste nicht versehentlich veröffentlicht werden.

Die zwei Instanzen der API sollen in `docker-compose.yml` festgelegt sein (z. B. über `deploy.replicas`), nicht nur über einen Kommandozeilenparameter.

`frontend/index.html` enthält mindestens Ihren Namen bzw. Ihre Gruppennummer.

***

## Aufgabe 4: Router und Middlewares

Konfigurieren Sie die Router über Docker-Labels. Alle Router verwenden ausschließlich den EntryPoint `websecure` mit TLS.

### Frontend

* Regel: Hostname `app.localhost`
* Middleware `security-headers` (Definition siehe unten)

### API

* Regel: Hostname `app.localhost` **und** Pfad-Präfix `/api`
* Die API erhält Anfragen **ohne** das Präfix `/api`.
* Rate Limit: durchschnittlich 5 Anfragen pro Sekunde, Burst 10
* Health Check des Services auf Pfad `/health` im Intervall von 10 Sekunden
* Middleware `security-headers`
* Ziel-Port des Services explizit angegeben

### Dashboard

* Regel: Hostname `traefik.localhost`
* Service `api@internal`
* Basic Auth mit Benutzer `admin` und Passwort `Traefik-Labor-2026`

### Middleware `security-headers`

Definieren Sie eine `headers`-Middleware, die mindestens setzt:

* `X-Content-Type-Options: nosniff`
* `X-Frame-Options: DENY` (über `frameDeny`)
* `Strict-Transport-Security` mit einer Gültigkeit von mindestens einem Jahr (`stsSeconds`)

Definieren Sie jede Middleware nur einmal und verwenden Sie sie in mehreren Routern wieder.

***

## Aufgabe 5: Prüfskript `check.sh`

Schreiben Sie ein Bash-Skript, das die Prüfungen aus dem folgenden Abschnitt automatisiert ausführt und für jede Prüfung `OK` oder `FEHLER` ausgibt. Das Skript endet mit Exit-Code `0`, wenn alle Prüfungen erfolgreich waren, sonst mit einem Exit-Code ungleich `0`.

Das Skript darf `curl`, `grep` und `docker compose` verwenden. Es geht davon aus, dass der Stack bereits läuft.

***

## Prüfung: erwartete Ergebnisse

Führen Sie die Befehle aus und dokumentieren Sie die Ergebnisse in `README.txt`.

### 1. Konfiguration und veröffentlichte Ports

```sh
docker compose config --quiet && echo "Compose-Datei gültig"
docker compose ps
```

**Erwartet:** Die Compose-Datei ist gültig. Alle Dienste laufen, von `api` laufen zwei Instanzen. In der Spalte `PORTS` veröffentlicht nur `traefik` Ports auf dem Host (80 und 443). Port 8080 ist nicht veröffentlicht.

### 2. HTTP-Umleitung

```sh
curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" http://app.localhost/
```

**Erwartet:** `301` oder `308` mit Ziel `https://app.localhost/`.

### 3. Frontend und Sicherheits-Header

```sh
curl -sk https://app.localhost/
curl -skI https://app.localhost/ | grep -iE 'strict-transport|x-content-type|x-frame'
```

**Erwartet:** Der Inhalt von `index.html` wird ausgeliefert. Alle drei Header sind vorhanden.

### 4. API-Routing und Präfix

```sh
curl -sk https://app.localhost/api/users | grep -E '^GET '
```

**Erwartet:** `GET /users HTTP/1.1` – das Präfix `/api` ist entfernt.

### 5. Lastverteilung

```sh
for i in $(seq 1 6); do curl -sk https://app.localhost/api/ | grep Hostname; done
```

**Erwartet:** Es erscheinen zwei verschiedene Hostnamen.

### 6. Rate Limit

```sh
for i in $(seq 1 40); do curl -sk -o /dev/null -w "%{http_code}\n" https://app.localhost/api/; done | sort | uniq -c
```

**Erwartet:** Ein Teil der Anfragen wird mit `200`, ein Teil mit `429` beantwortet.

### 7. Dashboard-Schutz

```sh
curl -sk -o /dev/null -w "%{http_code}\n" https://traefik.localhost/dashboard/
curl -sk -o /dev/null -w "%{http_code}\n" -u admin:Traefik-Labor-2026 https://traefik.localhost/dashboard/
```

**Erwartet:** zuerst `401`, dann `200`.

### 8. Interne Dienste

```sh
curl -sk -o /dev/null -w "%{http_code}\n" -u admin:Traefik-Labor-2026 https://traefik.localhost/api/http/routers
```

**Erwartet:** `200`. Prüfen Sie die JSON-Ausgabe (ohne `-o /dev/null`): Es gibt keinen Router für `db`. Insgesamt existieren nur die Router für Frontend, API und Dashboard (zuzüglich interner Router von Traefik mit der Endung `@internal`).

### 9. Prüfskript

```sh
bash check.sh; echo "Exit-Code: $?"
```

**Erwartet:** Alle Prüfungen melden `OK`, der Exit-Code ist `0`.

***

## Abgabe

Geben Sie ein ZIP-Archiv mit dem vollständigen Projektverzeichnis ab. Es muss mindestens enthalten:

* `docker-compose.yml`,
* `traefik/traefik.yml`,
* `frontend/index.html`,
* `check.sh`,
* `README.txt` mit:
  * dem Startbefehl,
  * den Prüfbefehlen aus diesem Aufgabenblatt und einer kurzen Ergebnisdokumentation,
  * der Ausgabe von `bash check.sh`,
  * der verwendeten Docker-, Compose- und Traefik-Version (`docker compose exec traefik traefik version`) und
  * einer kurzen Antwort (3–5 Sätze): Was würden Sie ändern, um diesen Stack im Internet mit gültigen Zertifikaten zu betreiben?

Laden Sie die ZIP-Datei im Kurs unter der entsprechenden Abgabe hoch.

* Zu spät eingereichte Dateien werden nicht gewertet.
* Andere Abgaben sowie passwortgeschützte oder beschädigte ZIP-Dateien werden nicht gewertet.
* Abgaben per E-Mail werden nicht gewertet.
