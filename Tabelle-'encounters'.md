
|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
🔑 | Id | STRING  | Primärschlüssel, Id des Ereignisses
  | Start | DATE | Startdatum und -zeit des Ereignisses.
  | Stop | DATE | Enddatum und -zeit des Ereignisses.
🗝️ | [Patient](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients') | STRING | Id des Patienten, Fremdschlüssel auf Tabelle 'Patienten', Spalte 'Id'
🗝️ | [Organization](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'organizations') | STRING | Id des Unternehmens, Fremdschlüssel auf Tabelle 'Organizations', Spalte 'Id'
🗝️ | [Provider](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'providers') | STRING | Id des Arztes / Ärztin, Fremdschlüssel auf Tabelle 'Provider', Spalte 'Id'
🗝️ | [Payer](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=wOC7H0NSBImi&line=8&uniqifier=1) | STRING | Id der Krankenkasse, Fremdschlüssel auf Tabelle 'Payer', Spalte 'Id'
  | EncounterClass | STRING | Klassifizierung des Ereignisses, zB. ambulatory, emergency, inpatient, wellness, oder urgentcare
  | Code | STRING | Der Code des Ereignisses anhand lt. SNOMED-CT
  | Description | STRING | Beschreibung des Ereignisses
  | Base_Encounter_Cost | FLOAT | Kosten des Ereignisses ohne Medikation, Impfungen, Proceduren usw.
  | Total_Claim_Cost | FLOAT | Gesamtkost des Ereignisses
  | Payer_Coverage | FLOAT | Summe bezahlt durch die Krankenkasse.
  | ReasonCode | STRING | Der ode der Diagnose lt. SNOMED-CT, nur wenn sich das Ereignis auf spezifische Krankheit bezieht.
  | ReasonDescription | STRING | Beschreibung des oberen Kods


### SQL Code
Die Tabelle wurde mittels SQL-Statement implementiert. Link zum Code zur Erstellung  der Tabelle ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=nAOIOqVwboYT&line=7&uniqifier=1)