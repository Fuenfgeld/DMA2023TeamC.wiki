## Die Analyse

Die Daten wurden mithilfe des folgenden Google Colab Notebook ausgewertet und die Ergebnisse graphisch dargestellt.

Der Code für die Auswertung ist _[hier](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Ergebnisse/EDA.ipynb)_ einsehbar und kann reproduziert, weitergenutzt und modifiziert werden.

## Die Ergebnisse

In einem ersten Schritt der Analyse haben wir uns angeschaut, wie die Verteilung der unterschiedlichen Ethnien ("ethnicity") und Rassen ("race") unserer Patienten ist.

![](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Ergebnisse/ethnicity.png)

Hierbei stellte sich heraus, dass der größte Anteil (< 1.400) der Patienten seinen ethnischen Hintergrund mit "non-hispanic" (kaukasisch) angegeben hat. Dahingegen haben < 200 Patienten einen "hispanic" Hintergrund.

![](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Ergebnisse/race.png)

Außerdem liegen uns Angaben zur Rasse der Patienten vor. Während diese Einteilung des genetischen Hintergrunds im deutschen Sprachraum eher unüblich ist, ist es im amerikanischen Raum durchaus verbreitet. In unserem Datensatz befanden sich damit vor allem Patienten, die sich selbst als "white" beschreiben. Außerdem deutlich weniger "black" und "asian" und nahezu keine "natives" oder andere. Somit ist der Querschnitt durch verschiedene ethnische Hintergründe nicht repräsentativ wenn an der Verteilung der Ethnien im Ursprungsland der Daten, den USA gemessen. Lediglich die gerigne Abundanz der gemischten Ethnien stimmt mit den Werten in der Bevölkerungsstatistik überein.

Im Folgenden sind die Repräsentationen von "ethnicity" und "race" in unserem Datensatz zusammen in einem Diagramm dargestellt.
![](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Ergebnisse/ethnic%20representation.png)

Als nächstes haben wir uns angeschaut, wie viele Folgeerkrankungen pro Patient dokumentiert werden konnten. Dabei stellte sich heraus, dass die meisten Patienten _keine_ Sekundärerkrankung haben.

![](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Ergebnisse/how%20many%20other%20conditions.png)

Entnimmt man diese Patienten dem Datensatz, erkennt man deutlicher, dass die meisten von Sekundärerkrankungen betroffenen Patienten (< 50) an 1 weiteren Erkrankung leiden, und weniger an 2 (ca. 35) oder 3 (> 20). Nur sehr wenige (< 5) Patienten leiden an 4 oder mehr Folgeerkrankungen.

![](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Ergebnisse/how%20many%20cond%20wo%20zeros.png)

Nach Ethnien unterteilt, bildete sich folgendes ab:

![](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Ergebnisse/additional%20conditions%20per%20ethnic.png)


Ein ähnliches Bild ergab sich bei der näheren Betrachtung der verabreichten Medikamente. Die meisten Patienten haben kein einziges Medikament bekommen.

![](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Ergebnisse/how%20many%20medications.png)

Entnimmt man diese dem Diagramm, erkennt man deutlicher, dass die meisten Patienten die medikamentös behandelt wurden, 3 Medikamente bekamen (25). 14 Patienten haben 2 oder 4 Medikamente eingenommen. Nur 2 Patienten haben 9 oder 10 Präparate bekommen.

![](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Ergebnisse/how%20many%20med%20wo%20zeros.png)

Unterteilt nach Ethnien ergab sich folgendes Bild:

![](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Ergebnisse/medic%20per%20ethnic.png)

