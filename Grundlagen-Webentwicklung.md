# [HTML](https://www.w3schools.com/html)
Eine Website kann in einer .html Datei gespeichert werden. Diese könnt ihr dann einfach auf eurem Rechner in einem Browser öffnen. Mit einem Texteditor oder fortgeschritteneren Tools lässt sich diese HTML Datei öffnen und verändern.

## Tags
Tags werden genutzt um den Code einer Website zu strukturieren. Meistens gibt es jeweils einen Start- und Endtag die ein Element umschließen. Die Grundstruktur einer Website besteht mindestens aus den Elementen `<html>`, `<head>` und `<body>`. Der Code sieht dann wie folgt aus:

```
<!DOCTYPE html>
<html>
<head>

<title>Titel der Webseite</title>

</head>
<body>

<h1>Überschrift</h1>
<p>Das ist ein Paragraph</p>

</body>
</html>
```

Diesen Code könntet ihr nun in einen Texteditor kopieren, als .html-Datei speichern und diese Datei dann im Browser öffnen. Schon habt ihr eure erste Webseite erstellt.

![First webpage](https://github.com/sggtgi/webdev/blob/main/images/first.PNG)


### `<body>`
Im `<body>` eurer Webseite könnt ihr die dargestellten Inhalte anpassen. Zum Beispiel können Paragraphen, Überschriften, Bilder oder Links hinzugefügt werden. Die Inhalte können dabei verschachtelt sein. Beispielsweise könnte Code der eine Überschrift, Text mit Link und ein Bild darstellt wie folgt aussehen:

```
<h2>Überschrift 2</h2>

<p>
Das hier ist ein Paragraph. Und ein Link zur Webseite <a href="https://www.w3schools.com/">W3Schools.com</a> auf der es gute Erklärungen und "Try it yourself" Elemente gibt.
</p>

<img src="image.jpg" width="500" height="333">

```

![webpage with image and link](https://github.com/sggtgi/webdev/blob/main/images/second.PNG)

Beachtet, dass in diesem Fall das Bild "image.jpg" an der selben Stelle wie eure .html-Datei gespeichert sein muss, um angezeigt werden zu können.
Weitere Elemente werden z.B. auf der Seite [W3Schools](https://www.w3schools.com/html) genauer und mit zahlreichen Beispielen erläutert.

### `<head>`

Im Head sind die Metadaten der Webseite gespeichert. Diese werden nicht im Browser angezeigt aber können zum Beispiel Suchmaschinen dabei helfen die Webseite besser zu kategorisieren. Außerdem können im head tags wie `<script>` und `<style>` angegeben werden, die dabei helfen die Webseite zu gestalten und interaktive Elemente hinzuzufügen. Diese werden im Folgenden genauer erläutert.

# [CSS](https://www.w3schools.com/css) 
CSS steht für Cascading Style Sheets und wird dafür genutzt das Layout einer Webseite zu formatieren. Es können unter anderem Farben, Schriftarten und die Position von Elementen angepasst werden.
Es gibt verschiedene Möglichkeiten den style von Elementen zu verändern:
* **Inline** - style Attribut innerhalb des HTML Elements 

`<h1 style="color:blue;">A Blue Heading</h1>`

* **Internal** - `<style>` im header
````
<head>
...
<style>
h1 {
  color: blue;
}
</style>
...
</head>
````
* **External** - externe .css-Datei die über einen <link> im `<head>` geladen wird
````
<head>
...
<link rel="stylesheet" href="style.css">
...
</head>
````
  * Der Code wird genau so wie zuvor strukturiert, jedoch in der Datei style.css gespeichert, die in diesem Beispiel an der selben Stelle wie die .html-Datei abgelegt ist.



# [JavaScript](https://www.w3schools.com/js)
Mit JavaScript können Webseiten dynamisch und interaktiv gestaltet werden. Es können zum Beispiel Buttons oder Formulare hinzugefügt oder Inhalte dynamisch geändert werden. Es gibt außerdem eine Vielzahl sogenannter JavaScript libraries, die diverse Funktionalitäten bereitstellen. 
### `<script>`

