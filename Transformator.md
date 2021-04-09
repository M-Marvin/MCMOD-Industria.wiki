Mit dem **Transformator** und der **Spule** kann die Spannung von elektrischer Energie geändert werde.

> **INHALTSVERZEICHNIS**

> [Eigenschaften](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Gemahlene-Erze#eigenschaften)

> [Gewinnung](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Gemahlene-Erze#gewinnung)

> [Verwendung](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Gemahlene-Erze#verwendung)

> [Geschichte](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Gemahlene-Erze#geschichte)

### Eigenschaften

Daten (Item)|Werte
-|-
**Transformator**|
Kreativmodus-Kategorie|Maschinen
Strahlung|Nein
Haltbarkeit|Nein
Stapelbar|64
**Spule**|
Kreativmodus-Kategorie|Maschinen
Strahlung|Nein
Haltbarkeit|Nein
Stapelbar|64

**Blockeigenschaften**

* `input` mit den Werten `true` oder `false` für den Modus des Transformators (Eingang/Ausgang) (Nur bei Transformator)
* `voltage` mit den Werten `low`, `normal`, `high` oder `extrem` für die eingestellte Spannung (Nur bei Transformator)

**Datenwerte**

* `transformator_contact` für den Transformator
* `transformator_coil` für die Spule

### Gewinnung
---

### Verwendung
Mit dem **Transformator** und der **Spule** kann die Spannung von Elektrischer Energie geändert werde.

Verschiedene Maschinen brauchen verschiedene Spannungen, außerdem kann durch das erhöhen der Spannung der
Strom gesenkt und somit eine kleinere Leitung zum transport von elektrischer Energie genutzt werden.

Um die Spannung zu ändern, werden 2 Transformatoren benötigt, einer als Eingang und einer als Ausgang.
Die Transformatoren müssen sich berühren oder mit Spulen verbunden sein, um Energie zu transferieren.

Der Eingang wird auf die gewünschte Eingangsspannung (Shift + Rechtsklick mit leerer Hand) und den Modus "Eingang" (Rechtsklick) eingestellt.
Den Modus (Eingang/Ausgang) erkennt man an den Pfeilen, die eingestellte Spannung wenn man ihn mit F3 anschaut (WIP).
Den zweiten Transformator stellt man auf die gewünschte Ausgangsspannung ein.

Wieviel Energie (in W) der Transformator bereit stellen kann ist von 2 Dingen abhängig:
Die maximale übertragbare Energie: Wird bestimmt durch die Größe des Transformators (näheres weiter unten).
Die eingehen Energie: Der Transformator kann an den Ausgängen nur so viel Energie bereitstellen wie er bereit gestellt bekommt.
Der Transformator nimmt immer so viel Strom auf, wie auf der Ausgangsseite genutzt wird und gibt nie mehr ab als er maximal übertragen kann.

Die maximale Energie die ein Transformator übertragen kann ist begrenzt, kann aber durch hinzufügen von 
weiteren Blöcken (Spulen oder Transformatoren) erhöht werden (1000 W pro Block).

Werden mehrere Ausgänge an den Transformator angebaut, 
Teilt sich die maximale und eingehende Leistung auf die Ausgänge auf
_Maximale Leistung 3000W (3 Blöcke) 1 Eingang 2 Ausgänge -> max übertragbar 1500 W pro Ausgang_<br>
_Eingehende Energie an Eingang 500W -> 250W pro Ausgang nutzbar_<br>
Werden mehrere Eingänge an den Transformator angebaut, Addiert sich deren Eingehende Energie.
_Maximale Leistung 3000W (3 Blöcke) 2 Eingänge 1 Ausgang -> max übertragbar 3000W an Ausgang_<br>
_1 Eingang 500 W + 1 Eingang 300 W -> maximal 800 W am Ausgang_<br>

### Geschichte
* **0.1-pre** - Transforamtor hinzugefügt.