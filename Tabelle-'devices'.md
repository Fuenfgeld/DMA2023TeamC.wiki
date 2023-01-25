

|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
  | Start | DATE | Datum und Zeit - seit wann hat der Patient das Gerät.
  | Stop | DATE | Datum und Zeit - seit wann hat der Patient das Gerät nicht mehr (falls zutreffend).
🗝️ | [Patient](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients') | STRING | Id des Patienten. Fremdschlüssel auf Tabelle 'patients', Spalte 'Id'
🗝️ | [Encounter](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'encounters')  | STRING | Id des Ereignisses, mit dem die Anwendung des Geräts verbunden ist. Fremdschlüssel auf Tabelle 'enocunters', Spalte 'Id'
  | Code | STRING | Typ des Geräts lt. SNOMED-CT
  | Description | STRING | Beschreibung des Geräts.
  | UDI | STRING | [Unique Device Identifier](https://www.fda.gov/medical-devices/unique-device-identification-system-udi-system/udi-basics) des Geräts. 
  

  
### SQL Code
Die Tabelle wurde mittels SQL-Statement implementiert. Link zum Code zur Erstellung  der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=nDMdREa-eU2_&line=3&uniqifier=1)