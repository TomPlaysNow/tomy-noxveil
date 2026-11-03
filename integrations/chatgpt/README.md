# TomyNoxveil für die ChatGPT-Desktop-App

Für die auf diesem Mac installierte Desktop-App mit Bundle-ID `com.openai.codex`
(Version 26.1027.51404). Das Theme wurde aus dem vom Nutzer bereitgestellten
**Copy theme**-Export erstellt und verwendet dessen Struktur.

## Importieren

1. [tomy-noxveil.import.txt](tomy-noxveil.import.txt) öffnen und den gesamten
   Text einschließlich `codex-theme-v1:` kopieren.
2. In ChatGPT **Settings → Appearance → Dark theme → Import** öffnen.
3. Den Text einfügen, die Vorschau prüfen und den Import bestätigen.
4. Als Grundmodus **Dark** wählen.

Die Datei [tomy-noxveil.theme.json](tomy-noxveil.theme.json) enthält dieselben
Daten als lesbares JSON. Für das Importfeld den Text aus der `.import.txt`
verwenden, einschließlich Präfix.

## Übernommene Werte

| Rolle | Wert |
| --- | --- |
| Accent | `#4be1ff` |
| Background / surface | `#030409` |
| Foreground / ink | `#dfe6f5` |
| Diff added | `#4ade9a` |
| Diff removed | `#ef6b64` |
| Skill | `#4be1ff` |
| Contrast | 73, aus deinem Export beibehalten |
| UI-/Code-Schrift | unverändert (`null`: App-Standard) |
| Code theme | `codex`, unverändert |
| Opaque windows | an, für beständigere Farbwiedergabe |

Der Kontrastregler ist ein App-Parameter und kein gemessenes Kontrastverhältnis.
Die App leitet weitere Flächen und Bedienelementfarben selbst ab. Syntaxfarben
bleiben beim integrierten Code-Theme; das ist keine vollständige Übernahme des
VS-Code-Syntax-Themes.

## Prüfung und Rückweg

Import-Präfix, JSON, Schlüsselstruktur und Datentypen wurden gegen den vom Nutzer
bereitgestellten Export geprüft. Der tatsächliche Import und seine Darstellung
in ChatGPT sind noch nicht bestätigt: Die Computersteuerung blockiert den Zugriff
auf ChatGPT ausdrücklich. App-Dateien oder Einstellungen wurden nicht verändert.

Zum Zurücksetzen den zuvor kopierten Export wieder importieren oder das vorherige
Theme in Appearance auswählen.

Quelle: [Offizielle ChatGPT-Desktop-Einstellungen](https://learn.chatgpt.com/docs/app/settings#appearance).
