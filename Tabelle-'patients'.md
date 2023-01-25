

|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
| *🔑 ⬋ | Id|VARCHAR| Patientenidentifikationsnummer|
|  | BIRTHDATE|DATE|Geburtsdatum |
|  | DEATHDATE|DATE|Todesdatum|
|  | SSN| VARCHAR|Social Security Number - Sozialversicherungsnummer|
|  | DRIVERS|VARCHAR|Führerscheinnummer|
|  | PASSPORT| VARCHAR| Reisepassnummer|
|  | PREFIX| VARCHAR| Prefix oder Titel, zB. Mr., Mrs., Dr. |
|  | FIRST| VARCHAR | Vorname|
|  | LAST| VARCHAR | Nachname|
|  | SUFFIX| VARCHAR | Name suffix, such as PhD, MD, JD, etc.| |
|  | MAIDEN| VARCHAR  | Mädchenname|
|  | MARITAL| VARCHAR  | Familienstand|
| 🔎 | RACE| VARCHAR  | Herkunft der Patienten im Bezug auf die Rasse|
| 🔎 | ETHNICITY| VARCHAR |Herkunft der Patienten im Bezug auf die Ethnie |
| 🔎 | GENDER| VARCHAR  | Geschlecht des Patienten|
|  | BIRTHPLACE| VARCHAR | Geburtsort des Patienten|
|  | ADDRESS| VARCHAR  | Addresse des Patienten |
|  | CITY| VARCHAR  | Die Stadt von der Patientenadresse|
|  | STATE| VARCHAR  | Der Staat von der Patientenadresse|
|  | COUNTY| VARCHAR  | Der Landkreis von der Patientenadresse|
|  | ZIP| VARCHAR  | Postleitzahl des Patienten|
|  | LAT| VARCHAR  | Der Breitengrad von der Patientenadresse|
|  | LON| VARCHAR  |Der Längengrad von der Patientenadresse |
|  | HEALTHCARE_EXPENSES| INTEGER  | Gesundheitsbezogene Ausgaben des Patienten innherhalb seines Lebens|
|  | HEALTHCARE_COVERAGE| INTEGER  | Gesundheitsbezogene Ausgaben des Patienten innherhalb seines Lebens, die durch eine Krankenkasse übenommen wurden|  

### Indexes
Zwecks Optimierung des SQL Suchalgorithmus wurde zu der Tabelle wurde zusätzlich ein Index auf Spalten RACE, ETHNICITY und GENDER erstellt. Das sind die Spalten, anhand deren im späteren Verlauf die Analyse durchgeführt wird.


### SQL Code
Die Tabelle und der Index wurde mittels SQL-Statement implementiert.
Link zum Code zur Erstellung der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=qKAQDyd22I2H&line=1&uniqifier=1). Der Index wurde mit [folgendem Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=4_E77BbE2Uiw&line=1&uniqifier=1) erstellt.
