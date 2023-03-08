Das [Datawarehouse](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datawarehouse) haben wir als Grundlage unserer Datenanalyse genutzt.

Hierfür wurden zunächst verschiedene Libraries in das Google Colab Notebook, was unseren [Code](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Ergebnisse/EDA.ipynb) enthält, importiert:
* `pandas`
* `sqlite3`
* `seaborn`
* `matplotlib`
* `numpy`

Die entsprechenden Versionen findet ihr _[hier](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Systemumgebung)_. 

## Aufräumen des Datensatzes

Das sogenannte "cleaning" des Datensatzes beinhaltet normalerweise allen voran das Entfernen von Dopplungen ("Duplicated rows") und leeren Werten ("Missing values"). Bei guter Datenqualität ist das Erste nicht vorgekommen. Letzteres haben wir auf unsere Daten nicht angewendet, wie im [Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Ergebnisse/EDA.ipynb#scrollTo=fS7vS7udggra) erklärt.

## Verteilung der Patientengruppen

Der erste Schritt unserer Analyse beinhaltete eine Untersuchung, wie die ethnischen Gruppen in unserer Patientenkohorte verteilt sind. Hierbei haben wir uns `ethnicity` und `race` erst getrennt angeschaut und dann noch mal zusammen in einem Diagramm abgebildet. Die Diagramme sind unter [Ergebnisse](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenpräsentation-und--speicherung) zu finden.

Außerdem haben wir eine Übersicht erstellt, wieviele Medikamente jeder Patient verschrieben bekommen hat.

## Häufung von Sekundärerkrankungen oder Medikationen in den Patientengruppen

Um unsere eigentliche [Fragestellung](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Projektbeschreibung#fragestellung) zu beantworten, ob sich das Auftreten von Sekundärerkrankungen oder die Anzahl an verabreichten Medikamenten zwischen den ethnischen Gruppen unterscheidet, haben wir uns schlussendlich die Erkrankungen (`meancond`) bzw. die Medikationen (`meanmed`) pro ethnische Gruppe abgebildet.

:recycle: Zusätzlich sind `checksum`-Funktionen im Code verankert, die ihr nutzen könnt, um zu prüfen, ob der Code auch bei euch funktioniert.

