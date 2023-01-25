
|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
🔑 | Id | STRING | Primärschlüssel, Id des Versorgungsplans
  | Start | DATE | Das Datum des Beginn des Plans
  | Stop | DATE | Das Datum des Endes des Plans, falls zutreffend.
🗝️ | [Patient](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients') | STRING | Id des Patienten. Fremdschlüssel auf Tabelle 'patients', Spalte 'Id'
🗝️ | [Encounter](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'encounters')   | STRING | Id des Ereignisses, mit dem der Beginn des Plans verbunden ist. Fremdschlüssel auf Tabelle 'enocunters', Spalte 'Id'
  | Code | STRING | Der Code des Plans lt. SNOMED-CT
  | Description | STRING | Beschreibung des Plans.
  | ReasonCode | STRING | Diagnose lt. SNOMED-CT, die der Plan angeht.
  | ReasonDescription | STRING | Beschreibung der o.g. Diagnose.



### SQL Code
Die Tabelle wurde mittels SQL-Statement implementiert.  
Link zum Code zur Erstellung der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=3KZ98Aqa8d3l&line=8&uniqifier=1)