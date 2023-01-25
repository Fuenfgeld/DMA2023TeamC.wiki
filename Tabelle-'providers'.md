
|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
🔑 | Id | STRING | Primärschlüssel, Id des Klinikers / der Klinikerin.
🗝️ | [Organization](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'organizations') | STRING | Unternehmen, in dem der Kliniker / die Klinikerin arbeitet.
| | Name | STRING | Vor- und Nachname.
| | Gender | STRING | Geschlecht.
| | Speciality | STRING | Fachgebiet des Klinikers / der Klinikerin.
| | Address | STRING | Wohnadresse des Klinikers / der Klinikerin.
| | City | STRING | Stadt von der o.g. Adresse.
| | State | STRING | Strasse von der o.g. Adresse.
| | Zip | STRING | Postleitzahl.
| | Lat| VARCHAR | Der Breitengrad von der o.g. Adresse.
| | Lon| VARCHAR |Der Längengrad von der o.g. Adresse.
| | Utilization | INTEGER | Die Anzahl der Ereignisse an denen der Kliniker / die Klinikerin teilgenommen hat.
  
  
### SQL Code
Die Tabelle wurde mittels SQL-Statement implementiert. Link zum Code zur Erstellung  der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=NOUkGeSrDiz8&line=12&uniqifier=1)