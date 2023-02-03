# Tabelle conditions_info
Hierunter ist die modifizierte Tabelle 'conditions' zu sehen, diese wurde 'conditions _info' genannt.  
  
  

|---| Field Name | Data Type | Beschreibung |
|---|---|---|---|
  | START | DATE| Wann wurde die Diagnose gestellt|
  | STOP | DATE| Wann ist der Patient genesen|
 🗝️| [PATIENT](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients')   | VARCHAR|Id des Patienten. Ist Fremdschlüssel auf die Spalte 'Id' in der Tabelle 'Patienten'|
  | CODE | VARCHAR| Der Code der Diagnose lt. SNOMED-CT|
  
