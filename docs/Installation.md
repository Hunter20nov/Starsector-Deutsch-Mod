# Installation, Aktualisierung und Deinstallation

> [!NOTE]
> Die Beta ist in Vorbereitung. Die endgültigen Ordnernamen und die benötigten Häkchen im Launcher ergänzen wir nach dem Test des Spielerpakets.

## Erste Installation

1. Vergleiche deine Spielversion mit der Angabe zur Beta. Beende das Spiel und sichere deine Spielstände.
2. Prüfe, ob die benötigte Version von [Original-PatchLib](https://github.com/Lukas22041/PatchLib/releases) bereits vorhanden ist. Installiere die Bibliothek nur einmal. Falls eine andere Mod eine abweichende Version benötigt, kläre die Kompatibilität vor dem Wechsel.
3. Lade das auf der [Projektseite](../README.md) beschriebene Spieler-ZIP aus den Anhängen der Beta herunter.
4. Vergleiche die SHA-256-Prüfsumme der heruntergeladenen Datei mit der Angabe zur Beta. Bei einer Abweichung brich die Installation ab.
5. Entpacke die Übersetzung nach der Anleitung zur jeweiligen Beta in den Ordner `mods`. Achte darauf, dass `mod_info.json` direkt im jeweiligen Modordner liegt. Ein zusätzlicher Unterordner kann verhindern, dass der Launcher die Mod erkennt.
6. Kontrolliere im Launcher die für diese Version angegebene Modauswahl.

### Prüfsumme unter Windows vergleichen

Öffne PowerShell im Downloadordner. Ersetze in diesem Beispiel `Spielerpaket.zip` durch den tatsächlichen Dateinamen.

```powershell
Get-FileHash -LiteralPath '.\Spielerpaket.zip' -Algorithm SHA256
```

Vergleiche den vollständigen Wert in der Spalte **Hash** mit der veröffentlichten Prüfsumme. Groß- und Kleinschreibung spielen dabei keine Rolle.

## Aktualisieren

Lies zuerst die [Änderungen](../CHANGELOG.md). Beende das Spiel und sichere deine Spielstände sowie die bisherige Übersetzung außerhalb von `mods`.

Ersetze nur die für das Update genannten Übersetzungsordner vollständig. Achte darauf, dass keine zweite Kopie aktiv bleibt. Prüfe vor dem Start, ob sich die benötigte PatchLib-Version geändert hat.

## Deinstallieren

1. Beende das Spiel und sichere deine Spielstände.
2. Deaktiviere die Übersetzung im Launcher und schließe ihn.
3. Verschiebe ausschließlich die zugehörigen Übersetzungsordner aus `mods`. Behalte PatchLib, wenn andere Mods sie benötigen.
4. Beachte vor dem Laden die [Hinweise zu bestehenden Spielständen](Hilfe.md).

[Zurück zur Startseite](../README.md)
