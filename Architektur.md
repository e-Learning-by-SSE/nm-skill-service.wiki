# Aufbau
## Fachliche Struktur
Der Service ist in folgende fachliche Pakete gegliedert:
* **clients:** Integration von Fremd-APIs, bislang nur BerufeNet.
* **config:** Funktionalität zur Konfigurierbarkeit.
* **events:** Event-System, um auf Ereignisse in MLS zu regaieren.
* **feedback:** Für User-Feedbacks
* **learningPath:** Zur Erstellung von vordefinierten Lernpfaden durch Lehrkräfte. Bietet Funktionen wie Hinzufügen, Statusänderung, Validierung, Löschen.
* **learningUnit:** Für das Management (CRUD) von Lern-Einheiten basierend auf Tasks, erweitert um Skill-basierten Lernansatz.
* **logger:** Logger-Funktionalität
* **pathFinder:** Funktionalität zum Einschreiben in durch Lehrkräfte vordefinierte / durch Lernende selbstdefinierte Lernkurse und einer (insofern möglich) Individualsierung dieser Kurse. Verwendet `nm-skill-lib`.
* **skills:** Für das Management (CRUD) von Skills.
* **user:** User-Profile, weiter gegliedert in:
  - CareerProfile: Bisheriger beruflicher Werdegang
  - LernHistorie: Gelernte Lerneinheiten / Skills
  - LearningProfile: Konfiguration der persönlichen Lernpräferenzen (z.B. Density/Gravity), wird innerhalb des Services bislang nicht weiter verwendet.

Zudem befindet sich auf der oberten Eben im Projekte (nicht in src) der Ordner `prisma`. Dieser enthält die `schema.prisma` die Datenbank-Struktur und die Datebank Zugriffsfunktionalitäten definiert. Im Unterordner `migrations` werden Datenbank-Migrationen abgelegt, um (idealerweise) ohne Datenverlust die Datenbank bei Änderungen anpassen zu können.

## Aufbau der Pakete
In der Regel bestehen die Pakete aus folgenden Bestandteilen:
* `dto`: Dieser Ordner enthält für das Feature notwendige DTO-Objekte. Mittels [Barrel Export](https://basarat.gitbook.io/typescript/main-1/barrel) wird über die `index.ts` ein zentraler Export angeboten. Die DTOs bieten:
  - Eine expliziete und von Prisma unabhängige Definition der Import-/Export-Schnittstellen, was auch bei Datenbankänderungen potentiell eine Beibehaltung der Schnittstellen ermöglicht.
  - Swagger/OpenAI-Unterstützung (siehe "Swagger CLI Plugin" weiter unten). 

# Frameworks
* [NestJS](https://docs.nestjs.com/) basierend auf `Express` als REST-Framework.
  - [Swagger CLI Plugin](https://docs.nestjs.com/openapi/cli-plugin) zur automatisierten Generierung einer Swagger Seite (http://<ip>:<port>/api) und einer OpenAPI Spezifikation, die zu Generierung eines Clients in beliebigen Programmiersprachen genutzt werden kann (http://<ip>:<port>/api-json). Das CLI Plugin wertet automatisch alle `*.dto.ts` Dateien aus und erzeugt daraus DTO objekte samt Schemata-Sepzifikation.
* [Prisma](https://www.prisma.io/docs): Typsicheres ORM-Framework für Typescript.
* [Pino](https://github.com/pinojs/pino) als Logging-Framework
* [nm-skill-lib](https://github.com/e-Learning-by-SSE/nm-skill-lib): Von uns entwickelte Library zur Pfadplanung/Validierung. Derzeit noch als Git Submodule eingebunden und muss daher immer auf bestimmte Git Revisionen geupdatet werden. Zukünftig als NPM Library geplant. Dieses benötigt zwar einen Access-Token um die Library von GitHub beziehen zu können, bietet aber mehr Kontrolle bei API Änderungen.
* [Docker](https://www.docker.com/) um Anwendung als Docker Container zu verpacken und somit keine unnötigen Abhängigkeiten zum Zielsystem zu Erzeugen (installierte Frameworks, Libraries, Datenbanken, etc.).