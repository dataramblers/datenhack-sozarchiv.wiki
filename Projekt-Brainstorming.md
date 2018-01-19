## Zusammenfassend Stand der Dinge (10.01.)

Auf Grund eurer Vorschläge sehe ich vier Richtungen, in der ein Projekt gehen könnte, nämlich Erarbeitung von Tools bzw. Verfahren
- zur Anreicherung von Metadaten,
- zur Visualisierung von Metadaten,
- für Bildannotation oder
- für die Exploration des Bestandes

Da wir wohl alle nur über sehr beschränkte zeitliche Ressourcen verfügen, schlage ich vor, dass wir uns auf einen oder höchstens zwei der Themenkomplexe konzentrieren und unser weiteres Brainstorming entsprechend fokussieren. Ich sehe meine Fähigkeiten am ehesten in den ersten zwei Komplexen, bin aber auch durchaus offen für die anderen beiden. Wo seht ihr euch am ehesten?

Weiter denke ich, dass wir uns auf ein einziges Datenset konzentrieren sollten, auch wenn die App idealerweise so generisch ist, dass ohne weitres auch andere Bilddaten eingespielt werden können. 

Für das weitere Vorgehen sehe ich folgende Eckpunkte:

1. [ ] Auswahl Datenset (möglichst bald, nach Rückmeldung eurerseits)
2. [ ] Festlegen der Art des Projektes (ebenfalls möglichst bald)
3. [ ] Fokussiertes Brainstorming (auf Wiki). Ziele: Umfang und Zweck der Applikation festgelegt; Features und zu verwendende Tools aufgelistet; Entwicklungsschritte definiert. Abschluss möglichst bis Ende Monat
4. [ ] Aufteilung der Arbeiten nach Interesse, Expertise und zeitlichen Ressourcen (ab Februar). Neben der eigentlichen Entwicklung sehe ich weitere Aufgaben im Testing (UI und UX), ideelle Begleitung des Projektes (fachliche Inputs geben etc.), Koordination, ev. Kommunikation gegen aussen
5. [ ] Aufsetzen der Infrastruktur, Implementierung (bis Anfang Mai), kontinuierliches Testing
6. [ ] Beta-Testing
7. [ ] Abschluss Mitte Mai

## Mögliche Quellen

- [Bildarchiv des Schweizerischen Arbeiterhilfswerks (SAH)](https://data.stadt-zuerich.ch/dataset/sozialarchiv-sah)
- [Bildarchiv des Lebensmittelverein Zürich (LVZ)](https://data.stadt-zuerich.ch/dataset/sozialarchiv-lvz)
- [Fotosammlung: Wandervogel - Schweizerischer Bund für alkoholfreie Jugendwanderungen](https://data.stadt-zuerich.ch/dataset/sozialarchiv-wandervogel)

Vorhandene Metadaten für alle drei Quellen:

- Signatur: Eindeutige Signatur des Fotos (Typ: CHAR)
- Titel: Titel und Beschreibung des Fotos (Typ: CHAR)
- Zeit: Zeitangabe, wann das Foto entstanden ist. Das Attribut beinhaltet verschiedene Zeitgruppierungen. Z.B. «Neuzeit;20.Jh;1901-1950;1941-1950; 1944». (Typ: CHAR)
- Ort: Ortsangabe, wo das Foto geschossen wurde. Das Attribut beinhaltet verschiedene räumliche Gruppierungen: «Kontinent;Land;Region;Ort». Z.B. «Europa;Frankreich;Rhône-Alpes;Lyon». (Typ: CHAR)

Vorhandene Schnittstellen/Auslieferungsformen der Daten (für alle drei Quellen):

- keine Schnittstellen zu einer Datenbankhaltung [??Ist das korrekt, ich habe jedenfalls keine gefunden??] [Mir ist auch keine bekannt -> Wir brauchen auf jeden Fall eine Bildserver-Lösung]
- Bilder: tif-Dateien stehen gezippt auf der Webseite bereit
- Metadaten: stehen in einer csv-Datei auf der Webseite bereit

### Meinungsbild, welche Quelle wir (primär) nehmen wollen:

- Andrea: Habe keine super starken Präferenzen. Von der Datenstruktur und den Formaten scheinen mir alle drei quasi identisch zu sein. Inhaltlich interessiert mich der LVZ am wenigsten, und beim Wandervogelverein habe ich ein bisschen Bedenken, dass das völkisch-gruselig werden könnte.
- Sebastian: Meine Präferenz liegt bei der Fotosammlung des SAH

## Vorschläge, Ideen, Links für das Datenhack-Projekt

### Use Cases, User Stories

Mehr oder weniger wilde Spekulationen. Bitte gerne ändern! Und ergänzen sowieso!

- Als Archivnutzerin möchte ich ein Bild und die zugehörigen Metadaten in einer Ansicht anschauen.
- Als Archivnutzerin möchte ich eine Liste der Bildtitel aller Bilder von einem bestimmten Ort, in Kombination mit einer bestimmten Zeit überfliegen, um anhand der Bildtitel möglicherweise interessante Bilder für mich zu finden. Wenn ich vom Titel her denke, dass mich ein Bild interessieren könnte, möchte ich mit minimalstem Aufwand einen Blick darauf werfen, um zu sehen, ob es ist, was ich dachte (z.B. per Mouse-Over wie bei e-codices, oder per Klick).
- Als Archivnutzerin möchte ich die Bildertitel durchsuchen, um für mich interessante Bilder zu finden. Mein Suchbegriff soll möglichst semantisch "übersetzt" werden, damit ich alle inhaltlich relevanten Bilder finde.
- Als Archivnutzerin (SAH) möchte ich Bilder nach inhaltlichen Eigenschaften des Abgebildeten filtern, z.B. nach: abgebildete Personen (z.B. Kinder, Erwachsene, Geschlecht), abgebildete Tätigkeiten (z.B. spielen, demonstrieren, in Empfang nehmen), Institution oder Anlass (z.B. Fabrik xy, Fest xy)
- Als Archivnutzer möchte ich Bilder inhaltlich geordnet durchsehen können, um einen Eindruck von der inhaltlichen Qualität des Bestandes zu kriegen
- Als Modeforscherin interessieren mich die abgebildeten Kleider der 40er und 50er Jahre.
- Als Möbelforscherin interessieren mich die abgebildeten Möbel, die vom SAH gespendet wurden.
- Als Kunstwissenschaftlerin interessieren mich fotografisch-ästhetische Eigenschaften der Bilder (z.B. Komposition, Ausschnitt, ...?).
- Als Historikerin der Arbeiterschicht interessieren mich...???
- Wenn mich ein Bild von einem Ort interessiert, den ich nicht kenne, möchte ich per Klick auf den genannten Ort den Ort auf der Karte sehen und mehr Informationen dazu erhalten, insbesondere Informationen über die spezifische Beziehung des SAH zu diesem Ort.
- Als SAH-Forscherin möchte ich den Umfang und die Struktur des Gesamtbestandes verstehen, um meine Funde wissenschaftlich fundiert methodisch einzuordnen (z.B. hinsichtlich Repräsentativität). Dafür möchte ich zum Beispiel sehen, wieviele Bilder anteilig pro Ort oder pro Zeitraum vorhanden sind, und wie dies im Verhältnis zur Aktivitäts-Intensität des SAH an diesen Orten und zu diesen Zeiten steht.
- Als politisch interessierter Alltagsmensch möchte ich mal eine etwas andere Postkarte zu meinem Wohn- oder Ferienort erstellen, zum Beispiel, um einen besonderen Urlaubsgruß oder einen Gruß zum 1. Mai zu verschicken. Oder ich möchte eine besondere Glückwunschkarte zum Geburtstag einer politisch interessierten Freundin kreieren, mit einem Foto, das an deren Geburtstag aufgenommen wurde.
- Als Verlag möchte ich attraktive Bilder für informative Kalender finden.
- Als Bildagentur möchte ich Bilder mit berühmten Personen finden. [Oder wie oder was suchen Bildagenturen? Gibt es die überhaupt noch?]
- Als Archivnutzerin möchte ich Bilder markieren, die ich interessant finde. Das Programm soll entdecken, sobald es zwischen meinen markierten Bildern Ähnlichkeiten gibt, und soll mir weitere ähnliche Bilder anzeigen. ("ähnlich" könnte alles mögliche sein, von Mustererkennung im Bild über Metadaten über Wörter im Titel-Feld, bis zu ...).
- Als Forscherin möchte ich Bilder taggen und gruppieren, um meine bisherigen Funde später gleich wieder zu finden und zu überblicken, sowie als ersten Auswertungsschritt für meine Forschungsfrage.
- Als Archiv, das wenig Finanzmittel hat, möchte ich die Metadaten, die Forschende während ihrer Arbeit mit meinem Archivmaterial kreieren, in meine Bestandsbeschreibung einfliessen lassen.
- Als Forscherin, die nur exemplarisch mit Bildern arbeitet, möchte ich Bilder in meinem Literaturverwaltungsprogramm mit verwalten.
- Als historisch interessierte Person möchte ich eine Diashow aus Archivbildern als Bildschirmschoner laufen lassen.
- Als Popular-Culture-Fan möchte ich (Poster, Magnete, Blechschilder, ???) aus den Werbeplakaten des LVZ machen.
- Als Ausstellungskuratorin suche ich ausstellungsgeeignete, repräsentative Bilder im Archivbestand.
- Als Forscherin zum Thema xy möchte ich Bilder und Daten aus anderen relevanten Archiven, Datenbanken und Informationsquellen direkt mit nutzen, oder zumindest eine Linkliste aller für mich relevanten Datenquellen angezeigt bekommen.
- Als enthusiastische Hobbyforscherin möchte ich die Möglichkeit haben, Metadaten zu den Bildern zu ergänzen und diese für andere sichtbar zu machen
- Als ebenso enthusiastischer Hobbyforscher möchte ich Personen, Gegenstände etc. auf den Bildern taggen können und diese Tags mit anderen teilen
- Als faule, doch kenntnisreiche Hobbyforscherin möchte ich eine Rangliste der "Top-Kontribuierenden" haben, um meinen Ehrgeiz anzustacheln
- Als Archivarin möchte ich mit wenig IT-Kenntnissen weitere Bestände über die Software zugänglich machen


### Anreicherung und Verlinkung von Metadaten
- Anreichern / Erweitern der bereits vorhandenen Daten
- Serialisierungsbackend
- Austausch / Verlinkung der Daten mit grösseren sets (speziell wikidata)

### Visualisierungen von Metadaten
- Anordnung auf Zeitachse (da vielfach vorhanden)
- Anordnung auf Karte (da vielfach vorhanden)
- Anregung: In Handschriftensammlung anhand von verschiedenen Metadaten stufenweise eintauchen, wobei bei jeder Auswahl die gesamte Sammlung wie in einem Diagramm visualisiert wird: [Demonstrator](https://uclab.fh-potsdam.de/fw4/), [Screenshots](https://uclab.fh-potsdam.de/vikus/) (falls Demonstrator nicht läuft)
- Anregung: Visualisierung Münzkabinett mit interessanter Implementation von Auswahl-Filtern: [Visualisierung](https://uclab.fh-potsdam.de/coins/), [Auswahl-Filter](http://ikmk.smb.museum/tag_search?lang=de)

### Innovativer Bildviewer
- "Spaziergänge" durch eine Sammlung, basierend auf IIIF
  - Spaziergang durch Kunstgalerie ([Digirati](https://digirati.com)): [Demonstrator](http://digirati-co-uk.github.io/iiif-gallery/src/), [Code](https://github.com/digirati-co-uk/iiif-gallery), [Anmerkungen zum Code](https://github.com/digirati-co-uk/iiif-gallery/blob/master/design-notes.md)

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

[Günter:]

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

- [Andrea:] Ich sehe das genauso wie Günter. Wenn man die tif-Dateien auf einen IIIF-Server stellen würde, könnte man verschiedene bereits vorhandene IIIF-Viewer benutzen. Anders als bei Manuskripten oder Kunstwerken geht es beim Anschauen der Archivbilder wohl eher nicht um Detailansichten, sondern um geschickte Möglichkeiten, durch das Material durchzublättern, es zu entdecken und zu erschließen.

- [Günter:] ich sehr mich im Moment vor allem beim Thema "Anreicherung und Verlinkung von Metadaten" Wenn ich weitere Töpfe aufmache, bin ich restlos verzettelt...

### Hinweise zu Anreicherung und Verlinkung von Metadaten

#### Anreichern / Erweitern der bereits vorhandenen Daten

- [Andrea:] Ich sehe nicht, wie man Ort- und Zeitangabe anreichern/erweitern könnte. Und viel mehr gibts nicht an Metadaten (wenn ich das richtig sehe). Kann jemand ein Beispiel geben?
- [Andrea:] Ich sehe eher das Potenzial zur Standardisierung und Verknüpfung mit Normdaten. Je nach Qualität der Ausgangsdaten könnte das allerdings viel händisches Datenaufräumen bedeuten, und das ist nicht das, was man in einem Hackathon macht, oder?
- [Andrea:] Ich habe mal auszugsweise angeschaut, was im Feld "Titel" eigentlich so drin steht. Jemand, die/der versiert in automatisierten Textanalysen ist, könnte vielleicht aus den Titel-Feldern was rausholen, was als zusätzliche Verschlagwortung verwendbar wäre? Ich bin leider nicht so jemand Versiertes.

#### Serialisierungsbackend

- [Andrea:] Was wäre eine exemplarische Endanwendung, die man mit einem Serialisierungsbackend realisieren könnte, die ohne nicht geht? Ich denke, wir bräuchten etwas Vorzeigbares, was den Nutzen anschaulich macht und womit Leute konkret arbeiten können. Vielleicht ist bei den Use Cases / User Stories was passendes dabei?

#### Austausch / Verlinkung der Daten mit grösseren sets (speziell wikidata)

- [Andrea:] Wir können mit Orten und mit Zeiten verlinken. Mehr Metadaten haben wir nicht. Aber Orte und Zeiten sind so generisch, dass sich daraus keine weiteren interessanten "Hangelpfade" in einer Graphenstruktur ergeben. Bzw. zu einem Ort oder zu einer Zeit gibt es jeweils hunderte weiterführende Pfade. Oder an was denkt ihr dabei? Ist z.B. sowas wie "Was war an diesem Tag in dieser Stadt sonst noch los?" realisierbar?
