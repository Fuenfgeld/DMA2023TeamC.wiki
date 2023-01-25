
|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
🗝️ | Patient | STRING |  Id des Patienten. Fremdschlüssel auf Tabelle 'patients', Spalte 'Id'
  | Member ID | STRING | Mitglied-ID für die Versicherung.
  | Start_Year | DATE | Beginnjahr der Versicherung.
  | End_Year | DATE | Endjahr der Versicherung.
🗝️ | Payer | STRING | Id der Kankenkasse. Fremdschlüssel auf Tabelle 'payer', Spalte 'Id'
🗝️ | Secondary Payer | STRING | Vorherige Krankenkasse. Id der Kankenkasse. Fremdschlüssel auf Tabelle 'payer', Spalte 'Id'
  | Ownership | STRING | Inhaber der Versicherung. Werte: Guardian, Self, Spouse.
  | Owner Name | STRING | Der Name des Versicherunginhabers.
  
  
### Link zum Code zur Erstellung  der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=_7o93TAAhsd2&line=6&uniqifier=1)