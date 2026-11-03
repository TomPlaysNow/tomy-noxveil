# TomyNoxveil für die ChatGPT-Desktop-App

Diese Vorlage ist für die auf diesem Mac installierte Desktop-App mit der
Bundle-ID `com.openai.codex` gedacht (Version 26.1027.51404). Andere ChatGPT-Apps
oder die Weboberfläche können andere Darstellungsoptionen haben.

## Über die regulären Einstellungen anwenden

1. **Settings → Appearance** öffnen, auf macOS normalerweise mit `Cmd+,`.
2. Den Grundmodus **Dark** auswählen.
3. Im Bereich **Dark theme** die folgenden Werte setzen:

| Einstellung | Wert |
| --- | --- |
| Accent | `#4be1ff` |
| Background | `#030409` |
| Foreground | `#dfe6f5` |
| UI font | Systemschrift beibehalten |
| Code font | vorhandene Monospace-Schrift beibehalten |
| Translucent sidebar | aus für die beständigste Farbwiedergabe |
| Contrast | zunächst 60, anschließend die Vorschau auf Lesbarkeit prüfen |

Der Kontrastregler ist ein App-Parameter und kein gemessenes Kontrastverhältnis.
Die App leitet weitere Flächen und Bedienelementfarben selbst ab. Deshalb ist
hier eine Annäherung an TomyNoxveil möglich, keine Zuordnung jeder einzelnen
Farbrolle wie im eigenen App-Code.

Nach dem Anwenden über **Copy theme** exportieren. Diesen Export kannst du auf
einem anderen Rechner im Bereich **Dark theme → Import** wieder einfügen.
Ein Importstring wurde hier nicht erfunden: Das tatsächliche Exportformat soll
von der installierten App erzeugt und dort geprüft werden.

## Status und Rückweg

Vorlage erstellt; in der App noch nicht angewendet oder visuell geprüft.
Die Computersteuerung hat den Zugriff auf ChatGPT ausdrücklich blockiert.
Es wurden deshalb keine App-Einstellungen oder App-Dateien geändert.
Zum Zurücksetzen in Appearance das zuvor verwendete Theme auswählen.

Quelle: [Offizielle ChatGPT-Desktop-Einstellungen](https://learn.chatgpt.com/docs/app/settings#appearance).
