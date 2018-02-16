Welche Technologien und Tools wollen wir verwenden? Wofür benötigen wir Expertise? (immer im Zusammenhang mit möglichen Datensets und möglichen Use Cases)

- Datenanalyse (Welche Metadaten sind bereits vorhanden? Wo sind Lücken? Wie gut ist die Datenqualität? etc.)
- modernes / flexibles Frontend zur Erfassung der Daten (Angular / React?) [Anm.: Wer hat Erfahrungen mit React?]
- WebAPI. Vorschlag: [API Platform](https://api-platform.com/), weil:
  - von Swissbib bereits benutzt
  - starke Verankerung mit [graphql](http://graphql.org/)
  - gut im Zusammenspiel mit React oder Angular
  - erfährt recht grosse Beachtung in letzter Zeit
- RDF-Vokabular? (mit Bezug zu Wikidata) 
- Backend: Graphendatenbank? Triplestore? Documentstore? Bildserver?
- IIIF?
  - Einge [Hintergründe zu IIIF](https://github.com/IIIF/awesome-iiif)
- Text-Processing von CSV-Dateien?
- Triplestore oder ElasticSearch? Was würde uns bei DIESEN Daten ein Triplestore bringen? Aus ElasticSearch könnten wir die Daten als JSON-LD rausspielen, und dann wären sie auch für LOD-Technologien ansprechbar.
- API:
    - aufgepeppte relationale DB als Data Provider, dann kann man zwischen verschiedenen Backend hin- und her-wechseln.
    - [Hydra](http://www.hydra-cg.com/): Versuch einer Standardisierung von REST-Kommunikation, REST-Server teilt dem Client mit, wie man mit ihm kommuniziert, dadurch muss man den Client nicht extra serverspezifisch bauen. Ist inzwischen vom WWWC anerkannt

- Kommunikation nach aussen?