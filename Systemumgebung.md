# (Quell-)Datenverwaltung

Unsere Quelldaten sind in ihrer ursprünglichen Form als `.csv`-Files öffentlich zugänglich [hier](https://github.com/Fuenfgeld/DMA2023TeamC/tree/main/Quelldaten) im Git Repository hinterlegt. Diese können heruntergeladen werden um sie in einem Google Colaboratory zu speichern.

# Entwicklungsumgebung

Alle Skripte dieses Projektes wurden mit der Programmiersprache [Python](https://www.python.org) in [Google Colaboratory](https://colab.research.google.com) erstellt und als Google Colab Notebooks (`.ipynb`) gespeichert. Die Nutzung von Google Colaboratory ist nach Anmeldung im Google Account kostenlos und frei nutzbar. Die Daten können dabei im Google Drive gespeichert werden.  
Somit gibt es **keine Hardwarevoraussetzungen**, denn alle Operationen werden Cloud-basiert auf der Google Plattform durchgeführt.
  
## Google Colab Version
Google Colabs aktuellste Veröffentlichung bei Entwicklung des Projektes war [2023/2/3](https://colab.research.google.com/notebooks/relnotes.ipynb#scrollTo=BuV3igVbf8-a)

## Python version
Die Version des Python Interpreters, der im Projekt benutzt wird ist 3.8.10.

# Python Packages
In unserem Projekt werden die unten genannt Packages in Anspruch genommen. Daneben sind auch deren Versionen aufgelistet, die in unserem Projekt benutzt wurden, aufgeteilt nach Skript.

## Datenbank Skript ([creating_db.ipynb](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb))

|Package|Version|
|---|---|
|csv| 1.0 |
|sqlite3| 3.31.1 |
|pandas| 1.3.5 |

## ETL Skript ([ETL.ipynb](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/ETL.ipynb))

|Package|Version|
|---|---|
|sqlite3| 3.31.1 |
|csv| 1.0 |

Im Skript werden auch `string` und `random` Libraries importiert. Diese Packages sind ein Bestandteil der Standardbibliothek von Python und haben somit keine eigene Version.

## Analyse Skript ([EDA.ipynb](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Ergebnisse/EDA.ipynb))

|Package|Version|
|---|---|
|pandas| 1.3.5 |
|sqlite3| 3.31.1 |
|seaborn| 0.11.2 |
|matplotlib| 3.3.2 |
|numpy| 1.21.6 |
|pandas_profiling| 1.4.1 |
  
  
# Aktuelle Versionen
In jedem Skript wird eine Zelle mit Code angelegt, die die aktuellen Versionen der o.g. Libraries zeigt. Das sind: [Datenbank](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=BkpNL2xVXNHX&line=2&uniqifier=1), [ETL](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/ETL.ipynb#scrollTo=6-qBknfqzWBS&line=3&uniqifier=1), [Analyse](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Ergebnisse/EDA.ipynb#scrollTo=Qcruwh_O9oFm&line=5&uniqifier=1)