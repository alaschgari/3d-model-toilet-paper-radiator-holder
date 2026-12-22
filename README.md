# Klopapierhalter für Heizkörperstäbe

**Deutsch** | [English](README.en.md)

Ein 3D-gedruckter Klopapierhalter, der ohne Werkzeug an zwei waagerechte, runde Heizkörperstäbe passt. Der obere Haken trägt das Gewicht, der untere Clip soll das Wegkippen verhindern.

![Vorschau des Halters](ansicht/klopapierhalter-vorschau.png)

> **Stand:** am Computer entworfen und berechnet, noch nicht gedruckt oder am Heizkörper getestet.

## Maße

| | |
|---|---|
| Stabdurchmesser | 22,3 mm |
| Stababstand, Mitte zu Mitte | 44 mm |
| Rolle | bis 120 mm Durchmesser und 104 mm Breite |
| Papphülse | innen mehr als 37 mm |
| Platz hinter den Stäben | etwa 10 mm empfohlen |

Die Dateinamen nennen die Maße: `d` ist der Durchmesser, `a` der Abstand von Mitte zu Mitte.

## Drucken

1. Zuerst `druck/probestueck_d22.3_a44.3mf` drucken (etwa 15 g) und am kalten Heizkörper testen.
2. Klemmt der Clip gut, `druck/halter_d22.3_a44.3mf` drucken (etwa 109 g).

- **Material:** PETG. PLA kann am warmen Heizkörper weich werden.
- **Halter:** 5 Wände, 25 % Füllung. Im Slicer prüfen, ob das übernommen wurde.
- **Ausrichtung:** wie in der Datei, auf der Seite liegend. Laut Prüfung sind keine Stützen nötig.

## Einhängen

1. Heizkörper abkühlen lassen.
2. Das Teil unten etwa 10 bis 13° nach vorn kippen und den Haken von oben über den Stab setzen.
3. Unten andrücken, bis der Clip einrastet.

## Belastung

Geschätzte Rechenwerte, Ziel war mindestens 2-fache Sicherheit:

| Last | Sicherheit | Durchbiegung |
|---|---|---|
| 3 kg am äußeren Ende | 2,76-fach | 4,2 mm |
| Ziehen mit 30 N (etwa 3 kg) | 2,24-fach | 5,0 mm |

Bei schlechter Schichthaftung kann der Halter schon unter diesen Lasten brechen. **Nicht daran festhalten oder aufstützen.** Klemmkraft des Clips und dauerhafte Wärme sind nicht getestet. Den Entwurf vor der Nutzung von jemandem mit Erfahrung prüfen lassen.

## Dateien

- `druck/`: Druckdateien (3MF)
- `ansicht/`: Bilder und drehbare 3D-Ansichten. Die HTML-Dateien herunterladen und im Browser öffnen, WebGL ist nicht nötig.
- `modell/`: bearbeitbare Quelldateien im Textformat Partdown (Claude, 3D Builds). Durchmesser und Abstand stehen als `bar_d` und `pitch` in `modell/halter/main.asm.txt`.

## Idee

Angeregt vom [Radiator Towel Hook auf Printables](https://www.printables.com/model/148277-radiator-towel-hook-different-sizes-for-all-common). Dieses Modell wurde eigenständig konstruiert und enthält keine Dateien daraus.

## Lizenz

[Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de), vollständiger Text in [LICENSE](LICENSE). Sie gilt für alle Dateien in diesem Repo: Druckdateien, Modellquellen, 3D-Ansichten, Bilder und Texte. Du darfst sie nutzen, verändern und weitergeben, auch kommerziell. Nenne dabei **alaschgari** als Urheber, verlinke dieses Repo und die Lizenz und gib an, ob du etwas geändert hast.
