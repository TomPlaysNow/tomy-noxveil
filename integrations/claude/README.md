# TomyNoxveil für Claude — Kompatibilitätsstand

Geprüfte installierte Version: Claude Desktop 4.4212.0 auf macOS.

Die offizielle Dokumentation beschreibt unter **Settings → Appearance** (in
älteren Oberflächen **General**) die Farbmodi **Light**, **Match System** und
**Dark** sowie die Chat-Schriftwahl. Sie dokumentiert keinen Import eigener
Farbpaletten. Ein solcher Import konnte in dieser Sitzung nicht bestätigt werden;
der native Accessibility-Baum lieferte keine zugänglichen Einstellungsfelder.

Ein vollwertiges TomyNoxveil-Farbtheme für Claude Desktop ist deshalb derzeit
**nicht als installierbares Paket umgesetzt**. Dark plus Systemschrift ist die
nächste regulär unterstützte Grundeinstellung, enthält aber noch keine
TomyNoxveil-Farben. Die Desktop-App wurde nicht verändert.

Die gewünschte Palette für eine spätere unterstützte Umsetzung:

| Rolle | Wert |
| --- | --- |
| Grundfläche | `#030409` |
| Inhaltsfläche | `#0a0d17` |
| Erhöhte Fläche | `#101526` |
| Haupttext | `#dfe6f5` |
| Sekundärtext | `#a7b2ca` |
| Fokus / Akzent | `#4be1ff` |
| Hauptaktion | `#17bde0` mit Text `#04222c` |

Ein Browser-Userstyle wäre eine gesonderte Alternative für `claude.ai` und würde
nicht die native Desktop-App gestalten. Er darf deshalb nicht als bereits
installiertes Claude-Desktop-Theme bezeichnet werden.

Quelle: [Claude: Appearance settings](https://support.claude.com/en/articles/8887527-customizing-your-appearance-settings).
