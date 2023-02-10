# Tabelle patients_info
Hierunter ist die modifizierte Tabelle 'patienten' zu sehen, diese wurde 'patienten_info' genannt.  
  

|---| Field Name | Data Type | Beschreibung | Quelldatenbank | Quelltabelle | Quellspalte |
|---|---|---|---|---|---|---|
| *🔑 ⬋ | Id|VARCHAR| Pseudonymisierte Patientenidentifikationsnummer| [teamc_dwh.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_db.db) | [pseudo](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'pseudo') | new_Id |
|  | BIRTHDATE|DATE|Geburtsdatum | [teamc_db.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_db.db) | patients | BIRTHDATE |
|  | DEATHDATE|DATE|Todesdatum| [teamc_db.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_db.db) | patients | DEATHDATE |
|  | RACE| VARCHAR  | Herkunft der Patienten im Bezug auf die Rasse| [teamc_db.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_db.db) | patients | RACE |
|  | ETHNICITY| VARCHAR |Herkunft der Patienten im Bezug auf die Ethnie | [teamc_db.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_db.db) | patients | ETHNICITY |
  