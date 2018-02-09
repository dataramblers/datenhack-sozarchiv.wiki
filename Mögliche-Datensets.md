Diese Seite listet drei Datensets des Schweizerischen Sozialarchivs, mit denen wir zu Beginn bei der Ideensammlung gestartet sind. Die Seite dient momentan als Fallback- und Hintergrundinfo.

Idealerweise könnte die App so generisch sein, dass ohne weiteres auch andere Bilddaten eingespielt werden können.

## Die drei Datensets:

- [Bildarchiv des Schweizerischen Arbeiterhilfswerks (SAH)](https://data.stadt-zuerich.ch/dataset/sozialarchiv-sah)
- [Bildarchiv des Lebensmittelverein Zürich (LVZ)](https://data.stadt-zuerich.ch/dataset/sozialarchiv-lvz)
- [Fotosammlung: Wandervogel - Schweizerischer Bund für alkoholfreie Jugendwanderungen](https://data.stadt-zuerich.ch/dataset/sozialarchiv-wandervogel)

## Vorhandene Metadaten für alle drei Datensets:

- **Signatur**: Eindeutige Signatur des Fotos (Typ: CHAR)
- **Titel**: Titel und Beschreibung des Fotos (Typ: CHAR)
- **Zeit**: Zeitangabe, wann das Foto entstanden ist. Das Attribut beinhaltet verschiedene Zeitgruppierungen. Z.B. «Neuzeit;20.Jh;1901-1950;1941-1950; 1944». (Typ: CHAR)
- **Ort**: Ortsangabe, wo das Foto geschossen wurde. Das Attribut beinhaltet verschiedene räumliche Gruppierungen: «Kontinent;Land;Region;Ort». Z.B. «Europa;Frankreich;Rhône-Alpes;Lyon». (Typ: CHAR)
- Die Zeit-, Ort- und Schlagwortdaten sind jeweils absteigend von sehr allgemein zu sehr konkret aufgelistet.

## Vorhandene Schnittstellen/Auslieferungsformen der Daten (für alle drei Quellen):

- keine Schnittstellen zu einer Datenbankhaltung [??Ist das korrekt, ich habe jedenfalls keine gefunden??] [Mir ist auch keine bekannt -> Wir brauchen auf jeden Fall eine Bildserver-Lösung]
- Bilder: tif-Dateien stehen gezippt auf der Webseite bereit
- Metadaten: stehen in einer csv-Datei auf der Webseite bereit

## Juchhuu, weitere Metadaten sind aufgetaucht!

- https://www.bild-video-ton.ch/
- werden vom SozArch nicht mit veröffentlicht, sind aber zugänglich
- auf diesen Daten liegt copyright SozArch
- intellektuell erstellte Schlagwörter
- bilden auch die Archivstruktur ab

## Meinungsbild, welche Quelle wir (primär) nehmen wollen:

- Andrea: Habe keine super starken Präferenzen. Von der Datenstruktur und den Formaten scheinen mir alle drei quasi identisch zu sein. Inhaltlich interessiert mich der LVZ am wenigsten, und beim Wandervogelverein habe ich ein bisschen Bedenken, dass das völkisch-gruselig werden könnte.
- Sebastian: Meine Präferenz liegt bei der Fotosammlung des SAH

## Über das Sozialarchiv

Das Sozialarchiv (https://www.sozialarchiv.ch) ist als
Gedächtnisinstitution eine der ersten Anlaufstellen, wenn es um die
Sozial- und Wirtschaftsgeschichte der modernen Schweiz geht.
Dementsprechend sind in ihrem Fundus auch viele interessante
retrodigitalisierte Quellen zu finden, so u.a.:

- Fotosammlung Wandervogel:
https://data.stadt-zuerich.ch/dataset/sozialarchiv-wandervogel
- Bildarchiv Schweizerisches Arbeiterhilfswerk:
https://data.stadt-zuerich.ch/dataset/sozialarchiv-sah
- Bildarchiv Lebensmittelverein:
https://data.stadt-zuerich.ch/dataset/sozialarchiv-lvz

Weitere Datenbestände sind in dieser Liste zu finden, wobei es sich im
Einzelfall jedoch um Quellen unter einer unfreien Lizenz handeln könnte:
https://www.sozialarchiv.ch/spezialseiten/portale-mit-digitalen-quellen/