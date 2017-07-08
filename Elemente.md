### Inhalt
 * Artikel
 * Infobox
 * Überschriften
 * Bilder
 * Archiv
 * Tabellen
 * Form
 * Bildergalerie
 * Horizontales Menü
 
 
## Artikel
Grün umrandete Box um Informationen hervorzuheben.

`.artikel` Hauptklasse  
`.artikel-schatten` Fügt Schatten hinzu  
`.artikel-titel` Titel für Artikel  
`.artikel-bild` Bild für Artikel  
(wird bei kleiner Bildschirmgröße nicht Angezeigt)

##### Beispiel
```
<div class="artikel artikel-schatten">
    <img class="artikel-bild" src="bild.png">
    <div class="artikel-titel">Artikel Titel</div>
    Inhalt
</div>
```

## Infobox
Box für Seitenleisten

`.infobox` Hauptklasse  
`.infobox-titel` Titel für Infobox  
(Alle Buchstaben werden automatisch groß geschrieben)  

##### Beispiel
```
<div class="infobox">
    <div class="infobox-titel">Impressum</div>
    Straße 123
</div>
```

## Überschriften
Überschriften 

`.titel` Hauptüberschrift für eine Seite  
`.subtitel` Klein Überschrift für Abschnitte 

##### Beispiel
```
<div class="titel">Dathe-Gymnasium</div>
<div class="subtitel">Aktuelles</div>
```

## Bilder
Größe und Position setzen

`.bild-s` Bild klein  
`.bild-m` Bild mittelgroß  
`.bild-l` Bild groß  
`.bild-xl` Bild extra-groß

`.bild-links` Bild links neben Text anordnen  
`.bild-rechts` Bild rechts neben Text anordnen

`.bild-mittig` Bild mittig anordnen

##### Beispiel
```
TODO
```

## Tabellen
Tabellen TODO: Responsive

`.table` Hauptklasse  
Kopfzeile wird grün gefärbt und doppelte Ränder zusammengefügt  
`.noborder` Keine Umrandung

##### Beispiel
```
<table class="table">
    <tr>
        <th>Name</th>
        <th>Alter</th>
    </tr>
    <tr>
        <td>Bob</td>
        <td>10</td>
    <tr>
</table>
```