# TomyNoxveil für Claude im Browser

## Browser-Theme installieren

[tomy-noxveil.user.css](tomy-noxveil.user.css) ist ein optionaler UserCSS-Stil
für **claude.ai**. Er gestaltet die Website, nicht die native Desktop-App.

1. Eine UserCSS-kompatible Browser-Erweiterung verwenden, zum Beispiel
   [Stylus](https://github.com/openstyles/stylus). Die offiziellen Store-Links
   stehen im Stylus-Repository; die Chromium-Version eignet sich auch für Brave.
2. In Claude unter **Settings → Appearance** den Modus **Dark** wählen.
3. Die `.user.css`-Datei aus diesem privaten Repository herunterladen. Im
   Stylus-Editor einen neuen Stil erstellen, den gesamten Dateiinhalt einschließlich
   UserStyle-Kopf einfügen, die Umwandlung in UserCSS bei Nachfrage bestätigen
   und speichern. Die Stilregel ist auf `claude.ai` begrenzt.
4. Claude im Browser neu laden und insbesondere Chat-Eingabe, Seitenleiste,
   Menüs, Fehlermeldungen und Tastaturfokus prüfen.

Zum Rückgängigmachen den Stil für `claude.ai` in Stylus deaktivieren oder löschen.
Es wurde keine Browser-Erweiterung automatisch installiert.

Der Stil enthält nur eigene Farbdefinitionen und einen Fokusring: kein JavaScript,
keine externen Fonts, keine Bildabrufe, keine Änderungen am Layout oder an
Chat-Inhalten. Die HSL-Farbrollen entsprechen den Hexwerten aus der App-Referenz.
Die bestehenden Grenzen zwischen Flächen bleiben bestehen; ein zusätzlicher
Hintergrundverlauf wurde nicht über Inhalte gelegt.

## Prüfstand

Die verwendeten Variablennamen und das HSL-Format wurden gegen die mitgelieferte
CSS der installierten Claude-Version geprüft. Es wurde kein fremdes Stylesheet
in dieses Repository kopiert. **Die Darstellung auf der aktuellen Website ist
noch nicht visuell geprüft.** Der Browser-Zugriff dieser Sitzung war nicht verfügbar;
der öffentliche HTML-Abruf wurde mit HTTP 403 abgewiesen. Die Website kann von
der Desktop-Version abweichen; bei Änderungen an Claude können Anpassungen nötig sein.

## Native Desktop-App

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

Der oben bereitgestellte Browser-Stil ist die gewählte Alternative. Ein bereits
installiertes Claude-Desktop-Theme wird damit nicht behauptet.

Quelle: [Claude: Appearance settings](https://support.claude.com/en/articles/8887527-customizing-your-appearance-settings).
