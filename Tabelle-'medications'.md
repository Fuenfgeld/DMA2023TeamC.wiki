

|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
  | Start | DATE | Datum und Zeit der Verordnung der Medikation.
  | Stop | DATE | Datum und Zeit der Absetzung der Medikation, falls zutreffend.
🗝️ | [Patient](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients') | STRING | Id des Patienten. Fremdschlüssel auf Tabelle 'patients', Spalte 'Id'
🗝️ | [Payer](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=wOC7H0NSBImi&line=8&uniqifier=1) | STRING | Id der Kankenkasse. Fremdschlüssel auf Tabelle 'payer', Spalte 'Id'
🗝️ | [Encounter](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'encounters') | STRING | Id des Ereignisses, anhand dessen die Medikation verordnet wurde. Fremdschlüssel auf Tabelle 'enocunters', Spalte 'Id'
  | Code | STRING | Der Code der Medikation lt. [RxNorm](https://www.nlm.nih.gov/research/umls/rxnorm/index.html).
  | Description | STRING | Beschreibung der Medikation.
  | Base_Cost | FLOAT | Die Kosten der Medikation.
  | Payer_Coverage | FLOAT | Die Summe bezahlt durch die Krankenkasse.
  | Dispenses | INTEGER | Wie viel Mal die Medikation verschrieben wurde.
  | TotalCost | FLOAT | Die Gesamtkosten der Verordnung.
  | ReasonCode | STRING | Diagnose lt. SNOMED-CT als Grund für die Medikation.
  | ReasonDescription | STRING | Beschreibung der o.g. Diagnose.  

  

### SQL Code
Die Tabelle wurde mittels SQL-Statement implementiert. Link zum Code zur Erstellung  der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=dLiuylnnfyjX&line=3&uniqifier=1)