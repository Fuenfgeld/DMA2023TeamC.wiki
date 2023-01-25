

|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
  | Start | DATE | Datum und Zeit der Prozedur.
  | Stop | DATE | Enddatum und -zeit der Prozerur, falls zutreffend.
🗝️ | Patient | STRING | Id des Patienten. Fremdschlüssel auf Tabelle 'patients', Spalte 'Id'
🗝️ | Encounter | STRING | Id des Ereignisses, anhand dessen die Prozedur durchgeführt wurde. Fremdschlüssel auf Tabelle 'enocunters', Spalte 'Id'
  | Code | STRING | Der Code der Prozedur lt. SNOMED-CT.
  | Description | STRING | Beschreibung der Prozedur.
  | Base_Cost | FLOAT | Die Basiskosten der Prozedur.
  | ReasonCode | STRING | Diagnose lt. SNOMED-CT als Grund für die Prozedur.
  | ReasonDescription | STRING | Beschreibung des. o.g. Codes.
