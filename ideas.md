### Basic Colorset
https://www.materialpalette.com/blue-grey/grey

---

### Häuser
* verschiedene Hausgrößen
* bei Stadtgebieten enthalten Häuser bis zu 14 Bewohner die evakuiert werden müssen
* Türme die auf Häuser gebaut werden, töten die Einwohner
* Anzahl der Hausbewohner wird visuell durch Lichter im Haus angezeigt
* Anzahl der Hausbewohner wird bei Mouseover im Menü angezeigt
* Bevölkerung flieht vor dem Feind, d.h. Bewohner wechseln von einem Haus in das Nächste
* Bevölkerung flieht zu einer Evakuierungsstation, falls vorhanden
* Gebäude abriegelbar, d.h. kein Bewohner betritt das Gebäude
* Abgeriegelte Gebäude werden durch ein rotes Signal darüber visualisiert

---

### Evakuierung
* Evakuierungsstation als eigenes Gebäude
* Evakuierungsstation evakuieren einzelne Personen in einem bestimmten Umkreis
* Ist das Gebäude voll, wird eine Minirakete gestartet, die die Bevölkerung von der Karte weg bringt
* Evakuierung kann auch per Drohne erfolgen, jedoch werden die Leute von der Drohne einzeln hochgeholt und transportiert, was viel langsamer funktionieren muss als die Evakuierungsstation
* Evakuierungsstation hat einen kleinen "Flieger" der eine Person holt
* Upgrade der Station führt zu bis zu 5 Flieger mit bis zu 5 Personen
* je mehr Personen aufgenommen werden müssen, desto mehr Zeit wird in Anspruch genommen (1 sec. pro Person)

---

### Tileset
* Häuser
* Straße
* Büsche
* Bäume
* Wasser

---

### Drohne
* die Drohne bewegt sich frei über die gesamte Karte
* sie kann von Gegnern beschossen werden
* wird die Drohne zerstört, wird eine neue geschickt
* Dauer der neuen Drohne Default 1min
* Upgrades reduzieren die Respawn - Zeit

---

### Tageszeitenwechsel
* Schattenwurf am Tag
* Schatten liegen zwischen Gebäude und Underground
* Schatten entsprechen der Größe des Gebäudes
* geht die Sonne unter verschwinden die Schatten unter dem Gebäude
* Polyvector - Test mit Farbanpassung

---

### Game Objekts
* Enthalten eine eindeutige ID
* Enthalten ein oder mehrere zugeordnete Sprites
* Enthalten absolute X/Y Koordinate
* Enthalten interne Layer, über die Elemente verschoben/rotiert werden können
* Enthalten eigene Kollisionsabfrage/-rückmeldung
* Sind auf Polyvector - Basis aufgebaut
* Farbänderung der einzelnen Layer möglich

---

### Random Map Generator
* große Karten (1000x1000) mit zufällig platzierten Geländearten und Gebäuden --> Konzept

---

### Belichtung
* Lichtquellen erleuchten in einem bestimmten Radius die Gebäude
* Lichtwert manipulierbar über Polyvector Farbwert
* Drohne funktioniert ebenfalls als Lichtquelle