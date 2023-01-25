
|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
  | Date | DATE | Das Datum der Durchführung der Immunisierung bzw. der Impfung.
🗝️ | [Patient](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients') | STRING | Id des Patienten. Fremdschlüssel auf Tabelle 'patients', Spalte 'Id'
🗝️ | [Encounter](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'encounters') | STRING | Id des Ereignisses, mit dem die Immunisierung verbunden ist. Fremdschlüssel auf Tabelle 'enocunters', Spalte 'Id'
  | Code | STRING | Der Code des Impfstoffes lt. [CVX](https://www2a.cdc.gov/vaccines/iis/iisstandards/vaccines.asp?rpt=cvx).
  | Description | STRING | Beschreibung des Impfstoffes bzw. der Immunisierung.
  | Cost | FLOAT | Die Kosten der Immunisierung bzw. des Impfstoffes.

 
 
### SQL Code
Die Tabelle wurde mittels SQL-Statement implementiert. Link zum Code zur Erstellung  der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=t6bKoTTo8v6j&line=10&uniqifier=1)
