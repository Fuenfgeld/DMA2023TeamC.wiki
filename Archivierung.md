# Teil des Datenlebenszyklus 
Wie bereits unter [Datenmanagement beschrieben](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenmanagement), die erhobenen Daten werden nicht gelöscht nach Beendigung des Projektes. Das Ziel ist, die Daten weiter verfügbar zu machen, um die weitere Forschung und Aufarbeitung der Daten zu ermöglichen.  
  
Im weit verbreiteten und anerkannten Datenmanagementkonzept nach Briney nach Analyse der Daten kommt deren Veröffentlichung und Aufbewahrung, dann die eventuelle Wiederverwendung. Das Ziel ist, die Daten so zu veröffentlichen, dass sie **Auffindbar** (**F**indable), **Zugänglich** (**A**ccessible), **Kompatibel** (**I**nteroperable) und **Nachnutzbar** (**R**eusable) sind. Das sind die [FAIR-Kriterien](https://force11.org/info/the-fair-data-principles/), also Grundsätze für nachhaltige, nachnutzbare Forschungsdaten.  
Die genauere Auflistung der FAIR-Prinzipien lautet ([Quelle: Force11 Community](https://force11.org/info/the-fair-data-principles/)):
  
## FAIR

FINDABLE (**Auffindbar**):  
* Nach Veröffentlichung der Ergebnisse wird unserer Studie ein eindeutiger DOI zugeschrieben, welcher auch in [Metadaten](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Metadata-file) des Projektes aufgelistet wird.
* Auch die Rohdaten werden mit Metadaten in unserem Wiki beschrieben, sowie das im [ETL Prozess](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/ETL--Prozesses) entstandene [Datawarehouse](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datawarehouse).
* Das Projekt, die Rohdaten und alle Metadaten sind im GitHub und, nach Veröffentlichung, auch bei Dryad auffindbar.
  
Accessible (**Zugänglich**):  
* Sowohl Rohdaten als auch Metadaten sind durch deren DOI verfügbar zum Herunterladen.
* Alle Daten und Dokumentation des Projektes sind frei zugänglich als [GitHub Repository](https://github.com/Fuenfgeld/DMA2023TeamC) und bei [Dryad](https://datadryad.org/stash).
* Die Metadaten der Studie werden für mindestens 10 Jahren aufbewahrt.
* Wiederbenutzung der Daten und der Projektdokumentation unterliegen einer [Creative Commons Lizenz 4.0](https://creativecommons.org/)
![image](https://user-images.githubusercontent.com/122311423/223393555-ebcd489e-ca28-4222-bbac-fa6629f015e3.png)
bzgl des Codes greift die [MIT Lizenz](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/LICENSE).

INTEROPERABLE (**Kompatibel**):  
* Das Projekt wird in deutscher Sprache geführt und dokumentiert. Die Metadaten sind auf Englisch, die übliche lingua franca der Wissenschaft, dokumentiert.
* Die Dateien werden als `.csv`, `.db` und `.ipynb` Dateien gespeichert, die weltweit universell kompatible Formate sind.
* Die benötigten Libraries und Programmiersprache sind auf der [Wiki Seite der Systemumgebung](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Systemumgebung) dokumentiert.

RE-USABLE (**Nachnutzbar**):  
* Wiederbenutzung der Daten und der Projektdokumentation unterliegen einer [Creative Commons Lizenz 4.0](https://creativecommons.org/)
![image](https://user-images.githubusercontent.com/122311423/223393555-ebcd489e-ca28-4222-bbac-fa6629f015e3.png)
bzgl des Codes greift die [MIT Lizenz](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/LICENSE).
* Die Daten und Metadaten sind genau beschrieben.

  
Um dies zu erzielen, werden in unserem Projekt 2 Web-Services in Anspruch genommen.  

Zum ersten ist es offensichtlich **GitHub**, wo unsere Daten, Dokumentation, Code und Datenmanagementbeschreibung alle gespeichert sind. Zum zweiten werden unsere Daten bei **Dryad** veröffentlicht.

## Dryad
Um den FAIR Kriterien nachzugehen und unser Projekt möglichst verfügbar, einfach auffindbar und nachnutzbar zu machen, wird es auf der frei zugänglicher Plattform Dryad veröffentlicht.
  
"Dryad ist eine Open-Data-Publishing-Plattform und eine Community, die sich der offenen Verfügbarkeit und routinemäßigen Wiederverwendung aller Forschungsdaten verschrieben hat". (Aus der [Dryad Website](https://datadryad.org/stash/about)).
  
Dryad bietet Langzeitarchivierung, ist frei zugänglich und jeder Kontoinhaber darf seine Daten auf der Plattform veröffentlichen und entsprechend beschreiben. Vor allem die Metadaten und Beschreibung des Projektes werden auf Vollständigkeit geprüft. Hiernach werden die Daten der entsprechenden Region, dem Thema usw. zugeschrieben und somit einfach auffindbar gemacht.

# Dateiformate und Lokalisation
## Rohdaten
Die Rohdaten sind als `.csv` Files verfügbar und im GitHub Repository im Ordner [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamC/tree/main/Quelldaten) gespeichert. Die Informationen zu den Quelldaten mit Beschreibung von jedem `.csv`-File sowie jeder Spalte jeder Tabelle sind auf den entsprechenden [Wiki Seiten](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Quelldatendokumentation) verfügbar.  

## Datenbank und Datawarehouse  
Die aus den Rohdaten entstandene Datenbank ist eine relationale SQLite3 Datenbank und ist als ein .db File in dem Repository verfügbar. Die Datei [teamc_db.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_db.db) befindet sich im Ordner [Datenbank](https://github.com/Fuenfgeld/DMA2023TeamC/tree/main/Datenbank).  
  
Das im Verlauf der Verarbeitung der Daten entstandene Datawarehouse ist ebenso als `.db` File vorhanden. Die Datei [teamc_dwh.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_dwh.db) ist im Ordner [Datenbank](https://github.com/Fuenfgeld/DMA2023TeamC/tree/main/Datenbank) verfügbar.
  
## Code
Der Code wurde als Jupyter Notebook als `.ipynb` File gespeichert. Es gibt somit 3 `.ipynb` Files:
* [creating_db.ipynb](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb) im Ordner [Datenbank](https://github.com/Fuenfgeld/DMA2023TeamC/tree/main/Datenbank), hier ist der Code zu finden, der zur Erstellung der initialen Datenbank benutzt wird.
* [ETL.ipynb](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/ETL.ipynb) im Ordner [Datenbank](https://github.com/Fuenfgeld/DMA2023TeamC/tree/main/Datenbank), hier ist der Code zu finden, der zur Erstellung des Datawarehouse benutzt wird.
* [EDA.ipynb](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Ergebnisse/EDA.ipynb) im Ordner [Ergebnisse](https://github.com/Fuenfgeld/DMA2023TeamC/tree/main/Ergebnisse), hier ist der Code zu finden, der zur Analyse unserer Daten benutzt wird.

# Disclaimer
Da das Projekt auf künstlichen Daten basiert und zu Lernzwecken durchgeführt worden ist, erfolgt real keine Veröffentlichung der Studie auf Dryad. Die Daten werden in diesem GitHub Repository gespeichert und sind frei zugänglich.