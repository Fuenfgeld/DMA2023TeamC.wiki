
|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
  | Date | DATE | Das Datum der Durchführung der Immunisierung bzw. der Impfung.
🗝️ | Patient | STRING | Id des Patienten. Fremdschlüssel auf Tabelle 'patients', Spalte 'Id'
🗝️ | Encounter | STRING | Id des Ereignisses, mit dem die Immunisierung verbunden ist. Fremdschlüssel auf Tabelle 'enocunters', Spalte 'Id'
  | Code | STRING | Der Code des Impfstoffes lt. [CVX](https://www2a.cdc.gov/vaccines/iis/iisstandards/vaccines.asp?rpt=cvx).
  | Description | STRING | Beschreibung des Impfstoffes bzw. der Immunisierung.
  | Cost | FLOAT | Die Kosten der Immunisierung bzw. des Impfstoffes.