Das **Verbranntes Kabel** entsteht wenn ein normales Kabel überlastet wird.

> **INHALTSVERZEICHNIS**

> [Eigenschaften](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Verbranntes-Kabel#eigenschaften)

> [Herstellung](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Verbranntes-Kabel#herstellung)

> [Verwendung](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Verbranntes-Kabel#verwendung)

> [Geschichte](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Verbranntes-Kabel#geschichte)

### Eigenschaften

Daten (Block)|Werte
-|-
Kreativmodus-Kategorie|Maschinen
Schwerkraft|Nein
Lichtlevel|0
Entflammbar|Nein
Verbrennt|Nein
Verschiebbar|Nein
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
* `burned_cable`

### Gewinnung
Das verbrannte Kabel kann nur durch das überlasten von normalen Kabeln verwendet werden.

Das verbrannte Kabel hat eine maximale Strombelastbarkeit von 10A.
Wird diese überschritten soprüht es funken und setzt benachbarte Blöcke in brannt.
Außerdem hat es eine gewisse Chance, bei Überlastung zerstört zu werden.

Das Verbrannt Kabel speichert welches Kabel es vorher war, in einer TileEntity und wenn das
Kabel gedroppt wird, in dem Item.

Zur Zeit hat das verbrannte Kabel noch keinen weiteren nutzen.

### Geschichte
* **0.5-pre** - Verbranntes Kabel hinzugefügt