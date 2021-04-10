Die **Thermalzentrifuge** kann Materialen, etwa Legierungen, in ihre Bestandteile zerlegen.

> **INHALTSVERZEICHNIS**

> [Eigenschaften](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Thermalzentrifuge#eigenschaften)

> [Herstellung](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Thermalzentrifuge#herstellung)

> [Verwendung](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Thermalzentrifuge#verwendung)

> [Geschichte](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Thermalzentrifuge#geschichte)

### Eigenschaften

Daten (Block)|Werte
-|-
Kreativmodus-Kategorie|Maschinen
Schwerkraft|Nein
Lichtlevel|0
Entflammbar|Nein
Verbrennt|Nein
Verschiebbar|Nein
Explosionswiderstand|2
Härte|2
Stromverbrauch|1,5 kW
Strahlung|Nein
benötigtes Werkzeug|WIP
Stapelbar|64
Drops|sich selbst

**Blockeigenschaften**

* `active` mit den Werten `true` oder `false` für den Aktivierungszustand der Thermalzentrifuge
* `facing` mit den Werten `north`, `south`, `east` oder `west` für die Richtung der Thermalzentrifuge

**Datenwerte**

* `thermal_zentrifuge` [sic!]

### Herstellung
[folgt]

### Verwendung
Die Thermalzentrifuge schaltet sich ein, wenn ein Item mit gültigem Rezept eingelegt wurde, und sie mit ausreichend Strom versorgt wird.
Sobald sie sich einschaltet, läuft der Prozess-Balken im GUI ab, ist er bei 100% angekommen, werden die Produkte ausgegeben und das Material verbraucht.
Bevor aber der nächste Durchlauf startet, muss erst der Temperaturbalken abkühlen, weshalb die Thermalzentrifuge eine der langsameren Maschinen ist.

### Geschichte
* **0.3-pre** - Thermalzentrifuge hinzugefügt, sie hat aber noch keine Vordertextur
* **0.4-pre** - Vorderseiten Textur hinzugefügt