# TomyNoxveil für Hermes

Ein eigener Skin für Hermes Desktop mit derselben Palette wie die App-Referenz.
Der Skin wird vom regulären Hermes-Skin-System geladen; Änderungen an `app.asar`
oder signierten App-Dateien sind nicht erforderlich. Die YAML enthält auch
Farben für CLI/TUI. Es werden weder Branding-Texte noch Agentenverhalten verändert.

## Installieren

Im Wurzelordner dieses Repositorys ausführen:

```sh
mkdir -p "$HOME/.hermes/skins"
cp integrations/hermes/tomy-noxveil.yaml "$HOME/.hermes/skins/tomy-noxveil.yaml"
hermes skin use tomy-noxveil
```

Bei einem eigenen `HERMES_HOME` dessen `skins`-Ordner verwenden. Falls Hermes
nicht im Suchpfad liegt, `~/.local/bin/hermes` verwenden.

Der Desktop sollte eine Änderung innerhalb weniger Sekunden übernehmen.
Wenn er seine bisherige Auswahl beibehält, in **Settings → Appearance** den Skin
**Tomy-noxveil** wählen oder im Desktop `/skin tomy-noxveil` ausführen. Die Anzeige
kann je nach Hermes-Version leicht anders geschrieben sein.

## Zurücksetzen

In Appearance wieder das vorherige Theme auswählen oder den zuvor verwendeten
Skin mit `hermes skin use NAME` aktivieren. Der ursprüngliche Backend-Skin auf
diesem Mac war `default`; er lässt sich mit `hermes skin use default` wiederherstellen.
Die vorherige separate Desktop-Auswahl bleibt gegebenenfalls manuell zu wählen.

## Technische Grenzen

Die festen Kernfarben werden über die `colors`-Felder und die unterstützte
`customCSS`-Erweiterung auf Hermes' Desktop-Farbrollen abgebildet. Das CSS ist auf
`data-hermes-theme="tomy-noxveil"` begrenzt und lädt keine externen Ressourcen.
Die App behält ihre Layout-, Schrift- und Komponentenlogik. Es gibt keine neue
Animation und keinen pauschalen Eingriff in Chat-Inhalte oder Sicherheitsdialoge.
Die internen CSS-Variablen können sich bei späteren Hermes-Versionen ändern.

Quelle: [Hermes: Skins & Themes](https://hermes-agent.nousresearch.com/docs/user-guide/features/skins).
Die Zuordnung wurde zusätzlich gegen den installierten lokalen Desktop-Quellstand geprüft.

## Prüfung auf diesem Mac

Die Datei wurde installiert, mit dem Original-Hermes-Skin-Lader erfolgreich
validiert und über `hermes skin use tomy-noxveil` aktiviert. `hermes skin list`
führt sie als aktive Benutzerauswahl. Der Desktop-Screenshot zeigte danach noch
die bisherige graue Oberfläche; die sichtbare Übernahme im Desktop ist daher
noch nicht bestätigt. Bitte den Skin in Appearance auswählen oder Hermes bei
passender Gelegenheit neu öffnen. Laufende Sitzungen wurden nicht beendet.
