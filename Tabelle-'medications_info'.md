# Tabelle medications_info
Hierunter ist die modifizierte Tabelle 'medications' zu sehen, diese wurde 'medications_info' genannt.  
  


|---| Field Name | Data Type | Beschreibung| Quelldatenbank | Quelltabelle | Quellspalte |
|---|---|---|---|---|---|---|
  | Start | DATE | Datum und Zeit der Verordnung der Medikation.| [teamc_db.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_db.db) | medications | Start |
  | Stop | DATE | Datum und Zeit der Absetzung der Medikation, falls zutreffend.| [teamc_db.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_db.db) | medications | Stop |
🗝️ | [Patient](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients') | STRING | Id des Patienten. Fremdschlüssel auf Tabelle 'patients', Spalte 'Id'| [teamc_db.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_db.db) | medications | Patient |
  | Code | STRING | Der Code der Medikation lt. [RxNorm](https://www.nlm.nih.gov/research/umls/rxnorm/index.html)| [teamc_db.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_db.db) | medications | Code |
  
  


  
