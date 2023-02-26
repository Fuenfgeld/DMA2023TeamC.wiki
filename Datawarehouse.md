

# Identifikation der für die Forschungsfrage relevanten Daten
  
  
## Studienrelevante Daten 
Das Projekt hat zum Ziel festzustellen, ob eine Häufung von Begleiterkrankungen bei Patienten mit Metabolischem Syndrom mit der Ethnie der Patienten korreliert. Zusätzlich wird überprüft, ob eine Gesamtanzahl der Medikamente sich zwischen den Gruppen unterscheidet.  
Somit sind für die Zwecke des Projektes die folgenden 3 Tabellen als [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Quelldatendokumentation#quelldatentabellen) relevant:

* [Tabelle patients](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients')  
* [Tabelle conditions](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'conditions')  
* [Tabelle medications](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'medications')  
  
## Identifikation der für die Auswertung relevanten Informationen aus den Datenbanken 
In den [oben](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datawarehouse#studienrelevante-daten) genannten 3 Tabellen sind nicht alle Attribute für die Beantwortung unserer Forschungsfrage relevant. Nach entsprechender Selektion der Attribute wurden neue, so genannte [Dimensionstabellen ersten Grades](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datawarehouse#dimensionstabellen-1-grades) generiert, die sich um die [Faktentabelle](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datawarehouse#faktentabelle) herum anlagern. Zusätzlich wurden 2 neue Tabellen als [Dimensionstabellen zweiten Grades](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datawarehouse#dimensionstabellen-2-grades) erstellt, die die Beschreibungen der [SNOMED-CT](https://www.snomed.org/snomed-ct/Use-SNOMED-CT) und [RxNorm](https://www.nlm.nih.gov/research/umls/rxnorm/index.html) Codes enthalten. Durch diese Auslagerung der Code-Beschreibungen wird die Analyse der Daten effizienter.
Somit sind folgende Tabellen entstanden:

### Faktentabelle

* [Tabelle patients_info](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients_info')  

### Dimensionstabellen 1. Grades
 
* [Tabelle conditions_info](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'conditions_info')
* [Tabelle medications_info](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'medications_info') 

### Dimensionstabellen 2. Grades  

* [Tabelle conditions_codes](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'conditions_codes')  
* [Tabelle med_codes](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'med_codes')  

## Erstellung der Datawarehouse-Datenbank
Mit [Faktentabelle](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datawarehouse#faktentabelle), [Dimensionstabellen ersten Grades](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datawarehouse#dimensionstabellen-1-grades) und [Dimensionstabellen zweiten Grades](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datawarehouse#dimensionstabellen-2-grades) wird eine neue Datenbank, das Datawarehouse erstellt, die nur diejenigen Informationen enthält, die für die Überprüfung unserer [Hypothese](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/METAHEART-Projekt#14-hypothese) wesentlich sind. Mithilfe des [_hier_](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/ETL.ipynb) verfügbaren Codes werden diese Tabellen nach dem Prinzip eines [Snowflake-Datenbankschemas](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datawarehouse#snowflake-datenbankschema) in der Datawarehouse-Datenbank zusammengefügt. Ein Snowflake-Datenbankschema ist eine Weiterführung des Sternschemas. Sie sind gekennzeichnet dadurch, dass jede weitere Hierarchiestufe durch eine weitere Datenbanktabelle realisiert wird.

  
## Snowflake-Datenbankschema

![](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/DWHscheme.png)


