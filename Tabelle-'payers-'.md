
|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
🔑 | Id | STRING | Primärschlüssel, Id der Krankenkasse.
  | Name | STRING | Name der Krankenkasse.
  | Address | STRING | Adresse der Krankenkasse.  
  || City | STRING | Die Stadt von der Adresse der Krankenkasse.
  | State_Headquartered | STRING | Der Staat von der Adresse der Krankenkasse.
  | Zip | STRING | Postleitzahl der Krankenhasse.
  | Phone | STRING | Telefonnummer der Krankenkasse.
  | Amount_Covered | FLOAT | Summe der bezahlten Leistungen.
  | Amount_Uncovered | FLOAT | Summe der nicht bezahlten Leistungen.
  | Revenue | FLOAT | Einkommen der Krankenkasse.
  | Covered_Encounters | INTEGER | Anzahl der Ereignisse bezahlt durch die Krankenkasse.
  | Uncovered_Encounters | INTEGER | Anzahl der Ereignisse nicht bezahlt durch die Krankenkasse.
  | Covered_Medications | INTEGER | Anzahl der Medikamente bezahlt durch die Krankenkasse
  | Uncovered_Medications | INTEGER | Anzahl der Medikamente nicht bezahlt durch die Krankenkasse.
  | Covered_Procedures | INTEGER | Anzahl der Prozeduren bezahlt durch die Krankenkasse.
  | Uncovered_Procedures | INTEGER | Anzahl der Prozeduren nicht bezahlt durch die Krankenkasse.
  | Covered_Immunizations | INTEGER | Anzahl der Impfungen bezahlt durch die Krankenkasse.
  | Uncovered_Immunizations | INTEGER | Anzahl der Impfungen nicht bezahlt durch die Krankenkasse.
  | Unique_Customers | INTEGER | Anzahl der spezifischen Patienten der Krankenkasse.
  | QOLS_Avg | INTEGER | Durchschnittliches Ergebnis der QOL Skala.
  | Member_Months | INTEGER | Gesamte Anzahl der Monate, die die Patienten mit der Krankenkasse verbunden waren

### SQL Code
Die Tabelle wurde mittels SQL-Statement implementiert. Link zum Code zur Erstellung  der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=wOC7H0NSBImi&line=26&uniqifier=1)
  