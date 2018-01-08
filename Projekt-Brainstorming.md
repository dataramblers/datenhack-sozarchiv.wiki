## Quellen

- Bildarchiv des SAH
- Bildarchiv des LVZ (Coop)

## Vorschläge, Ideen, Links für das Datenhack-Projekt

(Kleiner) Service:
- Anreichern / Erweitern der bereits vorhandenen Daten
- Serialisierungsbackend
- Austausch / Verlinkung der Daten mit grösseren sets (speziell wikidata)

Visualisierungen
- Anordnung auf Zeitachse (da vielfach vorhanden)
- Anordnung auf Karte (da vielfach vorhanden)
- "Bilderalben" zur Visualisierung und Exploration einer Sammlung
  * http://digirati-co-uk.github.io/iiif-gallery/src/ by
    https://digirati.com
  * durch eine Kunstgalerie spazieren
  * Design-Notes:
    https://github.com/digirati-co-uk/iiif-gallery/blob/master/design-notes.md

  * http://ghp.wellcomecollection.org/annotation-viewer/quilt by
    https://digirati.com
  * http://ghp.wellcomecollection.org/annotation-viewer/quilt/#8
  * entlang einer Erzählung ein Objekt anhand einzelner Details erschliessen

  * http://storiiies.cogapp.com/demos/holbein/basic by
    https://www.cogapp.com/
  * http://storiiies.cogapp.com/demos/holbein/viewer
  * http://storiiies.cogapp.com/demos/holbein/zooming
  * unterschiedliche Umsetzungen für Ausschnittserläuterungen zu einem
    Bild werden gezeigt. Sehr cool, das mal im Vergleich anhand eines
    Falles zu sehen

  * https://uclab.fh-potsdam.de/fw4/
  * in Handschriftensammlung anhand von Kriterien stufenweise
    eintauchen, wobei bei jeder Auswahl die gesamte Sammlung wie in
    einem Diagramm visualisiert wird
  * falls es nicht läuft, es gibt Screenshots unter
    https://uclab.fh-potsdam.de/vikus/

  * https://uclab.fh-potsdam.de/coins/
  * http://ikmk.smb.museum/tag_search?lang=de
  * Visualisierung Münzkabinett
  * interessante Visualisierung der Auswahl-Filter mit lauter Kästchen
    nebeneinander

## Benötigtes Wissen / Tools

- Datenanalyse (Welche Metadaten sind bereits vorhanden? Wo sind Lücken? Wie gut ist die Datenqualität? etc.)
- RDF - Vokabular? (mit Bezug zu Wikidata) 
- modernes / flexibles Frontend zur Erfassung der Daten (Angular / React?) [Anm.: Wer hat Erfahrungen mit React?]
- Backend (hier würde ich gerne auf https://api-platform.com/ setzen) (wir benutzen es in swissbib.... / seit neuestem starke Verankerung mit graphql / gut im Zusammenspiel mit React oder Angular / recht ausgeprägte Beachtung in der letzten Zeit)
- Kommunikation nach aussen

## Risiken

- Schlechte Metadatenqualität (und Bilder sind zu wenig informativ für Metadatenerfassung)