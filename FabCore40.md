# Lasercutter

Wir haben einen 40W CO2 Lasercutter im Makerspace. Konkret das Modell [FabCore](https://www.fabcreator.com/fabcore) der Firma [FabCreate](https://www.fabcreator.com).

![Lasercutter](images/Lasercutter.jpg)

Er hat einen Arbeitsbereich von 605x310 mm und kann Material bis zu einer Dicke von 17mm ("sheet material") bzw. 67 mm ("block material") bearbeiten. Weitere Details können z.B. der [Brochüre](https://irp.cdn-website.com/19368759/files/uploaded/FabCore%20Brochure%20A4%20300522.pdf) entnommen werden.
Das offizielle Handbuch findet sich [hier](https://www.fabcreator.com/fabcore-manual).
(TODO: Zugriff aufs Handbuch benötigt Passwort ...)

## Einschalten

Der Lasercutter und die zugehörige Entlüftung werden gemeinsam über die Steckerleiste an- bzw. ausgeschaltet:

![Lasercutter_Steckerleiste](images/Lasercutter_Steckerleiste.jpg)

## Einstellen des Laserfokus zur Materialoberfläche

Um ein optimales Schneid- bzw. Bearbeitungsergebnis zu erzielen muss der Abstand des Laserkopfes zur Materialoberfläche auf den Fokus des Lasers eingestellt werden. Dies geht sehr einfach über den mitgelieferten Fokus-Puck.

Nach dem Einlegen des Materials wird der Laserkopf mit Hilfe der Pfeiltasten am Bedienpanel über dem Material positioniert. Anschließend wird der Laserkopf mit der silbernen Schraube (siehe Bild) gelöst, so dass er sich frei nach oben und unten bewegen kann. Dann wird der Puck zwischen Laserkopf und Material gelegt und der Kopf auf den Puck aufgesetzt. In dieser Position wird der Laserkopf dann mit der silbernen Schraube wieder fixiert und der Puck vorsichtig herausgezogen. Der Laserkopf sollte nun den passenden Abstand zum Material haben.

![Lasercuter_FokusPuck](images/Lasercutter_FokusPuck.jpg)

## Ansteuerung über Lightburn

Die Ansteuerung erfolgt am einfachsten über [Lightburn](https://lightburnsoftware.com/), das auf dem PC rechts neben dem Lasercutter installiert ist.

Eine Einführung in Lightburn findet sich [hier](https://docs.lightburnsoftware.com/BeginnerUITour.html) (Text) bzw. [hier](https://lightburnsoftware.com/pages/tutorials) (Videos-Tutorials).

### Schnelleinstieg für Ungeduldige

Mit den Werkzeugs-Icons am linken Rand wählt man den aktuellen Bearbeitungsmodus aus. Merke: dieser Modus bleibt solange bestehen bis man einen Anderen auswählt. Deswegen muss man z.B. nach dem Zeichnen eines Rechtecks zum Auswahlmodus (Mauspfeil) wechseln um das Rechteck zu verschieben.

TODO weiter...

## Sonstiges

Vielleicht schreibt jemand mal einen Treiber für [Visicut](https://github.com/t-oster/VisiCut)?

