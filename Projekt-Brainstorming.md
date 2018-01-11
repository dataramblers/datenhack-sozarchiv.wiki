## Mögliche Quellen

- [Bildarchiv des Schweizerischen Arbeiterhilfswerks (SAH)](https://data.stadt-zuerich.ch/dataset/sozialarchiv-sah)
- [Bildarchiv des Lebensmittelverein Zürich (LVZ)](https://data.stadt-zuerich.ch/dataset/sozialarchiv-lvz)
- [Fotosammlung: Wandervogel - Schweizerischer Bund für alkoholfreie Jugendwanderungen](https://data.stadt-zuerich.ch/dataset/sozialarchiv-wandervogel)

## Vorschläge, Ideen, Links für das Datenhack-Projekt

### Anreicherung und Verlinkung von Metadaten
- Anreichern / Erweitern der bereits vorhandenen Daten
- Serialisierungsbackend
- Austausch / Verlinkung der Daten mit grösseren sets (speziell wikidata)

### Visualisierungen von Metadaten
- Anordnung auf Zeitachse (da vielfach vorhanden)
- Anordnung auf Karte (da vielfach vorhanden)

### Innovativer Bildviewer
- "Spaziergänge" durch eine Sammlung
  - Spaziergang durch Kunstgalerie ([Digirati](https://digirati.com)): [Demonstrator](http://digirati-co-uk.github.io/iiif-gallery/src/), [Code](https://github.com/digirati-co-uk/iiif-gallery), [Anmerkungen zum Code](https://github.com/digirati-co-uk/iiif-gallery/blob/master/design-notes.md)
  - Entlang einer Erzählung ein Objekt anhand einzelner Details erschliessen ([Digirati](https://digirati.com)): [Demonstrator 1](http://ghp.wellcomecollection.org/annotation-viewer/quilt), [Demonstrator 2](http://ghp.wellcomecollection.org/annotation-viewer/quilt/#8)
- Unterschiedliche Umsetzungen für Ausschnittserläuterungen anhand von Holbeins "Die Gesandten" ([Cogapp](https://www.cogapp.com/)):
  - [Basic](http://storiiies.cogapp.com/demos/holbein/basic)
  - [Viewer](http://storiiies.cogapp.com/demos/holbein/viewer)
  - [Zooming](http://storiiies.cogapp.com/demos/holbein/zooming)
- In Handschriftensammlung anhand von Kriterien stufenweise eintauchen, wobei bei jeder Auswahl die gesamte Sammlung wie in einem Diagramm visualisiert wird: [Demonstrator](https://uclab.fh-potsdam.de/fw4/), [Screenshots](https://uclab.fh-potsdam.de/vikus/) (falls Demonstrator nicht läuft)
- Visualisierung Münzkabinett mit interessanter Implementation von Auswahl-Filtern: [Visualisierung](https://uclab.fh-potsdam.de/coins/), [Auswahl-Filter](http://ikmk.smb.museum/tag_search?lang=de)

## Benötigtes Wissen / Tools

- Datenanalyse (Welche Metadaten sind bereits vorhanden? Wo sind Lücken? Wie gut ist die Datenqualität? etc.)
- modernes / flexibles Frontend zur Erfassung der Daten (Angular / React?) [Anm.: Wer hat Erfahrungen mit React?]
- WebAPI. Vorschlag: [API Platform](https://api-platform.com/), weil:
  - von Swissbib bereits benutzt
  - starke Verankerung mit [graphql](http://graphql.org/)
  - gut im Zusammenspiel mit React oder Angular
  - erfährt recht grosse Beachtung in letzter Zeit
- RDF - Vokabular? (mit Bezug zu Wikidata) 
- Backend

## Offene Fragen

- Backend: Graphendatenbank? Triplestore? Documentstore?
- IIIF?
- Kommunikation nach aussen

### Hinweise zu innovativer Bildviewer
- ich finde Bildviewer natürlich sehr schön
- würde jedoch versuchen, etwas zu nehmen was schon da ist
- spontan fallen mir drei Sachen ein
  - Multivio von Rero (mit öffentlichem e-lib Geld finanziert)
    - https://www.multivio.org/main/
    - https://www.frontiersin.org/articles/10.3389/fninf.2014.00053/full
  - DFG Viewer (http://dfg-viewer.de/)
  - IIIF hier fällt mir sponatn der Vortrag von Leander Seige auf dem letzten 34c3 ein
    - https://media.ccc.de/v/34c3-8853-international_image_interoperability_framework_iiif_kulturinstitutionen_schaffen_interoperable_schnittstellen_fur_digitalisiertes_kulturgut
    - Wir kennen Leander recht gut.Ohne mir das im Detail angesehen zu haben, bin ich mir sicher, dass da schon sehr viele nützliche Dinge vorhanden sind
- ich sehr mich im Moment vor allem beim Thema "Anreicherung und Verlinkung von Metadaten" Wenn ich weitere Töpfe aufmache, bin ich restlos verzettelt....   