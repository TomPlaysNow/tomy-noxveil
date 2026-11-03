# TomyNoxveil — Designreferenz für Apps

Stand: 3. November 2026 · Version 1.0

TomyNoxveil verbindet nachtblaue Flächen, helle gut lesbare Schrift und Cyan für
Aktionen und Fokus. Ein dezentes Cyan-/Violettlicht im Hintergrund sowie dunkle
Panels mit feinen Kanten geben der Oberfläche Tiefe.

Diese Beschreibung gilt unabhängig von Programmiersprache, UI-Framework und
Betriebssystem für Web-, Desktop- und mobile Apps. Sie beschreibt Farbrollen und
Gestaltungsregeln. Die Umsetzung erfolgt mit den Mitteln der jeweiligen Plattform.
Die Beschreibung ist kein Nachweis einer bereits barrierefreien Implementierung.

Für die schnelle Übernahme sind die [Farbpalette](#farbpalette), die
[Rollenzuordnung](#zuordnung-im-jeweiligen-ui-system) und die
[Schritte zur Übernahme](#übernahme-in-weitere-apps) die zentralen Stellen.

## Gestaltungsprinzipien

- Die Hauptaufgabe steht im Vordergrund. Kleine Werkzeuge dürfen aus einer
  einzigen Ansicht bestehen; zusätzliche Navigation braucht einen fachlichen Grund.
- Cyan markiert Aktionen, aktive Zustände und Tastaturfokus. Überschriften und
  längere Texte bleiben hell und neutral.
- Violett erscheint als Hintergrundlicht. Rosa oder violette Hauptbuttons gehören
  nicht zur hier festgehaltenen Richtung.
- Glaskanten und Schatten geben Panels Tiefe. Text- und Datenflächen sind dunkel
  und weitgehend deckend, damit der Hintergrund die Lesbarkeit nicht beeinflusst.
- Glow erscheint sparsam an aktiven oder fokussierten Elementen. Ruhende Panels
  bekommen eine feine Glanzkante und einen Schatten.
- Beschriftungen benennen die Wirkung konkret: etwa „Frame bei 50 %“, „Ordner
  wählen“ oder „Icons setzen“. Fortgeschrittene Einstellungen bleiben bei Bedarf
  hinter einem eindeutig beschrifteten Einstellungszugang.

## Farbpalette

| Rolle | Wert | Verwendung |
| --- | --- | --- |
| Hintergrund | `#030409` | Grundfläche |
| Dunkle Fläche | `#0a0d17` | Listen, Inhaltsflächen |
| Erhöhte Fläche | `#101526` | Karten, Reglergruppen, sekundäre Buttons |
| Haupttext | `#dfe6f5` | Überschriften, Inhalte und Werte |
| Sekundärtext | `#a7b2ca` | Hilfstexte und Zusatzinformationen |
| Cyan-Akzent | `#4be1ff` | Fokus, aktive Elemente, Fortschritt |
| Primärbutton | `#17bde0` | Hauptaktion |
| Primärbutton bei Hover | `#0fa3c4` | Zeiger über der Hauptaktion |
| Text auf Primärbutton | `#04222c` | Dunkle Buttonbeschriftung |
| Violett | `#8b7cff` | Hintergrundverlauf |
| Sichtbarer Eingaberand | `#62799a` | Eingabefelder und Reglerspur |
| Panelkante | `rgba(140, 190, 255, 0.22)` | Dekorative Karten- und Dialogkanten |
| Erfolg | `#94c9a1` auf `#20382a` | Erfolgsstatus |
| Hinweis / laufende Verarbeitung | `#e6b86a` | Status auf dunkler Fläche |
| Fehler | `#f2aa99` auf `#3b2523` | Fehlerstatus und Fehlermeldungen |

## Hintergrund und Panels

Der Hintergrund trägt Cyan oben links und Violett unten rechts. Die Mitte bleibt
dunkel. Die Verläufe sind statisch; ihre Ausdehnung darf an die Fenstergröße
angepasst werden.

Die folgenden Angaben beschreiben die Darstellung unabhängig von einem Renderer.
Prozentwerte beziehen sich auf die Größe der Hintergrundfläche; Transparenz wird
als Deckkraft zwischen 0 und 1 angegeben.

| Ebene | Darstellung |
| --- | --- |
| Grundfläche | durchgehend `#030409` |
| Licht oben links | weicher radialer Verlauf in Cyan `#4be1ff`, maximale Deckkraft 0,32; Mittelpunkt ungefähr bei 8 % Breite und am oberen Rand |
| Licht unten rechts | weicher radialer Verlauf in Violett `#8b7cff`, maximale Deckkraft 0,34; Mittelpunkt ungefähr bei 98 % Breite und am unteren Rand |
| Licht in der Mitte | optional sehr schwaches Cyan, maximale Deckkraft 0,05 |
| Auslauf | alle Lichtflächen laufen weich auf vollständig transparent aus; keine sichtbaren Farbränder |
| Panel | deckende Fläche `#101526`, Radius 14 logische Einheiten |
| Panelkante | 1 logische Einheit, Farbe `#8cbeff` mit Deckkraft 0,22 |
| Glanzkante | innen am oberen Rand, Weiß mit Deckkraft 0,07 |
| Schatten | Schwarz mit Deckkraft 0,40, nach unten um 8 logische Einheiten versetzt, weich über ungefähr 24 Einheiten |

Die Lichtflächen sind breit und diffus. Ihre Ausdehnung folgt dem Fenster; die
Mitte und die Inhalte bleiben dunkel. Position, Auslauf und Intensität dürfen an
den Renderer angepasst werden, solange diese Wirkung erhalten bleibt. Unterstützt
eine Plattform keine Verläufe oder Schatten, genügen die festen Flächenfarben,
Kanten und Abstände. Text darf nicht direkt über einem hellen Verlauf liegen.


Dialoge verwenden eine nahezu deckende Fläche, zum Beispiel
`rgba(11, 14, 25, 0.97)`. Ein weichgezeichneter Hintergrund ist optional. Ohne
Blur-Unterstützung muss der Dialog genauso lesbar bleiben. Native Transparenz
zum Desktop ist eine optionale Plattformanpassung; Thomnail setzt derzeit den
Glaseindruck innerhalb der Oberfläche um.

## Bedienelemente

| Element | Vorschlag |
| --- | --- |
| Primärbutton | Cyanfläche, dunkle Schrift, 8 px Radius, Schriftgewicht 600 |
| Sekundärbutton | Dunkelblaue Fläche, heller Text, feiner Rand |
| Eingabefeld | Dunkler Hintergrund, heller Text, gut sichtbarer Rand, 6–8 px Radius |
| Regler | Gedämpfte blaue Spur, Cyan-Griff mit dunkler Abgrenzung, sichtbarer Wert |
| Tastaturfokus | 2 px Cyan-Kontur mit 3 px Abstand; optional zurückhaltender Glow |
| Panel / Dialog | 14 px Radius, kühle Kante, Glanzkante oben, dunkler Schatten |
| Dateiliste | Kompakte Zeilen; Details bei Bedarf aufklappen |

Eine Ansicht soll eine klare Hauptaktion haben. Deaktivierte Zustände müssen
erkennbar bleiben. Standard-, Hover-, Fokus-, Gedrückt- und Fehlerzustände sind
bei jeder neuen Komponente bewusst zu gestalten.

## Schrift, Kontrollgrößen und Abstände

Die folgenden Werte sind der Standard für neue TomyNoxveil-Entwürfe. Größen stehen
in logischen Einheiten, in den Tabellen als „px“ bezeichnet. Im Web entspricht
das CSS-Pixeln, in nativen Oberflächen den entsprechenden skalierbaren Einheiten. Sie skalieren mit den Text- und Bedienungseinstellungen. Bestehende
Apps werden dadurch nicht automatisch umgestellt.

| Typografierolle | Größe / Zeilenhöhe | Gewicht | Verwendung |
| --- | --- | --- | --- |
| Fenstertitel | 22 / 28 px | 600 | Hauptüberschrift im App-Inhalt |
| Abschnittstitel | 17 / 24 px | 600 | Panel- und Dialogüberschriften |
| Standardtext | 14 / 20 px | 400 | Inhalte, Listen und Beschriftungen |
| Bedienelementtext | 14 / 20 px | 600 | Buttons und hervorgehobene Werte |
| Hilfstext | 13 / 18 px | 400 | Erläuterungen und sekundäre Statusangaben |

Systemschrift verwenden: SF auf macOS, Segoe UI auf Windows, entsprechende
Systemschrift auf anderen Plattformen. Für Web-Oberflächen ebenfalls die
Systemschrift verwenden, mit einer generischen Sans-Serif-Rückfallebene.
Wichtige Informationen werden nicht kleiner als die Hilfstextrolle gesetzt.

| Größe / Abstand | Standard |
| --- | --- |
| Button und einzeiliges Eingabefeld | mindestens 36 px hoch; bei mehrzeiligem Text mitwachsend |
| Button-Innenabstand | 8 px vertikal, 16 px horizontal |
| Eingabefeld-Innenabstand | 8 px vertikal, 12 px horizontal |
| Icon-Button | mindestens 36 × 36 px Bedienfläche; Symbol 20 px |
| Checkbox / Radio | 18 px sichtbares Zeichen; gesamte beschriftete Zeile bedienbar, mindestens 36 px hoch |
| Regler | mindestens 36 px hohe Bedienfläche; Spur 6 px, Griff 18 px |
| Abstand Beschriftung zu Feld | 8 px |
| Abstand innerhalb einer Gruppe | 8–12 px je nach Beziehung |
| Abstand zwischen Gruppen | 16 px |
| Panel- / Dialog-Innenabstand | 24 px |
| Außenabstand einer Ansicht | 24 px; bei schmalen Fenstern 16 px |
| Abstand zwischen Abschnitten | 24 px |

Die Abstandsskala basiert auf 4 px: 4, 8, 12, 16, 20, 24 und 32 px.
Für Touch-Bedienung die Bedienflächen auf mindestens 44 × 44 px erweitern.
Zeilenhöhen, Textvergrößerung und Lokalisierung dürfen nicht durch feste
Containerhöhen abgeschnitten werden.

Kurze Übergänge von 120–200 ms reichen für Hover und Zustandswechsel.
Daueranimationen sind nicht erforderlich. Bei reduzierter Bewegung des
Betriebssystems entfallen dekorative Animationen.

## Semantische Rollen und Cyan-Hierarchie

Farben nach Bedeutung benennen und in jedem Framework entsprechend zuordnen:
`text.primary`, `text.secondary`, `surface.base`, `surface.raised`,
`border.interactive`, `border.decorative`, `action.primary`, `focus.ring`,
`selection.background` und `progress.fill`. Die Farbpalette oben liefert die
Werte. `border.interactive` verwendet `#62799a`, `border.decorative` die
transparente Panelkante. Ein dekorativer Rand ersetzt keinen interaktiven Rand.

| Bedeutung | Darstellung | Ergänzendes Signal |
| --- | --- | --- |
| Hauptaktion | gefülltes Cyan `#17bde0`, dunkler Text `#04222c` | konkretes Tätigkeitswort; eine dominierende Aktion pro Ansicht |
| Tastaturfokus | Cyan-Kontur `#4be1ff`, 2 px breit, 3 px Abstand | umschließt das fokussierte Element; optional Glow |
| Auswahl / aktiv | schwache Cyan-Tönung `rgba(75, 225, 255, 0.12)` | Häkchen, Seitenmarkierung oder ausgewiesener Auswahlzustand |
| Fortschritt | Cyan-Füllung `#4be1ff` auf dunkler Spur | Balken plus Zahlen und Text, etwa „3 von 8 verarbeitet“ |

Fokus und Auswahl bleiben unabhängig: Eine ausgewählte Zeile kann zusätzlich
den Fokusring erhalten. Ein Fokuszustand darf keine Aktion auslösen. Die
Hauptaktion bleibt durch ihre gefüllte Fläche stärker gewichtet als Auswahl,
Fortschritt oder dekorative Akzente.

| Komponentenzustand | Standarddarstellung |
| --- | --- |
| Standard | jeweilige Komponentenfarbe; Text und Rand klar sichtbar |
| Hover | Primärbutton `#0fa3c4`; sekundäre Flächen leicht aufgehellt, z. B. `#1b2740` |
| Gedrückt | Hover-Farbe plus innere dunkle Kante, z. B. eine um 2 logische Einheiten nach unten versetzte innere schwarze Kante mit Deckkraft 0,30; kein Layoutsprung |
| Fokus | separater Cyan-Ring zusätzlich zum aktuellen Zustand |
| Deaktiviert | gedämpfte Fläche `#101526`, Sekundärtext `#a7b2ca`, Rand `#62799a`; keine Hover-/Drückreaktion, semantisch deaktiviert |
| Lädt / beschäftigt | beschrifteter Fortschrittsindikator; doppelte Auslösung blockiert; Maße bleiben stabil |
| Fehler im Feld | Fehlermarkierung und verständlicher Text direkt am Feld; Fokus bleibt bei Bedarf sichtbar |

Die Hintergrundverläufe dürfen die Flächenhierarchie ergänzen. Grundfläche,
Inhaltsfläche und erhöhtes Panel müssen auch ohne Glow, Schatten oder Blur
anhand ihrer Flächenfarbe, Kante und Abstände unterscheidbar bleiben. Das beim
Entwurfsreview ausdrücklich mit ausgeschalteten Effekten prüfen.

## Zustände und Rückmeldungen

Zu jedem Entwurf gehören neben dem Erfolgsfall die für die Aufgabe relevanten
Zustände. Texte beschreiben Ergebnis und nächsten möglichen Schritt.

| Zustand | Rückmeldung und Verhalten |
| --- | --- |
| Noch keine Auswahl / leer | kurze Erklärung und eindeutige Startaktion, etwa „Ordner wählen“ |
| Laden / Verarbeitung | laufende Tätigkeit benennen; bei bekanntem Umfang Zahlen zeigen; ohne bekannten Umfang keine erfundenen Prozentwerte |
| Kein passender Inhalt | z. B. „Keine Videos gefunden. Wähle einen Ordner mit unterstützten Videodateien.“; erneute Auswahl anbieten |
| Ungültige Eingabe / Voraussetzung | Problem am betroffenen Feld erklären, etwa „ffmpeg wurde unter diesem Pfad nicht gefunden.“; Korrektur ermöglichen und betroffene Hauptaktion bis dahin sperren |
| Vollständiger Erfolg | konkretes Ergebnis anzeigen, z. B. „8 von 8 Datei-Icons erstellt.“; neue Aufgabe ermöglichen |
| Teilerfolg | Erfolge, Fehler und übersprungene Einträge getrennt zählen; fehlerhafte Einträge mit Details zugänglich machen |
| Fehler | verständliche Zusammenfassung und nächster Schritt; technische Details bei Bedarf aufklappbar und kopierbar |
| Erneuter Versuch | nur anbieten, wenn unterstützt; Umfang benennen, etwa „Fehlgeschlagene erneut versuchen“; erfolgreiche Ergebnisse nicht versehentlich erneut verändern |
| Abbruch | nur anbieten, wenn die Verarbeitung sicher abbrechbar ist; Zwischenzustand „Wird abgebrochen…“ und anschließend erhaltene Ergebnisse sowie nicht verarbeitete Einträge erklären |

Während eines laufenden Auftrags bleiben die Parameter dieses Auftrags stabil.
Als Standard sind Ordnerwahl und verarbeitungsrelevante Einstellungen bis zum
Abschluss gesperrt. Soll eine App Änderungen für den nächsten Auftrag zulassen,
muss sie das ausdrücklich kennzeichnen; sie dürfen den laufenden Auftrag nicht
unbemerkt ändern. Zugängliche Statusanzeige, Fehlerdetails und eine tatsächlich
unterstützte Abbruchaktion bleiben bedienbar.

Die Tabelle definiert Entwurfsregeln für neue Apps. Sie behauptet nicht, dass
alle genannten Funktionen in einer bestehenden App vorhanden
sind. Entwürfe kennzeichnen zusätzliche Funktionen als Vorschlag, bis ihre
Umsetzung bestätigt ist.

## Lesbarkeit und Zugänglichkeit

Die folgenden Kontraste wurden aus den festen Farbwerten berechnet:

| Kombination | Kontrast |
| --- | --- |
| Dunkler Buttontext auf Cyan-Primärbutton | ca. 7,4:1 |
| Dunkler Buttontext auf Hover-Cyan | ca. 5,6:1 |
| Sekundärtext auf erhöhter Fläche | ca. 8,5:1 |
| Haupttext auf erhöhter Fläche | ca. 14,5:1 |

Für neue Komponenten gelten als Entwurfsziele mindestens 4,5:1 für normalen Text
und 3:1 für wesentliche Bedienelemente gegenüber angrenzenden Flächen. Transparente
Farben müssen gegen den tatsächlich zusammengesetzten Hintergrund geprüft werden.
Die dekorative Panelkante ersetzt keinen gut sichtbaren Eingaberand.

- Alle Aktionen sind per Tastatur erreichbar und erhalten einen sichtbaren Fokus.
- Icon-Buttons bekommen einen zugänglichen Namen; Regler eine Beschriftung und
  einen verständlichen Wert.
- Status verwendet neben Farbe auch Text oder ein verständliches Symbol.
- Gekürzte Pfade und Dateinamen bleiben vollständig zugänglich. Tooltips ergänzen
  die Anzeige; wichtige Informationen brauchen auch einen Zugang per Tastatur
  beziehungsweise über die zugängliche Beschriftung.
- Fehlerdetails sind vollständig lesbar und kopierbar. Kurze Meldungen erklären
  möglichst Ursache und nächsten Schritt; technische Details können aufklappbar sein.
- Fensterverkleinerung, Textvergrößerung und lange Inhalte dürfen keine wichtigen
  Aktionen oder Meldungen unerreichbar machen.

## Übernahme in weitere Apps

1. Farbrollen und Komponentenregeln aus diesem Dokument übernehmen. Unter anderen
   Frameworks die Rollen auf deren Theme-System abbilden.
2. Die für die App notwendige Struktur entwerfen: Einzelansicht, mehrere Bereiche
   oder Navigation je nach Aufgabe.
3. Schriftrollen, Kontrollgrößen und Cyan-Rollen anwenden. Hauptansicht,
   Einstellungen sowie relevante Leer-, Lade-, Erfolgs-, Teilerfolgs- und
   Fehlerzustände gestalten; unterstützte Wiederhol- und Abbruchpfade berücksichtigen.
4. In der laufenden App Textkontrast, Tastaturfokus, lange Inhalte und kleine
   Fenster prüfen. Transparenz und Blur auf der Zielplattform kontrollieren.

Wiedererkennbar bleiben Palette, Typografie, Fokusdarstellung und Panelgestaltung.
Fensteraufteilung, Informationsdichte, Symbole und Navigation können sich je nach
App unterscheiden. Eine helle Variante ist noch nicht definiert und benötigt
eigene Farben und Kontrastprüfungen.

Als Aufgabenbeschreibung für ein neues Projekt eignet sich:

> Verwende das TomyNoxveil-App-Design gemäß dieser Referenz: Nachtblau, Cyan-Akzente,
> dezenter Cyan-/Violett-Hintergrund, dunkle gut lesbare Panels und dunkle Schrift
> auf Cyan-Buttons. Passe den Aufbau an die Aufgabe der App an und prüfe die
> Darstellung in der laufenden Anwendung.

## Zuordnung im jeweiligen UI-System

Die Rollen sind Bezeichnungen für Bedeutungen, keine Vorgabe für Variablennamen,
Dateiformate oder Programmiersprachen. Lege sie einmal im Theme- oder Ressourcensystem
der App ab und verwende sie anschließend in den Komponenten.

| Rolle | Wert | Typische Zuordnung |
| --- | --- | --- |
| `surface.base` | `#030409` | Fenster- oder Seitenhintergrund |
| `surface.content` | `#0a0d17` | Inhaltsbereich, Liste, Eingabefeld |
| `surface.raised` | `#101526` | Panel, Karte, sekundäre Schaltfläche |
| `surface.hover` | `#1b2740` | hervorgehobene sekundäre Fläche |
| `text.primary` | `#dfe6f5` | Haupttext und Überschriften |
| `text.secondary` | `#a7b2ca` | Hilfe, ergänzende Werte |
| `text.onAction` | `#04222c` | Text und Symbole auf gefülltem Cyan |
| `action.primary` | `#17bde0` | primäre Schaltfläche |
| `action.primaryHover` | `#0fa3c4` | primäre Schaltfläche bei Hover |
| `accent.cyan` | `#4be1ff` | aktive Elemente |
| `accent.violet` | `#8b7cff` | dekoratives Hintergrundlicht |
| `focus.ring` | `#4be1ff` | sichtbare Fokusumrandung |
| `border.interactive` | `#62799a` | Grenze eines Eingabeelements |
| `border.decorative` | `#8cbeff`, Deckkraft 0,22 | Panelkante |
| `selection.background` | `#4be1ff`, Deckkraft 0,12 | Auswahlhintergrund |
| `progress.fill` | `#4be1ff` | Fortschrittsbalken |
| `status.success.text` / `.background` | `#94c9a1` / `#20382a` | Erfolgsrückmeldung |
| `status.warning.text` / `.background` | `#e6b86a` / `#3a2f1a` | Warnung oder Hinweis |
| `status.error.text` / `.background` | `#f2aa99` / `#3b2523` | Fehlertext auf dunkler Statusfläche |

Hexwerte bestehen aus den drei sRGB-Kanälen Rot, Grün und Blau. Die Schreibweise
`rgba(R, G, B, A)` bezeichnet diese Farbkanäle mit einer zusätzlichen Deckkraft:
`rgba(140, 190, 255, 0.22)` entspricht `#8cbeff` mit 22 % Deckkraft. Frameworks
mit anderer Kanalreihenfolge oder einem Wertebereich von 0 bis 1 müssen diese
Werte entsprechend umrechnen. Die Rollen und Kontraste bleiben maßgeblich.

Verwende nach Möglichkeit logische statt physischer Bildschirmpixel. Skaliere
Schrift und Bedienflächen mit den Plattform-Einstellungen. Native Widgets dürfen
die Plattformkonventionen für Tastatur, Fokus, Barrierefreiheit und Dialoge behalten;
TomyNoxveil legt ihre Farbrollen und visuelle Gewichtung fest.

## Verhältnis zum VS-Code-Theme

Das [VS-Code-Theme](../themes/tomy-noxveil-color-theme.json) ist eine Umsetzung
für einen Editor. Die App-Palette oben ist die Referenz für App-Oberflächen.
Editor-spezifische Syntaxfarben werden nicht pauschal zu App-Statusfarben:
Das VS-Code-Theme verwendet beispielsweise `#ef6b64` für Fehlermarkierungen,
während diese Referenz `#f2aa99` auf `#3b2523` für lesbare Fehlermeldungen vorsieht.
Verläufe, Radien, Abstände und Schriftgrößen legt die App selbst anhand dieses
Dokuments fest; das Installieren der VSIX gestaltet keine App um.

## Herkunft und Geltungsbereich

Diese Referenz führt die lokale Aurora-App-Designbeschreibung vom 24. Oktober 2026
unter dem Namen TomyNoxveil fort. Die Gestaltungsrichtung stammt laut den lokalen
Unterlagen aus den eigenen Apps Schach-Comment und Thomnail. Für die Übertragung
wurden lokale Dateipfade und CSS-Beispiele durch portable Beschreibungen ersetzt.
Die Kernpalette und die vorhandenen Entwurfsstandards bleiben erhalten.

Dieses Dokument definiert die gemeinsame Richtung für neue TomyNoxveil-Entwürfe.
Es verändert keine bestehende App automatisch und setzt keine gemeinsame
Komponentenbibliothek voraus. Der private Lizenzstatus des Repositorys gilt auch
für diese Beschreibung; siehe [LICENSE](../LICENSE) und
[rechtliche Vorprüfung](LEGAL-REVIEW.md).
