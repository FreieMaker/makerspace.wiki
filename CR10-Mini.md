Unser CR-10 Mini ist ein recht zuverlässiger mittelgroßer Drucker, dessen Einstellungen wir für Gebrauchsobjekte optimiert haben.

[Zugriff über Octoprint](http://cr10mini) ist im lokalen WLAN möglich (Zugangsdaten bei Betreuern erfragen).

<img width="800" alt="grafik" src="https://user-images.githubusercontent.com/4430527/194406050-9311b4e0-e65d-4712-9474-2c58189e7032.png">

## Was ist nötig?
 - 3D-Modell zum Drucken (Datei mit Endung stl, step, 3mf oder obj). Wenn Du selbst etwas konstruieren möchtest, sprich uns gerne an.

## Was ist nicht nötig?
Damit Andere den Drucker ebenso einfach verwenden können, bitte keine Änderungen am Drucker vornehmen (also nicht das Bett leveln, Firmwareparameter oder Verkabelung ändern) und bitte auch eventuell geänderte Einstellungen in PrusaSlicer nicht speichern.  

## Vorbereitung am PC und Druck:
 1. Falls noch nicht geschehen, Tower-PC einschalten und Programm PrusaSlicer starten
 2. 3D-Modell in PrusaSlicer ziehen und gegebenenfalls ausrichten ([mehr dazu](https://help.prusa3d.com/de/article/erster-druck-mit-prusaslicer_1753))
 3. Sicherstellen, dass in der rechten Spalte als Drucker `CR10Mini Octoprint` ausgewählt ist
 4. Das korrekte Filament auswählen (z.B. für PLA `CR10M Generic PLA`)
 5. Die gewünschte Druckeinstellung auswählen. Die Möglichkeiten sind:
   - `0.20mm Standard` = Kompromiss zwischen Geschwindigkeit und Qualität - für die meisten Objekte empfohlen
   - `0.32mm Rough` = schnellerer Druck, auffallendere Schichtlinien
   - `0.44mm Max Speed` = schnellstmöglicher noch maßhaltiger Druck (nur PLA!)
   - `0.16mm Optimal` = feinere Details, längerer Druck (Falls zudem eine bessere optische Qualität erwünscht ist, und schlechtere mechanische Eigenschaften akzeptabel sind, so kann zudem die Temperatur in den Filamenteinstellungen vorübergehend um 5-10 Grad verringert werden)
   - `0.12mm Fine` = feinstmöglicher Druck, nur für kleine Objekte geeignet (Bitte beachte, dass die Qualität von Details in der Draufsicht kaum durch diese Einstellungen beeinflusst werden kann. Diese werden vor allem durch die verbaute 0.6mm-Düse bestimmt.)
<img width="432" alt="grafik" src="https://user-images.githubusercontent.com/4430527/193908516-1a00ca73-b1f8-4319-819f-5bddb7bf7c0a.png">

 6. Falls nötig [Stützstrukturen einstellen](https://help.prusa3d.com/de/article/stutzstrukturen_1698) (Falls hier Unsicherheit besteht kann dies auch später geschehen, siehe Punkt 8)
 7. Falls erforderlich Fülldichte ändern (die voreingestellten 15% passen für die allermeisten Objekte)
 8. Mit dem Stapelsymbol links unten die Vorschau auswählen und den vorbereiteten Druck kontrollieren ([mehr dazu](https://help.prusa3d.com/de/article/erster-druck-mit-prusaslicer_1753)). Unten in der rechten Spalte wird die Druckdauer angezeigt. Man kann sich jetzt auch noch problemlos umentscheiden und andere Einstellungen wählen. Die Vorschau und geschätzte Druckzeit aktualisieren sich automatisch.

<img width="211" alt="grafik" src="https://user-images.githubusercontent.com/4430527/193911171-15ec0873-8dca-4261-825d-1aeb2f729e31.png">

 9. Den Drucker an der Mehrfachsteckdose einschalten
10. Kontrollieren: PLA-Filament ist eingelegt und nicht verheddert, das Druckbett ist frei und sauber, es ist kein Metallclip links an der Vorderkante befestigt, und das Bett lässt sich ganz bis an den hinteren Anschlag schieben, ohne dass das Kabel links hinten irgendwo gegen stößt. 
11. Um den Druck zum Drucker zu senden, in PrusaSlicer rechts unten auf den kleinen "G"-Button klicken. Im Dialog gegebenenfalls den Dateinamen anpassen und auf "Uploaden und Drucken" klicken. Der Drucker sollte jetzt mit dem Aufheizen und anschließend dem Druck beginnen.

<img width="416" alt="grafik" src="https://user-images.githubusercontent.com/4430527/199839026-d5ecb787-23a0-48e5-a1f5-cf426c2d65f3.png">
<img width="462" alt="grafik" src="https://user-images.githubusercontent.com/4430527/199839249-9d35f40b-452b-4bcd-a5cc-852a7a85de8b.png">

12. Der Druck findet statt. Weitere Steuerung oder Abbruch des laufenden Drucks ist über das [Octoprint-Webinterface](http://cr10mini/) möglich (siehe auch grünes Icon auf dem Desktop des Towers).
13. Das Objekt ablösen (ohne Werkzeug und ohne Kraft). Falls es sich nicht (leicht) löst, die Metallclips entfernen und die magnetische Druckoberfläche abnehmen. Durch vorsichtiges biegen (nicht knicken) lässt sich der Druck sehr leicht "abschälen".


## Alternative: Drucken mit Micro-SD-Karte (statt Octoprint)

Micro-SD-Karten und USB-Adapter sind in der Regel vor Ort vorhanden. Falls verfügbar, bitte sicherheitshalber mitbringen.

Folge obiger Anleitung bis einschließlich Schritt 8, und dann geht es hier weiter:

 9. Die SD-Karte am Tower-PC einführen. In PrusaSlicer erscheint ganz rechts unten ein kleiner Button zum exportieren auf den Wechseldatenträger. Hiermit das Ergebnis auf die SD-Karte exportieren und anschließend die SD-Karte mittels der nachfolgend angezeigten Meldung auswerfen.

<img width="436" alt="grafik" src="https://user-images.githubusercontent.com/4430527/193913936-cbc60245-c541-40e7-a19b-38bb928d97f5.png">
<img width="390" alt="grafik" src="https://user-images.githubusercontent.com/4430527/193914345-0271f9cb-1750-40e9-8d71-12ecb707c584.png">

10. Falls gewünscht, die Datei mit dem Vorbereiteten Druck als 3mf-Datei speichern. Bitte *keine* geänderten Einstellungen speichern.
11. Die SD-Karte in die SD-Kartenleserverlängerung einsetzen (Kontakte nach unten)
12. Den Drucker an der Mehrfachsteckdose einschalten
13. Kontrollieren: PLA-Filament ist eingelegt und nicht verheddert, das Druckbett ist frei und sauber, es ist kein Metallclip links an der Vorderkante befestigt, und das Bett lässt sich ganz bis an den hinteren Anschlag schieben, ohne dass das Kabel links hinten irgendwo gegen stößt. 
14. Den Drehschalter am Display drücken und im Menü ganz unten "Print from SD" auswählen und anschließend bestätigen
15. Der Druck findet statt
16. Das Objekt ablösen (ohne Werkzeug und ohne Kraft). Falls es sich nicht (leicht) löst, die Metallclips entfernen und die magnetische Druckoberfläche abnehmen. Durch vorsichtiges biegen (nicht knicken) lässt sich der Druck sehr leicht "abschälen".

## Infos für Betreuer:
Beim Abschließen des Makerspaces bitte vor dem Ausschalten der Mehrfachsteckdose [Octoprint herunterfahren](http://cr10mini) und nachsehen, ob der Drucker bereits kontrolliert abgekühlt is (80 Grad oder weniger).

<details><summary>Notizen zur Octoprint-Konfiguration</summary>

GPIO Nutzung auf nicht-Raspberry Pis: [https://community.octoprint.org/t/notes-to-installing-octoprint-on-armbain/40278/](https://community.octoprint.org/t/notes-to-installing-octoprint-on-armbain/40278/)

GPIO PSU Control Plugin: [https://plugins.octoprint.org/plugins/psucontrol_opigpio/](https://plugins.octoprint.org/plugins/psucontrol_opigpio/)
</details>