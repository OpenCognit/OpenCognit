<div align="center">

![OpenCognit: The ADE for your coding agents.](docs/img/banner.jpg)

# OpenCognit

**Die ADE für deine Coding-Agenten.**

Claude Code, Codex, Gemini, Kimi und weitere nebeneinander, als Gespräch oder in echten Terminals. Einer steuert die anderen, und jedes Ergebnis wird geprüft, bevor es in deinem Projekt landet. Lokal, mit den Abos, die du schon hast.

[![Latest release](https://img.shields.io/github/v/release/OpenCognitOS/opencognit-releases?color=d8b46a&label=release)](https://github.com/OpenCognitOS/opencognit-releases/releases/latest)
[![Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fopencognit.com%2Fstats.json&query=%24.downloads&label=downloads&color=d8b46a)](https://github.com/OpenCognitOS/opencognit-releases/releases)
[![Stars](https://img.shields.io/github/stars/OpenCognit/OpenCognit?color=d8b46a)](https://github.com/OpenCognit/OpenCognit/stargazers)
[![Discord](https://img.shields.io/badge/Discord-join%20us-5865F2?logo=discord&logoColor=white)](https://discord.gg/tETGphzjwF)
[![Website](https://img.shields.io/badge/website-opencognit.com-d8b46a)](https://opencognit.com)

**[⬇ Für Linux herunterladen](https://github.com/OpenCognitOS/opencognit-releases/releases/latest/download/OpenCognit-linux-x86_64.AppImage)** · **[⬇ Für Windows herunterladen](https://github.com/OpenCognitOS/opencognit-releases/releases/latest/download/OpenCognit-windows-setup.exe)** · [.deb](https://github.com/OpenCognitOS/opencognit-releases/releases/latest/download/OpenCognit-linux-amd64.deb) · [Alle Releases](https://github.com/OpenCognitOS/opencognit-releases/releases) · [English](README.md)

**macOS** (Apple Silicon, Beta) — im Terminal: `curl -fsSL https://opencognit.com/mac.sh | sh`

⭐ **Gefällt es dir? [Gib OpenCognit einen Stern auf GitHub](https://github.com/OpenCognit/OpenCognit)** — so finden es andere leichter.


</div>

![Raster mit Agenten-Sessions](docs/img/grid.jpg)

> **In diesem Repository lag früher die quelloffene Agenten-Plattform OpenCognit.** Dieses Projekt ist eingestellt. Der Code bleibt unter der MIT-Lizenz im Branch [`legacy`](../../tree/legacy) verfügbar. OpenCognit geht als die hier beschriebene Desktop-App weiter. Sie ist ein kommerzielles Produkt und nicht quelloffen. Dieses Repository ist jetzt ihre öffentliche Adresse: Releases, Fehlermeldungen und Austausch.

## Was die App kann

- **Viele Agenten an einem Ort.** Echte Terminal-Sessions je CLI, in Fokus- oder Rasteransicht. Mehrere Logins je CLI (Arbeit und privat) bleiben getrennt.
- **Belege statt Behauptungen.** Unter einer Antwort liest du, was die Tests und Befehle wirklich gezeigt haben und was noch offen ist. Das kommt aus ihrer Ausgabe, nicht aus dem, was der Agent sagt.
- **Gespräche, die du lenken kannst.** Ändere eine frühere Nachricht und mach von dort weiter, reih die nächste schon ein, während der Agent arbeitet, und sieh alles, was er gelesen, geändert und ausgeführt hat. Befehle, Links, Dateien und die Anmeldung einer CLI gehen direkt im Chat.
- **Ein Orchestrator, der Arbeit verteilt.** Ein Agent startet andere, gibt jedem einen nummerierten Auftrag mit eigenem Dateibereich und erfährt, wenn sie berichten. Agenten können nicht außerhalb ihres Bereichs schreiben, und zwei offene Aufträge dürfen sich nicht überschneiden.
- **Ein Board, das von allein arbeitet.** Der Autopilot erledigt die Karten, die du auswählst, auch nachts, in den Grenzen, die du setzt. Nur was deine Tests besteht, kommt ins Projekt, und nichts wird committet.
- **Guardrails, bevor etwas läuft.** Jeder Shell-Befehl eines Agenten wird gegen deine Regeln geprüft: sperren, nachfragen oder warnen. Vor Commits wird nach Schlüsseln gesucht.
- **Sehen, was passiert.** Ein Live-Graph zeigt, welcher Agent welche Datei liest oder ändert, und warnt, wenn zwei an derselben Stelle arbeiten.
- **Agenten, die dazulernen.** Kostet etwas einen Agenten mehrere Anläufe, schlägt er eine Lektion vor. Nimm sie an, und jeder neue Agent kennt sie von Anfang an, egal mit welcher CLI.
- **Arbeit, die bleibt.** Sessions überleben den Neustart, Checkpoints führen zurück, geplante Aufträge und Nachtaufträge laufen im eigenen Arbeitsbaum und hinterlassen einen Bericht.
- **Dein Verbrauch, zusammengezählt.** Tokens aller CLIs aus ihren lokalen Protokollen, je Tag, Modell und Projekt.


## Ein Harness für alle Agenten

![Harness: was in jeden Agenten fließt, mit Note von A bis D](docs/img/harness.jpg)

Jede Coding-CLI bringt eigene Anweisungen, Werkzeuge und Freigaben mit. OpenCognit legt **einen Harness** darüber: dieselbe `AGENTS.md`, dieselben MCP-Server und dieselben Guardrails für jeden Agenten — und eine **Note von A bis D**, die zeigt, wenn etwas nicht stimmt: eine zu große `AGENTS.md`, Verweise auf Dateien, die es nicht mehr gibt, ein Werkzeug, das einer CLI fehlt, überholte Entscheidungen im Projektgedächtnis. Ein Klick übergibt das Aufräumen an einen Agenten.

## Ein Blick hinein

![Ein Gespräch](docs/img/chat.jpg)

Ein Gespräch: Was belegt ist, steht unter der Antwort, zusammen mit den geänderten Dateien.

![Guardrails](docs/img/guardrails.jpg)

Guardrails: Ein Push wartet auf deine Freigabe oder wird im autonomen Modus sofort entschieden.

![Der Orchestrator verteilt Aufträge und meldet, was fertig ist, was scheiterte und was du entscheiden musst](docs/img/orchestrator.jpg)

Der Orchestrator verteilt Aufträge und meldet, was fertig ist, was scheiterte und was du entscheiden musst.

![Das Aufgaben-Board, live](docs/img/live-board.jpg)

Das Aufgaben-Board, live: Der Autopilot erledigt die Karten, die du auswählst, jede in einer eigenen Kopie des Projekts, und prüft sie mit deinen Tests. Fertiges nimmst du ab.

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/img/start.jpg" alt="Start" /><br /><b>Start</b><br />Öffne ein Projekt und stell dein Team zusammen, oder beschreib ein Ziel und überlass das Team dem Orchestrator.</td>
    <td width="50%" valign="top"><img src="docs/img/preview.jpg" alt="Live-Vorschau" /><br /><b>Live-Vorschau</b><br />Das Ergebnis direkt neben deinen Agenten.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/img/architecture.jpg" alt="Architektur" /><br /><b>Architektur</b><br />Deine Module als Karte, aus den echten Importen gelesen, mit den Agenten dort, wo sie arbeiten.</td>
    <td width="50%" valign="top"><img src="docs/img/neurons.jpg" alt="Neuronen" /><br /><b>Neuronen</b><br />Dein Code als Karte. Lesen und Ändern laufen als Impulse, und du siehst zwei Agenten an derselben Datei, bevor es ein Konflikt wird.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/img/usage.jpg" alt="Verbrauch" /><br /><b>Verbrauch</b><br />Tokens aller CLIs aus ihren lokalen Protokollen, mit dem API-Gegenwert.</td>
    <td width="50%" valign="top"><img src="docs/img/editor.jpg" alt="Editor" /><br /><b>Editor</b><br />Deine Dateien, die Änderungen der Agenten und Git, ohne das Fenster zu wechseln.</td>
  </tr>
</table>

Ein tieferer Graph aus Funktionen und Aufrufen kommt vom quelloffenen [Graphify](https://github.com/Graphify-Labs/graphify), lokal gebaut.

## Datenschutz

OpenCognit läuft auf deinem Rechner und nutzt die Abos, die du bei den Anbietern der CLIs schon hast. Es gibt keinen Server von uns dazwischen und keine Telemetrie. Das Ereignisprotokoll bleibt in einer lokalen Datenbank; vollständige Terminal-Ausgaben werden dort nie gespeichert. Die App selbst geht nur für eine kurze, dokumentierte Liste ins Netz: die Update-Prüfung, eine Abfrage des Paketnamens bei npm/PyPI, bevor ein Agent etwas installiert, und Funktionen, die du selbst einschaltest. Die [vollständige Liste](https://opencognit.com/docs/de/security) nennt wann, wohin und was, damit du es mit einer Firewall wie OpenSnitch oder Portmaster nachprüfen kannst.

## Preis

- **Kostenlos:** bis zu 4 Agenten gleichzeitig und 2 Projekte.
- **Pro:** 49 € einmalig, ohne Grenzen, mit zwölf Monaten Updates. Kein Abo: Deine Version läuft für immer weiter, zwölf weitere Monate kosten 29 €, wenn du sie möchtest. Die Lizenz wird offline geprüft.

## Installieren

Lade den Installer für dein System aus dem [neuesten Release](https://github.com/OpenCognitOS/opencognit-releases/releases/latest):

| System | Datei |
|---|---|
| Linux | `OpenCognit-linux-x86_64.AppImage` oder `OpenCognit-linux-amd64.deb` |
| Windows | `OpenCognit-windows-setup.exe` |
| macOS (Apple Silicon, Beta) | im Terminal: `curl -fsSL https://opencognit.com/mac.sh \| sh` |

Du brauchst mindestens eine der unterstützten CLIs. Die Einrichtung findet vorhandene und installiert andere mit einem Klick. Windows warnt eventuell vor einem unbekannten Herausgeber, weil der Installer noch kein gekauftes Zertifikat hat: „Weitere Informationen“, dann „Trotzdem ausführen“.

## Fragen und Probleme

- **Etwas kaputt?** [Fehler melden](../../issues/new/choose).
- **Idee oder Frage?** Dafür gibt es die [Discussions](../../discussions) und den [Discord](https://discord.gg/tETGphzjwF).

## Lizenz

OpenCognit Desktop ist proprietäre Software, © OpenCognit. Das frühere quelloffene Projekt im Branch `legacy` bleibt unter der MIT-Lizenz.
