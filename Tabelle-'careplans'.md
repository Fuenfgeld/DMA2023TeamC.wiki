
|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
🔑 | Id | STRING | Primärschlüssel, Id des Versorgungsplans
  | Start | DATE | Das Datum des Beginn des Plans
  | Stop | DATE | Das Datum des Endes des Plans, falls zutreffend.
🗝️ | Patient | STRING | Id des Patienten. Fremdschlüssel auf Tabelle 'patients', Spalte 'Id'
🗝️ | Encounter | STRING | Id des Ereignisses, mit dem der Beginn des Plans verbunden ist. Fremdschlüssel auf Tabelle 'enocunters', Spalte 'Id'
  | Code | STRING | Der Code des Plans lt. SNOMED-CT
  | Description | STRING | Beschreibung des Plans.
  | ReasonCode | STRING | Diagnose lt. SNOMED-CT, die der Plan angeht.
  | ReasonDescription | STRING | Beschreibung der o.g. Diagnose.
