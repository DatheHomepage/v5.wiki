### Inhalt
 * Text
 * Maus
 * Ränder
 
 
## Text
Positionierung für Textelemente

`.text-links` Text links ausrichten  
`.text-rechts` Text rechts ausrichten  
`.text-mittig` Text mittig ausrichten  
`.text-einzug` Einzug links einfügen (1em) 

##### Beispiel
```
<div class="text-links">Text</div>
<div class="text-rechts">Text</div>
<div class="text-mittig">Text</div>
<div class="text-einzug">Text</div>
```

## Maus
Ändert das Icon des Cursors

`.maus-zeiger` Zeiger (Standard)  
`.maus-hand` Hand

##### Beispiel
```
<div class="maus-zeiger">Text mit normalen Cursor</div>  
<div class="maus-hand">Text mit Hand aus Cursor</div>
```

## Ränder
Gibt einem Element ein Rand
Für Farben siehe [hier](https://github.com/DatheHomepage/v5/wiki/Farben).

`.rand-primär` Rand für primäre Elemente  
`.rand-sekundär` Rand für sekundäre Elemente  
`.rand-dick` Macht Rand dicker, muss einer der obigen Klassen haben

##### Beispiel
```
<div class="rand-primär">Element mit primärem Rand</div>
<div class="rand-sekundär">Element mit sekundären Rand</div>
<div class="rand-sekundär rand-dick">Element mit dickem sekundären Rand</div>
```