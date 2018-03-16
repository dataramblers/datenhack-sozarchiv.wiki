## Diskussionspunkte

- Stand Datenhack-Wettbewerb
- Verwendete Lizenzen
- Hosting Infrastruktur: Wo aufsetzen? Längerfristige Perspektive?
   - Aktuell: UB und DigitalOcean
   - Domain dataramblers.io
   - Zugriffe auf Infratsruktur
   - Wie führen wir Deployment aus. Wie kann Infrastruktur reproduziert werden?
- [IIIF: Presentation-API?](https://github.com/dataramblers/datenhack-sozarchiv/issues/6)
  - Mirador
  - Welchen Einfluss auf Middle Layer?
- Middle Layer / API-Platform
  - Was muss das Layer können?
  - Wie generisch ist ein Layer
- [Nachnutzung Afrika-Portal?](https://github.com/dataramblers/datenhack-frontend/issues/2)
  - Welche Usecases deckt das Afrika-Projekt ab?
- Interaction Design
  - Was für Funktionen hat das Frontend?
  - Präzisere / umfangreichere [User stories](https://github.com/dataramblers/datenhack-sozarchiv#use-cases) notwendig? (siehe Requ_Spec_Doku/Use_Cases.mkd)
  - Bitte laufend Ideen für nachfolgende User Stories sammeln. Wann entscheiden?
- Stand Metadaten: Alles da, was wir benötigen?
  - Weitere Anreicherung der Metadaten?
  - Zugang zu Rohdaten (vgl. [Issue #5](https://github.com/dataramblers/datenhack-sozarchiv/issues/5))
  - Problem (?): Die Metadaten enthalten keinen knappen Bildtitel
- Datenmodell
  - Was für ein Datenmodell brauchen wir?
- Anforderungen an Softwarequalität
  - [Umfang von Specs](https://github.com/dataramblers/datenhack-frontend/issues/4)
- [Codingdavinci](https://codingdavinci.de/events/ost/)
  - @guenterh hat die Frage aufgeworfen, ob wir daran teilnehmen wollen.
- Kommunikation
  - Sprache? Vorschlag: Issues und Wiki können in Deutsch sein, alles andere in EN, vor allem zentrale User-Stories-, Spec-Dokumente, sowie die Dokumentation
  - Wo organisatorische und Metadiskussionen führen? In github wäre gut, wegen Nachvollziehbarkeit (nicht Mail). Ein extra Repo dafür? Ein extra Issue dafür?
  - Irgendwelche Tipps und Hinweise untereinander zu unserer bisherigen Arbeitsweise mit github?

## Diskussionsziele
- Architektur / Komponenten definiert
- Hostinglösung für Infrastruktur
- Persistence Layer
  - Elasticsearch als NoSQL-DB? 
  - Wie kommen Daten dahin und wie nachvollziehbar ist z.B eine zusätzliche Anreicherung?
- Verantwortlichkeiten

## Vision des Projekts
- Was sollte eine perfekte Lösung können?
   - Teilweise wurde dies in den Issues angesprochen. Z.B. Crowdsourcing, unabhängig vom SAH Datenbestand, Generell für Fotoarchivbestände usw...