

|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
  | Start | DATE | Datum und Zeit der Prozedur.
  | Stop | DATE | Enddatum und -zeit der Prozerur, falls zutreffend.
🗝️ | [Patient](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients') | STRING | Id des Patienten. Fremdschlüssel auf Tabelle 'patients', Spalte 'Id'
🗝️ | [Encounter](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'encounters') | STRING | Id des Ereignisses, anhand dessen die Prozedur durchgeführt wurde. Fremdschlüssel auf Tabelle 'enocunters', Spalte 'Id'
  | Code | STRING | Der Code der Prozedur lt. SNOMED-CT.
  | Description | STRING | Beschreibung der Prozedur.
  | Base_Cost | FLOAT | Die Basiskosten der Prozedur.
  | ReasonCode | STRING | Diagnose lt. SNOMED-CT als Grund für die Prozedur.
  | ReasonDescription | STRING | Beschreibung des. o.g. Codes.
  
  
### SQL Code
Die Tabelle wurde mittels SQL-Statement implementiert. Link zum Code zur Erstellung  der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=HPhmr_YSivRn&line=7&uniqifier=1)