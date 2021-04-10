Mit dem **Transformator** und der **Spule** kann die Spannung von elektrischer Energie geändert werde.

> **INHALTSVERZEICHNIS**

> [Eigenschaften](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Transformator#eigenschaften)

> [Herstellung](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Transformator#herstellung)

> [Verwendung](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Transformator#verwendung)

> [Geschichte](https://github.com/M-Marvin/MCMOD-RedTec/wiki/Transformator#geschichte)

### Eigenschaften


**Blockeigenschaften**

* `input` mit den Werten `true` oder `false` für den Modus des Transformators (Eingang/Ausgang) (Nur bei Transformator)
* `voltage` mit den Werten `low`, `normal`, `high` oder `extreme` für die eingestellte Spannung (Nur bei Transformator)

**Datenwerte**

* `transformator_contact` für den Transformator
* `transformator_coil` für die Spule

### Gewinnung

WIP

### Verwendung
Verschiedene Maschinen benötigen verschiedene Spannungen, außerdem kann durch das Erhöhen der Spannung der Strom gesenkt und somit ein schwächeres Kabel zum Transport von elektrischer Energie genutzt werden.<br>

Um die Spannung zu ändern, werden zwei Transformatoren benötigt, einer als Eingang und einer als Ausgang. Die Transformatoren müssen sich berühren oder mit Spulen verbunden sein, um Energie zu transferieren.<br>

Der Eingang wird mit `Shift` + `RMB` mit der leeren Hand auf die gewünschte Eingangsspannung und mit `RMB` auf den Modus "Eingang" eingestellt. Den Modus (Eingang/Ausgang) erkennt man an den Pfeilen, die eingestellte Spannung, wenn man ihn mit F3 anschaut (WIP). Den zweiten Transformator stellt man auf die gewünschte Ausgangsspannung ein.

Wie viel Energie (in W) der Transformator bereit stellen kann ist von zwei Faktoren abhängig:
* Die maximal übertragbare Energie wird bestimmt durch die Größe des Transformators (Näheres siehe weiter unten).
* Der Transformator kann an den Ausgängen nur so viel Energie bereitstellen wie er bereit gestellt bekommt.<br>
Der Transformator nimmt immer so viel Strom auf wie auf der Ausgangsseite genutzt wird und gibt nie mehr ab als er maximal übertragen kann.

Die maximale Energie, die ein Transformator übertragen kann, ist begrenzt, kann aber durch Hinzufügen von weiteren Spulen oder Transformatoren um 1000 W pro Block erhöht werden.

Werden mehrere Ausgänge an den Transformator angebaut, teilt sich die maximale und eingehende Leistung auf die Ausgänge auf, dazu hier ein Beispiel:
* _Maximale Leistung von 3000 W (3 Blöcke), ein Eingang und zwei Ausgänge -> Maximal übertragbar sind 1500 W pro Ausgang._
* _Eingehende Energie von 500 W am Eingang -> 250W sind pro Ausgang nutzbar._

Werden mehrere Eingänge an den Transformator angebaut, Addiert sich deren eingehende Energie:
* _Maximale Leistung von 3000 W (3 Blöcke), zwei Eingänge und ein Ausgang -> Maximal übertragbar sind 3000W am Ausgang._<br>
* _Ein Eingang mit 500 W und ein Eingang mit 300 W -> Maximal 800 W sind am Ausgang übertragbar._<br>

### Geschichte
* **0.2-pre** - Transformator und Spule hinzugefügt.