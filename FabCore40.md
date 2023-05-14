# Lasercutter

Wir haben einen 40W CO2 Lasercutter im Makerspace. Konkret das Modell [FabCore](https://www.fabcreator.com/fabcore) der Firma [FabCreate](https://www.fabcreator.com).

![Lasercutter](images/Lasercutter.jpg)

Er hat einen Arbeitsbereich von 605x310 mm und kann Material bis zu einer Dicke von 17mm ("sheet material") bzw. 67 mm ("block material") bearbeiten. Weitere Details können z.B. der [Brochüre](https://irp.cdn-website.com/19368759/files/uploaded/FabCore%20Brochure%20A4%20300522.pdf) entnommen werden.
Das offizielle Handbuch findet sich [hier](https://www.fabcreator.com/fabcore-manual).
(TODO: Zugriff aufs Handbuch benötigt Passwort ...)

## Material

Für kleinere Projekte und Tests haben wir Materialreste vorrätig. Schaut idealerweise mal vorbei, bevor Ihr auf Eigeninitiative Material anschafft. Erwiesenermaßen gut funktioniert: Pappelsperrholz, Balsaholz, Finnpappe, MDF Formaldehydfrei, Acryl (Plexiglas), PETG, PLA.

Keinesfalls dürfen PVC (a.k.a. Vinyl), PTFE (Teflon) oder Styrole (ABS, PS, Styropor) geschnitten werden (Vergiftungsgefahr!). Sollte bereits Material vorhanden sein, hier eine Anleitung zum Testen: [Polymer_Identification.pdf](https://github.com/FreieMaker/makerspace/files/11472122/Polymer_Identification.pdf)

## Einschalten

Der Lasercutter und die zugehörige Entlüftung werden gemeinsam über die Steckerleiste an- bzw. ausgeschaltet:

![Lasercutter_Steckerleiste](images/Lasercutter_Steckerleiste.jpg)

## Einstellen des Laserfokus zur Materialoberfläche

Um ein optimales Schneid- bzw. Bearbeitungsergebnis zu erzielen muss der Abstand des Laserkopfes zur Materialoberfläche auf den Fokus des Lasers eingestellt werden. Dies geht sehr einfach über den mitgelieferten Fokus-Puck.

Nach dem Einlegen des Materials wird der Laserkopf mit Hilfe der Pfeiltasten am Bedienpanel über dem Material positioniert. Anschließend wird der Laserkopf mit der silbernen Schraube (siehe Bild) gelöst, so dass er sich frei nach oben und unten bewegen kann. Dann wird der Puck zwischen Laserkopf und Material gelegt und der Kopf auf den Puck aufgesetzt. In dieser Position wird der Laserkopf dann mit der silbernen Schraube wieder fixiert und der Puck vorsichtig herausgezogen. Der Laserkopf sollte nun den passenden Abstand zum Material haben.

![Lasercuter_FokusPuck](images/Lasercutter_FokusPuck.jpg)

## Nullpunkt setzen

Bewege den Laserpointer-Punkt mit den Pfeiltasten am Bedienfeld an die Position die dem grünen kleinen Rechteck links oben in Lightburn entsprechen soll. Drücke am Bedienfeld dann die Taste `Origin`.

Hinweis: Besonders beim Rastern von Graustufenbildern, lasse links etwas mehr Abstand zum Rand des Laserbetts, da der Laserkopf dann links und rechts über das Objekt hinausfahren kann. Ansonsten gibt es mitunter schwer erklärliche Fehlermeldungen am Bedienfeld des Lasercutters.

## Ansteuerung über Lightburn

Die Ansteuerung erfolgt am einfachsten über [Lightburn](https://lightburnsoftware.com/), das auf dem PC rechts neben dem Lasercutter installiert ist.

Eine Einführung in Lightburn findet sich [hier](https://docs.lightburnsoftware.com/BeginnerUITour.html) (Text) bzw. [hier](https://lightburnsoftware.com/pages/tutorials) (Videos-Tutorials).

## Schnelleinstieg für Ungeduldige

### Design vorbereiten

#### Fertige Dateien
Importiere ein SVG/DXF/... (vektorbasiertes) Design oder eine Bitmap-Bilddatei (PNG/BMP/JPG/...). Bitmapskann man in eine Vektorzeichnung umwandeln mit `Werkzeuge` -> `Bild verfolgen`. Ein importiertes Bitmap-Bild kann man auch direkt als graustufen Lasern (ziehe "Rastern" weiter unten).

#### Selbst zeichnen
Mit den Werkzeugs-Icons am linken Rand (oben) wählt man den aktuellen Zeichenmodus aus. Merke: dieser Modus bleibt bis zur Auswahl eines anderen Zeichenmodus bestehen. Deswegen muss man z.B. nach dem Zeichnen eines Rechtecks ausdrücklich zum Auswahlmodus (Mauspfeil) wechseln um das Rechteck zu verschieben.

Links darunter befinden sich Icons für Offset, Boolsche Operationen über mehrere Formen, Rechtecks- und radiale Anordnung, Richtung invertieren, abgerundete Ecken.

Die Icons am oberen Bildschirmrand enthalten die üblichen Operationen zum Dateimanagement, Copy/Paste, Vorschau (Bildschirm-Icon), Gruppierung (Personen-Icons), Spiegelung, Ausrichtung.

### Lasermodus/-modi für die verschiedenen Designkomponenten auswählen

Einzelne Teile (Linienformen/Bitmaps) oder Gruppen von Teilen werden in Lightburn `Ebenen` bzw `Layern` zugeordnet. Die verfügbaren Ebenen sind am unteren Fensterrand als Farbpalette sichtbar (die Farbe hat keine Bedeutung).

Um ein Objekt einer Ebene zuzuordnen, wähle es aus (im Mauszeiger-Auswählmodus) und klicke dann auf eine Farbe.

Alle momentan verwendeten Ebenen siehst Du rechts in der Liste `Schnitte/Ebenen`.

Um verschiedene Laservarianten (rastern, gravieren, schneiden) in einem Design zu unterscheiden, weist man die verschiedenen relevanten Objekte verschiedenen Ebenen zu, so dass unter Schnitte/Ebenen nur diese sichtbar sind. Dann bringt man diese in eine Reihenfolge, so dass die Schnittebene *nach* den Gravurebenen gelistet ist. Die Reihenfolge in der Ebenenliste bestimmt nämlich die Abarbeitungsreihenfolge.

Um einer Ebene bestimmte Schnitteinstellungen zuzuweisen:
 - Wähle sie in Schnitte/Ebenen aus, so dass die Ebene farbig hinterlegt ist
 - Wähle unten rechts den Reiter `Bibliothek` aus um die Einstellungsbibliothek anzuzeigen
 - Klicke Dich durch die Baumstruktur von Material und Materialstärke und selektiere den passenden Einstellungsnamen
 - Klicke rechts daneben den Knopf `Assign` (Einstellung an aktuelle Ebene zuweisen)

Mit den verschieden Ein-/Ausschaltern der Ebenen kann man Ebenen (mitsamt ihrer Objekte) verstecken oder deaktivieren. Die Tool-Ebenen T1 und T2 sind für Hilfslinien etc. gedacht und erscheinen nie in der Liste Schnitte/Ebenen.

Für Bitmap-Bilddateien werden automatisch Einstellungen zum Rastern übernommen. Bitte diese zur Sicherheit kontrollieren, ob ihre Intensität und Geschwindigkeit zumindest in der Nähe von entsprechenden Gravureinstellungen sind.

### Vorschau kontrollieren

Klicke auf das Bildschirmsymbol in der oberen Symbolleiste, um die Schnittvorschau anzuzeigen und zu kontrollieren. Hierbei wird auch die Dauer angezeigt.

Um zu überprüfen, ob sich alle zu schneidenden Objekte innerhalb des eingelegten Materials befinden, klicke am unteren Bildschirmrand auf den Reiter `Laser` und dann auf den Button `Rahmen`. Achte darauf, welche Kontur der Laserpointer abfährt.

### Schnitt/Gravur starten.

Klicke am unteren Bildschirmrand auf den Reiter `Laser`, und dann auf `Start`.


## Sonstiges

Vielleicht schreibt jemand mal einen Treiber für [Visicut](https://github.com/t-oster/VisiCut)?

