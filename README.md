# TomyNoxveil — App-Design und VS-Code-Theme

TomyNoxveil ist die gemeinsame Gestaltungsrichtung für Apps von TomPlaysNow:
nachtblaue Flächen, helle Schrift und Cyan für Aktionen, Fokus und aktive Elemente.
Dieses Repository enthält eine sprachunabhängige App-Designreferenz und das
dazu passende Farbthema für Visual Studio Code.

Das VS-Code-Theme funktioniert mit VS Code ab Version 1.75 auf Linux, macOS und Windows 11.
Das Theme enthält ausschließlich Farbdefinitionen, keine ausführbaren Erweiterungsskripte,
Fonts, Bilder oder Laufzeitabhängigkeiten.

## Für eigene Apps verwenden

Die **[Designreferenz für Apps](docs/APP-DESIGN.md)** beschreibt die Gestaltung
unabhängig von Programmiersprache, UI-Framework und Betriebssystem:

- Farbpalette und semantische Rollen für Flächen, Text, Aktionen und Status.
- Hintergrundlicht, Panels, Typografie, Abstände und Bedienflächen.
- Hover, Fokus, Auswahl, Lade-, Erfolgs- und Fehlerzustände.
- Lesbarkeit, Tastaturbedienung und Anpassung an verschiedene Fenstergrößen.

Übertrage die Rollen in das Theme- oder Ressourcensystem deiner App. Die
Fensteraufteilung richtet sich nach der Aufgabe; Palette und Gestaltungsregeln
sorgen für die Wiedererkennbarkeit. Die VSIX-Datei wird nur für VS Code benötigt.

Als Aufgabenbeschreibung für eine Umsetzung:

> Gestalte die App nach `docs/APP-DESIGN.md` im TomyNoxveil-Repository:
> Nachtblau, Cyan-Akzente, dezentes Cyan-/Violettlicht im Hintergrund, dunkle Panels
> und dunkler Text auf Cyan-Buttons. Übertrage die semantischen Farbrollen auf das
> UI-System der App, passe den Aufbau an ihre Aufgabe an und prüfe Lesbarkeit,
> Tastaturfokus, lange Inhalte und kleine Fenster in der laufenden Anwendung.

## Hermes, ChatGPT und Claude

[Alle drei App-Varianten als ZIP herunterladen](https://github.com/TomPlaysNow/tomy-noxveil/releases/tag/app-themes-v1.0.0).

App-spezifische Vorlagen und Installationshinweise liegen unter `integrations`:

| App | Umsetzung | Anleitung |
| --- | --- | --- |
| Hermes | eigener YAML-Skin für Desktop und CLI/TUI | [Hermes](integrations/hermes/README.md) |
| ChatGPT Desktop | Importtext aus deinem Theme-Export für die Appearance-Einstellungen | [ChatGPT](integrations/chatgpt/README.md) |
| Claude im Browser | optionaler UserCSS-Stil für claude.ai, auch als eigenes App-Fenster; noch nicht visuell geprüft | [Claude](integrations/claude/README.md) |

## Auf einem anderen Rechner installieren

1. Mit deinem GitHub-Konto dieses private Repository öffnen.
2. Unter **Releases** die Datei `tomy-noxveil-1.0.1.vsix` herunterladen.
   Alternativ liegt dieselbe Datei im Ordner `dist` (als Originaldatei herunterladen).
3. In VS Code die Erweiterungsansicht öffnen, auf **… → Install from VSIX…** klicken
   und die heruntergeladene Datei auswählen.
4. Über **Preferences: Color Theme** das Farbthema **TomyNoxveil** auswählen.

Alternativ im Terminal, wenn `code` im Suchpfad verfügbar ist:

```sh
code --install-extension tomy-noxveil-1.0.1.vsix
```

Die Befehlspalette öffnest du unter Windows/Linux mit `Strg+Umschalt+P`,
unter macOS mit `Cmd+Umschalt+P`.

## Über Git beziehen

```sh
git clone https://github.com/TomPlaysNow/tomy-noxveil.git
cd tomy-noxveil
code --install-extension dist/tomy-noxveil-1.0.1.vsix
```

Zum Aktualisieren im geklonten Ordner `git pull` ausführen und die neue VSIX-Datei
installieren. GitHub oder Settings Sync allein ersetzen diese Installation nicht.
Ein privates Repository erfordert eine GitHub-Anmeldung mit Zugriffsberechtigung.

## Paket neu erstellen

Node.js mit npm/npx installieren und im Projektordner ausführen:

```sh
npm run package
```

Das Skript verwendet die festgelegte Version `@vscode/vsce@4.1.0`. Beim ersten
Aufruf wird das Build-Werkzeug aus der npm-Registry geladen. Es ist kein Bestandteil
der installierten Erweiterung. Vor einem neuen Release die Versionsnummer in
`package.json` und den Ausgabedateinamen im Paketskript gemeinsam erhöhen.

## Herkunft und Gestaltung

TomyNoxveil ist die umbenannte Fortführung des lokalen Aurora-Themes 1.0.0.
Die Farbwerte, Syntaxregeln und semantischen Farben wurden unverändert übernommen.
Die lokalen Designunterlagen führen die Palette auf die eigenen Apps Schach-Comment
und Thomnail zurück. Siehe [Herkunft und Vorprüfung](docs/LEGAL-REVIEW.md).

VS-Code-Farbthemen bilden weder Hintergrundverläufe noch Glow oder Eckenradien ab.
Die Referenzgestaltung enthält deshalb mehr Effekte als dieses Editor-Theme.

## Rechte

Private Ablage zur eigenen Nutzung. Keine Open-Source-Freigabe; siehe [LICENSE](LICENSE).
Die dokumentierte Vorprüfung ist keine Markenfreigabe oder Rechtsberatung.
