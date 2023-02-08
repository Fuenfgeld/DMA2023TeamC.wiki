
|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
  | START | DATE| Wann wurde die Diagnose gestellt|
  | STOP | DATE| Wann ist der Patient genesen|
🔎 🗝️| [PATIENT](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients')   | VARCHAR|Id des Patienten. Ist Fremdschlüssel auf die Spalte 'Id' in der Tabelle 'Patienten'|
 🗝️ | [ENCOUNTER](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'encounters')   | VARCHAR| Ereignis. Ist Fremdschlüssel auf die Spalte 'Id' in der Tabelle 'Encounters' |
 🔎 | CODE | VARCHAR| Der Code der Diagnose lt. [SNOMED-CT](https://www.snomed.org/snomed-ct/Use-SNOMED-CT)|
  | | DESCRIPTION | VARCHAR| Beschreibung der Diagnose|
  

### Indexes 
Zwecks Optimierung des SQL Suchalgorithmus wurde zu der Tabelle wurde zusätzlich ein Index auf Spalten PATIENT und CODE erstellt. Das sind die Spalten, anhand deren im späteren Verlauf die Analyse durchgeführt wird.


### SQL Code
Die Tabelle und der Index wurde mittels SQL-Statement implementiert. Link zum Code zur Erstellung  der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=Ozadfi1MdEQP&line=9&uniqifier=1). Der Index wurde mit [folgendem Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=4_E77BbE2Uiw&line=1&uniqifier=1) erstellt.
