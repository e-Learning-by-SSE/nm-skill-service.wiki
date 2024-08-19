# Development

## Voraussetzungen
Folgende Umgebung wird zum Entwickeln vorausgesetzt:
* Entwicklungsumgebung: [VS Code](https://code.visualstudio.com/)
* [Node.JS](https://nodejs.org/en) min. in Version 16.x
* [Prisma](https://www.prisma.io/) wird als ORM genutzt und sollte global installiert werden, damit dessen Befehle direkt über `npx prisma ...` aufgerufen werden können: `npm install -g prisma`
* [Docker](https://www.docker.com/): Zum Ausführen einer Test-Datenbank während der Entwicklung und zum Bau des ausgelieferten Docker Images. Bitte beachten: An einige Stellen wird der Befehle `docker compose ...` verwendet. Bei älteren Installiationen wird dieser noch wie folgt geschrieben (es handelt sich aber um dieselbe Funktionalität): `docker-compose ...`.

## Initialisierung
Nachdem das Projekt geklont und VS Code geöffnet wurde, sollten folgende Schritte durchgeführt werden:
1. Im Projekt sind Empfehlungen für genutzte VS Code Erweiterungen hinterlegt. Bei der erstmaligen Ausführung schlägt VS Code vor diese zu installieren, dem sollte zugestimmt werden.
2. `npm install`: Installiert die verwendeten Bibliotheken und zwar in der gleichen Version wie sie bisher genutzt wurden (führt kein Upgrade durch, auch wenn inzwischen neuere Versionen verfügbar sind).
3. `npx prisma db generate`: Generiert den Code um auf die Datenbank über den ORM zugreifen zu können.
4. Dem Projekt liegt eine `.env`-Datei bei. Diese beinhaltet Default Werte für das spätere Release und sollte ggf. für die Entwicklung lokal angepasst (aber dann nicht commitet) werden.
5. Damit die Version aus der `package.json` auch in der Swagger-Seite angezeigt wird, wird während des Erstellen des Releases eine Datei erzeugt, die die Version beinhaltet. Diese ist nicht mit eingecheckt und führt daher lokal zu Kompilierfehlern. Diese kann lokal über folgenden Befehl erzeugt werden: `npm run versioning` oder auch `npm run build`. Letzter kompiliert das Projekt lokal und kann genutzt werden um Typ-Fehler zu identifizieren.

## Entwicklung
1. Eine Datenbank-Test-Instanz sollte gestartet werden. Hierzu wurde bereits ein Befehle der `package.json` hinzugefügt: `npm run db:start`
2. Ggf. Sollte ein das Datenbank-Schema angeewendet werden und der Seed (siehe Konfiguration in der `.env` angewendet werden: `npm run db:redeploy`
3. Entwicklung
4. Ausführen der Anwendung: `npm run start:dev`
5. Ausführung der Tests (löscht die lokale Datenbank): `npm run test` oder `npm run test:cov` um auch einen Coverage-Report zu erzeugen.
Dazu bietet die Seite [[Architektur|Architektur]] einen Überblick über den Aufbau und die verwendeten Frameworks.

# Erzeugen eines Releases
1. Version in der `package.json` anpassen.
2. Ggf. Tests (Kompilierung für Typ-Fehler, Unit-Tests, ...) durchführen
3. Mit Hilfe `Dockerfile` das Docker Image erstellen: `docker build -t e-learning-by-sse/nm-skill-service:<version>`

