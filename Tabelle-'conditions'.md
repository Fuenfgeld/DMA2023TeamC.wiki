
|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
  | START | DATE| Wann wurde die Diagnose gestellt|
  | STOP | DATE| Wann ist der Patient genesen|
🔎 🗝️| [PATIENT](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients')   | VARCHAR|Id des Patienten. Ist Fremdschlüssel auf die Spalte 'Id' in der Tabelle 'Patienten'|
 🗝️ | [ENCOUNTER](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'encounters')   | VARCHAR| Ereignis. Ist Fremdschlüssel auf die Spalte 'Id' in der Tabelle 'Encounters' |
 🔎 | CODE | VARCHAR| Der Code der Diagnose lt. SNOMED-CT|
   | DESCRIPTION | VARCHAR| Beschreibung der Diagnose|
Indexes |   |   |
🔎 | index_conditions |  |
Foreign Keys |   | Index auf Spalten: PATIENT, ENCOUNTER, CODE |


### Link zum Code zur Erstellung  der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=Ozadfi1MdEQP&line=9&uniqifier=1)
