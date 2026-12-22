# Klopapierhalter für Heizkörperstäbe

**Deutsch** | [English](README.en.md)

Ein 3D-gedruckter Klopapierhalter, der ohne Werkzeug an zwei waagerechte, runde Heizkörperstäbe passt. Der obere Haken trägt das Gewicht, der untere Clip soll das Wegkippen verhindern.

![Vorschau des Halters](ansicht/klopapierhalter-vorschau.png)

> **Stand:** am Computer entworfen und berechnet, noch nicht gedruckt oder am Heizkörper getestet.

## Größen

Miss zuerst den Stabdurchmesser und den Abstand von Stabmitte zu Stabmitte. Das ist dasselbe Maß wie von Oberkante zu Oberkante.

| Durchmesser | Abstand | Halter | Probestück | Sicherheit Aufstützen | Sicherheit Ziehen |
|---|---|---|---|---|---|
| 20 mm | 40 mm | [Halter](druck/halter_d20_a40.3mf), 106 g | [Probestück](druck/probestueck_d20_a40.3mf), 14 g | 2,87 | 2,25 |
| 20 mm | 44 mm | [Halter](druck/halter_d20_a44.3mf), 107 g | [Probestück](druck/probestueck_d20_a44.3mf), 14 g | 2,85 | 2,31 |
| 20 mm | 50 mm | [Halter](druck/halter_d20_a50.3mf), 110 g | [Probestück](druck/probestueck_d20_a50.3mf), 15 g | 2,94 | 2,22 |
| 22 mm | 40 mm | [Halter](druck/halter_d22_a40.3mf), 107 g | [Probestück](druck/probestueck_d22_a40.3mf), 14 g | 2,80 | 2,22 |
| 22 mm | 44 mm | [Halter](druck/halter_d22_a44.3mf), 109 g | [Probestück](druck/probestueck_d22_a44.3mf), 15 g | 2,79 | 2,24 |
| 22 mm | 50 mm | [Halter](druck/halter_d22_a50.3mf), 111 g | [Probestück](druck/probestueck_d22_a50.3mf), 16 g | 2,76 | 2,24 |
| 22,3 mm | 40 mm | [Halter](druck/halter_d22.3_a40.3mf), 107 g | [Probestück](druck/probestueck_d22.3_a40.3mf), 14 g | 2,78 | 2,21 |
| 22,3 mm | 44 mm | [Halter](druck/halter_d22.3_a44.3mf), 109 g | [Probestück](druck/probestueck_d22.3_a44.3mf), 15 g | 2,76 | 2,24 |
| 22,3 mm | 50 mm | [Halter](druck/halter_d22.3_a50.3mf), 111 g | [Probestück](druck/probestueck_d22.3_a50.3mf), 16 g | 2,71 | 2,22 |
| 25 mm | 44 mm | [Halter](druck/halter_d25_a44.3mf), 110 g | [Probestück](druck/probestueck_d25_a44.3mf), 16 g | 2,75 | 2,17 |
| 25 mm | 50 mm | [Halter](druck/halter_d25_a50.3mf), 112 g | [Probestück](druck/probestueck_d25_a50.3mf), 17 g | 2,68 | 2,23 |

- **Clip:** Alle Größen nutzen dasselbe, noch ungetestete Spiel. Deshalb immer zuerst das Probestück drucken.
- **25 mm mit 40 mm Abstand** fehlt: Der Spalt ist zu schmal, die Prüfung fand keinen Weg, den Haken einzuhängen.
- **Rolle:** bis 120 mm Durchmesser und 104 mm Breite, Papphülse innen mehr als 37 mm
- **Platz hinter den Stäben:** etwa 10 mm empfohlen
- **Dateinamen:** `d` ist der Durchmesser, `a` der Abstand von Mitte zu Mitte.

## Drucken

1. Zuerst das Probestück in deiner Größe drucken und am kalten Heizkörper testen.
2. Klemmt der Clip gut, den Halter in derselben Größe drucken.

- **Material:** PETG. PLA kann am warmen Heizkörper weich werden.
- **Halter:** 5 Wände, 25 % Füllung. Im Slicer prüfen, ob das übernommen wurde.
- **Ausrichtung:** wie in der Datei, auf der Seite liegend. Laut Prüfung sind keine Stützen nötig.

## Einhängen

1. Heizkörper abkühlen lassen.
2. Das Teil unten etwa 10 bis 13° nach vorn kippen und den Haken von oben über den Stab setzen.
3. Unten andrücken, bis der Clip einrastet.

## Belastung

Geschätzte Rechenwerte, Ziel war mindestens 2-fache Sicherheit bei höchstens 6 mm Durchbiegung:

| Last | Sicherheit | Durchbiegung |
|---|---|---|
| Aufstützen: 3 kg am äußeren Ende | 2,68- bis 2,94-fach | 4,0 bis 4,4 mm |
| Ziehen mit 30 N (etwa 3 kg) | 2,17- bis 2,31-fach | 4,9 bis 5,0 mm |

Bei schlechter Schichthaftung kann der Halter schon unter diesen Lasten brechen. **Nicht daran festhalten oder aufstützen.** Klemmkraft des Clips und dauerhafte Wärme sind nicht getestet. Den Entwurf vor der Nutzung von jemandem mit Erfahrung prüfen lassen.

## Dateien

- `druck/`: Druckdateien (3MF)
- `ansicht/`: Bilder und drehbare 3D-Ansichten der Größe 22,3 mm / 44 mm. Die HTML-Dateien herunterladen und im Browser öffnen, WebGL ist nicht nötig.
- `modell/`: bearbeitbare Quelldateien im Textformat Partdown (Claude, 3D Builds). Durchmesser und Abstand stehen als `bar_d` und `pitch` in `modell/halter/main.asm.txt`, eingestellt sind 22,3 und 44 mm.

## Idee

Angeregt vom [Radiator Towel Hook auf Printables](https://www.printables.com/model/148277-radiator-towel-hook-different-sizes-for-all-common). Dieses Modell wurde eigenständig konstruiert und enthält keine Dateien daraus.

## Lizenz

[Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de), vollständiger Text in [LICENSE](LICENSE). Sie gilt für alle Dateien in diesem Repo: Druckdateien, Modellquellen, 3D-Ansichten, Bilder und Texte. Du darfst sie nutzen, verändern und weitergeben, auch kommerziell. Nenne dabei **alaschgari** als Urheber, verlinke dieses Repo und die Lizenz und gib an, ob du etwas geändert hast.
