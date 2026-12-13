# Sonic-Augen
Sonic


## Anleitung

Animierte grüne Augen für einen klassischen ESP32 und zwei runde GC9A01-SPI-Displays mit 240 × 240 Pixeln. Alle fünf Sekunden wird das Augenweiß kräftig blau und blendet über rund zwei Sekunden zurück ins Weiß. Iris, Pupille und Lichtreflex bleiben sichtbar.

[**Firmware-ZIP herunterladen**](./ESP32-GC9A01-Gruene-Augen-Blauer-Hintergrund.zip) · [Bebilderte PDF-Kurzanleitung](./Gruene-Augen-Kurzanleitung.pdf)

### Displays anschließen

Vor dem Verkabeln USB abziehen. Beide Displaystecker zeigen im eingebauten Zustand nach unten. Die fünf Leitungen aus der Tabelle jeweils mit **beiden** Displays verbinden.

| Am GC9A01 | Am ESP32 | Kabelfarbe im Anschlussplan |
| --- | --- | --- |
| VCC | 3V3 | Orange |
| GND | GND | Gelb |
| SCL | D18 / GPIO18 | Grün |
| SDA | D23 / GPIO23 | Blau |
| DC | D27 / GPIO27 | Lila |

Die **CS-Leitungen getrennt** anschließen. Links und rechts gelten von vorne betrachtet.

| Display | CS am ESP32 |
| --- | --- |
| Links | D25 / GPIO25 |
| Rechts | D26 / GPIO26 |

RST kann bei den verwendeten Modulen mit Pull-Widerständen frei bleiben. Stehen beide Bilder auf dem Kopf, in `main/augen_config.h` den Wert `LCD_DREHUNG_180` auf `1` setzen und die Firmware neu bauen.

### Firmware unter Windows aufspielen

1. Das Firmware-ZIP vollständig entpacken und den ESP32 mit einem USB-Datenkabel verbinden.
2. `Flashen.cmd` im entpackten Ordner starten und den erkannten COM-Port übernehmen. Bei mehreren Geräten den Port des ESP32 auswählen.
3. Mit `j` bestätigen. Der Flash-Vorgang ersetzt die vorhandene Firmware. Danach startet die Animation automatisch.

Falls `esptool` fehlt, Python installieren und im Terminal `python -m pip install esptool` ausführen. Ist der COM-Port belegt, den seriellen Monitor schließen.
