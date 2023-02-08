# Tabelle conditions_info
Hierunter ist die modifizierte Tabelle 'conditions' zu sehen, diese wurde 'conditions _info' genannt.  
  
  

|---| Field Name | Data Type | Beschreibung | Quelldatenbank | Quelltabelle | Quellspalte |
|---|---|---|---|---|---|---|
  | START | DATE| Wann wurde die Diagnose gestellt|[teamc_db.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_db.db) | conditions | START |
  | STOP | DATE| Wann ist der Patient genesen||[teamc_db.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_db.db) | conditions | STOP |
 🗝️| [PATIENT](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients')   | VARCHAR|Id des Patienten. Ist Fremdschlüssel auf die Spalte 'Id' in der Tabelle 'Patienten'||[teamc_db.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_db.db) | conditions | PATIENT |
  | CODE | VARCHAR| Der Code der Diagnose lt. [SNOMED-CT](https://www.snomed.org/snomed-ct/Use-SNOMED-CT)||[teamc_db.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_db.db) | conditions | CODE |
  
