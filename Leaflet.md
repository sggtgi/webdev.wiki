[Leaflet](https://leafletjs.com/) ist eine open-source JavaScript library zur Erstellung interaktiver Karten. [Hier](https://leafletjs.com/examples/quick-start/) findet ihr ein gutes Tutorial für Einsteiger in dem die notwendigen Schritte zur Vorbereitung der Seite und das Hinzufügen von Elementen zur Karte kurz erklärt werden. Die Schritte werden im Folgenden aber mit für uns interessanten Inhalten erläutert. 

Außerdem findet ihr auf den Seiten auch die Leaflet [Dokumentation](https://leafletjs.com/reference-1.7.1.html). Diese kann sehr hilfreich sein, wenn man Einstellungen und Verhalten von Funktionen nachschauen oder anpassen möchte und ist für die meisten "guten" libraries vorhanden.

# Libraries

Libraries werden wie eigene Skripte im head zur Webseite geladen. Dabei gibt es unterschiedliche Möglichkeiten. Erstens kann man libraries lokal oder mit Hilfe eines sogenannten package-Managers installieren und dann z.B. so 

`<script src="/path/to/leaflet.js"></script>` 

einladen. Wir nutzen aber erstmal den einfacheren Weg und laden eine gehostete Version, für die keine Installation notwendig ist. Bei Leaflet müssen dabei sowohl eine CSS als auch eine JavaScript Datei geladen werden. Das sieht dann wie folgt aus:

```
<head>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.7.1/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.7.1/dist/leaflet.js"></script>
</head>
```

# Leaflet
Um eine Karte auf unserer Webseite anzuzeigen brauchen wir zuerst einen HTML-Container der diese enthält. Dazu wird im ´<body>´ ein ´<div>´-Element hinzugefügt, das z.B. so aussehen könnte: `<div id="mapid"></div>`. Der Container soll später die Karte enthalten und kann jetzt über CSS und JS Code angepasst werden. Zum Beispiel können wir die Größe der Karte mit CSS über `#mapid { height: 500px; }` anpassen.

Um dem Container nun auch wirklich eine Karte zuzuweisen müssen wir diese Karte zuerst mit JS definieren. 

`var map = L.map('mapid').setView([51.90693, 8.37853], 14);`

Damit wird die Karte initialisiert (im Container mapid). ´.setView(center, zoom)´ setzt den Ausschnitt der Karte. In diesem Fall auf die Koordinaten `[51.90693, 8.37853]` (Gütersloh) und die Zoom-Stufe 14.

## Hintergrundkarte

Nun fehlt uns aber noch die eigentliche Karte die angezeigt wird. Diese kann beziehen wir von OpenStreetMap mit diesem Befehl:
```
    var osmlayer = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
        attribution: 'Map data: &copy; <a href="https://openstreetmap.org">OpenStreetMap</a> contributors',
        maxZoom: 18
    }).addTo(map);
```
In diesem Beispiel haben wir die maximale Zoom Stufe der Karte auf 18 gesetzt und den sogenannten tileLayer dann unserer Karte hinzugefügt (`.addTo(map)`).

## Marker

Damit hätten wir eine Webseite auf der eine interaktive Karte angezeigt wird. Jetzt soll diese aber noch mit Inhalten gefüllt werden. Ein Beispiel dafür wäre ein Marker. Die Dokumentation zu den möglichen Einstellungen eines Markers findet ihr [hier](https://leafletjs.com/reference-1.7.1.html#marker). Um einen Marker auf das Städtische Gymnasium Gütersloh zu setzen könnte der Code so aussehen:

`var sggt = L.marker([51.9094, 8.3785]).addTo(map)`

Die entsprechenden Koordinaten können unter anderem in Google Maps ganz einfach gefunden werden, indem man einen Rechtsklick auf den Ort macht, von dem man gerne die Koordinate wissen möchte.

Um das ganze etwas interaktiver zu gestalten kann der Marker auch noch um ein Popup erweitert werden. Dazu kann wird mit der Funktion `bindPopup(_content_)` dem Marker einfach der Inhalt zugewiesen, der beim Klicken auf den Marker erscheinen soll. Z.B.: `sggt.bindPopup("Städtisches Gymnasium Gütersloh<br>Mein erster Marker!")`

Der Code für eine Webseite mit einer OSM Karte und einem Marker auf der Schule könnte dann so aussehen:

```
<!DOCTYPE html>
<html>

<head>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.7.1/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.7.1/dist/leaflet.js"></script>

    <style>
        #mapid {
            height: 500px;
        }

    </style>

    <script>
        var sggt = L.marker([51.9094, 8.3785]).addTo(map)
    </script>

</head>

<body>

    <div id="mapid"></div>

</body>

<script>
    
    var map = L.map('mapid').setView([51.90693, 8.37853], 14);

    var osmlayer = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
        attribution: 'Map data: &copy; <a href="https://openstreetmap.org">OpenStreetMap</a> contributors',
        maxZoom: 18
    }).addTo(map);

    sggt.bindPopup("Städtisches Gymnasium Gütersloh<br>Mein erster Marker!")

</script>

</html>
```

### (OpenSenseMap) Daten hinzufügen