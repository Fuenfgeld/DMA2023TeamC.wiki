

|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
  | Date | DATE | Datum und Zeit der Anmerkung, Messung oder Beobachtung.
🗝️ | [Patient](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients') | STRING | Id des Patienten. Fremdschlüssel auf Tabelle 'patients', Spalte 'Id'
🗝️ | [Encounter](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'encounters') | STRING | Id des Ereignisses, anhand dessen Anmerkung bzw. die Beobachtung durchgeführt wurde. Fremdschlüssel auf Tabelle 'enocunters', Spalte 'Id'
  | Category | STRING | Kategorie der Anmerkung bzw. der Beobachtung.
  | Code | STRING | Der Code lt [LOINC](https://loinc.org)
  | Description | STRING | Beschreibung der Anmerkung, Messung oder Beobachtung.
  | Value | STRING | Der aufgenommene Wert.
  | Units | STRING | Die Einheiten des Wertes.
  | Type | STRING | Der Datentyp der Spalte 'Value'
  
  
### SQL Code
Die Tabelle wurde mittels SQL-Statement implementiert. Link zum Code zur Erstellung  der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=AQ9WSVgmgyQc&line=7&uniqifier=1)