Mit **Kabeln** kann elektrische Energie transportiert werden.

> **INHALTSVERZEICHNIS**

> [Eigenschaften](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Lampenpaneel#eigenschaften)

> [Herstellung](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Lampenpaneel#herstellung)

> [Verwendung](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Lampenpaneel#verwendung)

> [Geschichte](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Lampenpaneel#geschichte)

### Eigenschaften

Daten (Block)|Werte
-|-
Kreativmodus-Kategorie|Maschinen
Schwerkraft|Nein
Lichtlevel|0
Entflammbar|Nein
Verbrennt|Nein
Verschiebbar|Ja
Explosionswiderstand|0,2
Härte|0,2
Stromverbrauch|0 W
Strahlung|Nein
benötigtes Werkzeug|Zange
Stapelbar|64
Drops|sich selbst

**Blockeigenschaften**
* `north` mit den Werten `true` oder `false` für den Verbindungszustand nach Norden
* `south` mit den Werten `true` oder `false` für den Verbindungszustand nach Süden
* `east` mit den Werten `true` oder `false` für den Verbindungszustand nach Osten
* `west` mit den Werten `true` oder `false` für den Verbindungszustand nach Westen
* `up` mit den Werten `true` oder `false` für den Verbindungszustand nach oben
* `down` mit den Werten `true` oder `false` für den Verbindungszustand nach unten
* `middle` mit den Werten `none`, `open` oder `closed` für die Darstellung des Mittelpunktes
* `waterlogged` mit den Werten `true` oder `false` ob der Block mit Wasser gefüllt ist

**Datenwerte**
* `copper_cable` für das Kupferkabel
* `electrolyt_copper_cable` für das Elektrolytkupferkabel
* `aluminium_cable` für das Aluminiumkabel

### Herstellung
[folgt]

### Verwendung
Jedes Kabel hat eine eigene maximale Belastbarkeit, sie gibt an, wieviel Strom (in A) ein Kabel leiten kann. Bei jeder Maschine stehen die Werte in der Itembeschreibung.

Die maximale Belastbarkeit jeder Leitung steht ebenfalls in der Itembeschreibung.
**Kabel**|**Belastbarkeit**
-|-
Kupferkabel|8A
Elektrolytkupferkabel|16A
Aluminiumkabel|32A

Die generelle Formel für elektrische Energie lautet:
Leistung (in W) = Strom (in A) x Spannung (in V)

Das bedeutet, dass durch Erhöhen der Spannung der Strom gesenkt werden kann.
Will man 1000W mit 24V transportieren, braucht man eine Leitung, die (1000W / 24V =) 41.6A Leiten könnet, das Maximum liegt allerdings bei 32A.
Durch Erhöhen der Spannung mit einem Transformator auf beispielsweise 1000V wird der Strom aber auf (1000W / 1000V =) 1A reduziert, wodurch das einfachste Kabel mit maximal 8A genutzt werden kann.

Wird der maximale Strom einer Leitung überschritten, gibt es einen Knall und die Kabel verbrennen.
Das [verbrannte Kabel](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Verbranntes-Kabel) hat besondere Eigenschaften, wichtig ist, dass es noch begrenzt den Strom leitet, und es somit nicht zu einem sofortigen Stromausfall kommt. Es lässt jedoch benachbarte brennbare Blöcke Feuer fangen.

### Geschichte
* **0.1-pre** - Kabel hinzugefügt