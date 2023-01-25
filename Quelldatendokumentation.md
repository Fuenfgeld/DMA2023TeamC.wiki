## Einleitung
Das METAHEART Project basiert auf den synthetischen Daten generiert durch [Synth TM synthetic patient generator](https://github.com/synthetichealth/synthea). Es werden künstliche, aber realistische Daten von Patienten und deren Krankengeschichte generiert in Form von .csv Dateien. Für die Zwecke des Projektes werden diese Daten als reale Daten behandelt.

## Datenerhebung / Datenquelle
Retrospektive Daten, ggf welche KH usw.

## Umfang der Daten
Die folgenden Dateien sind verfügbar, hier mit kurzer Beschreibung bzgl. des Inhaltes. Alle sind in Form von .csv Dateien.

|Datei|Inhalt|
|---|---|
|[patients.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/patients.csv)|Patientenbezogene demografische Daten|
|[organizations.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/organizations.csv)|Unternehmen, auch Krankenhäuser|
|[payers.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/payers.csv)|Krankenkassendaten|
|[providers.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/providers.csv)|KlinikerInnenk, die die Patienten behandeln|
|[encounters.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/encounters.csv)|Patientenbezogene Ereignisse|
|[conditions.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/conditions.csv)|Diagnosen bzw. Krankheiten|
|[devices.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/devices.csv)|Patientenbezogene permanente bzw. semipermanente medizinische Geräte|
|[careplans.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/careplans.csv)|Patientenbehandlungpläne|
|[immunizations.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/immunizations.csv)|Immunisierung-, bzw. Impfdaten der Patienten|
|[medications.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/medications.csv)|Medikamente der Patienten|
|[observations.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/observations.csv)|Klinische Befunde, Beobachtungen|
|[payer_transitions.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/payer_transitions.csv)|Krankenkassenwechel|
|[procedures.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/procedures.csv)|Medizinische Prozeduren, Operationen|


## Datenbankerstellung
Von den oben genannten Dateien wird eine relationale Datenbank erstellt.
Der vollständige Code ist als Google Colab Notebook [hier](https://github.com/Fuenfgeld/DMA2023TeamC/blob/5834191e76c498bee871512fdabe519cbe3a2d79/creating_db.ipynb) verfügbar.

## Einzelne Tabellen
In folgenden Kapiteln werden die von den o.g. Dateien erstellte Tabellen besprochen. Anschließend wird ein grafisches Datenbankschema erstellt zur Übersicht der Daten, die für die Forschungsfrage des Projektes wesentlich sind. 

# Todo: Links erstellen

Tabelle patients  
Tabelle organizations  
Tabelle payers  
Tabelle providers  
Tabelle encounters  
Tabelle conditions  
Tabelle devices  
Tabelle careplans  
Tabelle immunizations  
Tabelle medications  
Tabelle observations  
Tabelle payer_transitions  
Tabelle procedures  



# Tabelle patients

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
| Indexes | |
| 🔑 | pk&#95;patients || ON Id| |
| 🔎  | index&#95;patients || ON RACE&#44; ETHNICITY&#44; GENDER| |

### Link zum Code zur Erstellung  der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/creating_db.ipynb#scrollTo=qKAQDyd22I2H&line=1&uniqifier=1)

# Table conditions

|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
  | START | DATE| Wann wurde die Diagnose gestellt|
  | STOP | DATE| Wann ist der Patient genesen|
🔎 🗝️⬈ | PATIENT | VARCHAR|Id des Patienten. Ist Fremdschlüssel auf die Spalte 'Id' in der Tabelle 'Patienten'|
 🗝️ | ENCOUNTER | VARCHAR| Ereignis. Ist Fremdschlüssel auf die Spalte 'Id' in der Tabelle 'Encounters' |
  | CODE | VARCHAR| Der Code der Diagnose lt. SNOMED-CT|
🔎 | DESCRIPTION | VARCHAR| Beschreibung der Diagnose|
Indexes |   |   |
🔎 | index_conditions |  |
Foreign Keys |   |  |
🗝️ | fk_conditions | ( PATIENT ) ref patients (Id)|

### Link zum Code zur Erstellung  der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/creating_db.ipynb#scrollTo=Ozadfi1MdEQP&line=2&uniqifier=1)




# Tabelle organizations  


|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
🔑 | Id | STRING | Primärschlüssel des Unternehmens.
| | Name | VARCHAR | Name des Unternehmens.
| | Address | VARCHAR | Unternehmens Adresse.
| | City | VARCHAR | Die Stadt von der Adresse des Unternehmens.
| | State | VARCHAR | Der Staat von der Adresse des Unternehmens.
| | Zip | VARCHAR | Die Postleitzahl des Unternehmens.
| | Lat| VARCHAR | Der Breitengrad von der Unternehmensadresse.
| | Lon| VARCHAR |Der Längengrad von der Unternehmenadresse .
| | Phone | VARCHAR | Telefonnnummer des Unternehmens.
| | Revenue | FLOAT| Das Einkommen des Unternehmens.
| | Utilization | INTEGER | Die Anzahl der Ereignisse im Unternehmen.

### Link zum Code zur Erstellung  der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/creating_db.ipynb#scrollTo=fFi8SLgG-WO_&line=3&uniqifier=1)

# Tabelle payers 


|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
🔑 | Id | STRING | Primärschlüssel, Id der Krankenkasse.
  | Name | STRING | Name der Krankenkasse.
  | Address | STRING | Adresse der Krankenkasse.
  | City | VARCHAR | Die Stadt von der Adresse der Krankenkasse.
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

### Link zum Code zur Erstellung  der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/creating_db.ipynb#scrollTo=wOC7H0NSBImi&line=2&uniqifier=1)
  
  

 
# Tabelle providers  
  
  
|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
🔑 | Id | STRING | Primärschlüssel, Id des Klinikers / der Klinikerin.
🗝️ | Organization | STRING | Unternehmen, in dem der Kliniker / die Klinikerin arbeitet.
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



# Tabelle encounters  
  

|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
🔑 | Id | STRING  | Primärschlüssel, Id des Ereignisses
  | Start | DATE | Startdatum und -zeit des Ereignisses.
  | Stop | DATE | Enddatum und -zeit des Ereignisses.
🗝️ | Patient | STRING | Id des Patienten, Fremdschlüssel auf Tabelle 'Patienten', Spalte 'Id'
🗝️ | Organization | STRING | Id des Unternehmens, Fremdschlüssel auf Tabelle 'Organizations', Spalte 'Id'
🗝️ | Provider | STRING | Id des Arztes / Ärztin, Fremdschlüssel auf Tabelle 'Provider', Spalte 'Id'
🗝️ | Payer | STRING | Id der Krankenkasse, Fremdschlüssel auf Tabelle 'Payer', Spalte 'Id'
  | EncounterClass | STRING | Klassifizierung des Ereignisses, zB. ambulatory, emergency, inpatient, wellness, oder urgentcare
  | Code | STRING | Der Code des Ereignisses anhand lt. SNOMED-CT
  | Description | STRING | Beschreibung des Ereignisses
  | Base_Encounter_Cost | FLOAT | Kosten des Ereignisses ohne Medikation, Impfungen, Proceduren usw.
  | Total_Claim_Cost | FLOAT | Gesamtkost des Ereignisses
  | Payer_Coverage | FLOAT | Summe bezahlt durch die Krankenkasse.
  | ReasonCode | STRING | Der ode der Diagnose lt. SNOMED-CT, nur wenn sich das Ereignis auf spezifische Krankheit bezieht.
  | ReasonDescription | STRING | Beschreibung des oberen Kods




# Tabelle devices  


|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
  | Start | DATE | Datum und Zeit - seit wann hat der Patient das Gerät.
  | Stop | DATE | Datum und Zeit - seit wann hat der Patient das Gerät nicht mehr (falls zutreffend).
🗝️ | Patient | STRING | Id des Patienten. Fremdschlüssel auf Tabelle 'patients', Spalte 'Id'
🗝️ | Encounter | STRING | Id des Ereignisses, mit dem die Anwendung des Geräts verbunden ist. Fremdschlüssel auf Tabelle 'enocunters', Spalte 'Id'
  | Code | STRING | Typ des Geräts lt. SNOMED-CT
  | Description | STRING | Beschreibung des Geräts.
  | UDI | STRING | [Unique Device Identifier](https://www.fda.gov/medical-devices/unique-device-identification-system-udi-system/udi-basics) des Geräts. 



# Tabelle careplans  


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



# Tabelle immunizations  


|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
  | Date | DATE | Das Datum der Durchführung der Immunisierung bzw. der Impfung.
🗝️ | Patient | STRING | Id des Patienten. Fremdschlüssel auf Tabelle 'patients', Spalte 'Id'
🗝️ | Encounter | STRING | Id des Ereignisses, mit dem die Immunisierung verbunden ist. Fremdschlüssel auf Tabelle 'enocunters', Spalte 'Id'
  | Code | STRING | Der Code des Impfstoffes lt. [CVX](https://www2a.cdc.gov/vaccines/iis/iisstandards/vaccines.asp?rpt=cvx).
  | Description | STRING | Beschreibung des Impfstoffes bzw. der Immunisierung.
  | Cost | FLOAT | Die Kosten der Immunisierung bzw. des Impfstoffes.



# Tabelle medications  


|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
  | Start | DATE | Datum und Zeit der Verordnung der Medikation.
  | Stop | DATE | Datum und Zeit der Absetzung der Medikation, falls zutreffend.
🗝️ | Patient | STRING | Id des Patienten. Fremdschlüssel auf Tabelle 'patients', Spalte 'Id'
🗝️ | Payer | STRING | Id der Kankenkasse. Fremdschlüssel auf Tabelle 'payer', Spalte 'Id'
🗝️ | Encounter | STRING | Id des Ereignisses, anhand dessen die Medikation verordnet wurde. Fremdschlüssel auf Tabelle 'enocunters', Spalte 'Id'
  | Code | STRING | Der Code der Medikation lt. [RxNorm](https://www.nlm.nih.gov/research/umls/rxnorm/index.html).
  | Description | STRING | Beschreibung der Medikation.
  | Base_Cost | FLOAT | Die Kosten der Medikation.
  | Payer_Coverage | FLOAT | Die Summe bezahlt durch die Krankenkasse.
  | Dispenses | INTEGER | Wie viel Mal die Medikation verschrieben wurde.
  | TotalCost | FLOAT | Die Gesamtkosten der Verordnung.
  | ReasonCode | STRING | Diagnose lt. SNOMED-CT als Grund für die Medikation.
  | ReasonDescription | STRING | Beschreibung der o.g. Diagnose.


# Tabelle observations


|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
  | Date | DATE | Datum und Zeit der Anmerkung, Messung oder Beobachtung.
🗝️ | Patient | STRING | Id des Patienten. Fremdschlüssel auf Tabelle 'patients', Spalte 'Id'
🗝️ | Encounter | STRING | Id des Ereignisses, anhand dessen Anmerkung bzw. die Beobachtung durchgeführt wurde. Fremdschlüssel auf Tabelle 'enocunters', Spalte 'Id'
  | Category | STRING | Kategorie der Anmerkung bzw. der Beobachtung.
  | Code | STRING | Der Code lt [LOINC](https://loinc.org)
  | Description | STRING | Beschreibung der Anmerkung, Messung oder Beobachtung.
  | Value | STRING | Der aufgenommene Wert.
  | Units | STRING | Die Einheiten des Wertes.
  | Type | STRING | Der Datentyp der Spalte 'Value'


  
# Tabelle payer_transitions  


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



# Tabelle procedures  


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

