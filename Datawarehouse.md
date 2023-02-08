

# Identifikation der für die Forschungsfrage relevanten Daten
  
  
## Studienrelevante Daten 
Das Projekt hat zum Ziel festzustellen, ob eine Häufung von Begleiterkrankungen bei Patienten mit Metabolischem Syndrom mit der Ethnie der Patienten korreliert. Zusätzlich wird überprüft, ob eine Gesamtanzahl der Medikamente sich zwischen den Gruppen unterscheidet.  
Somit sind für die Zwecke des Projektes die folgenden 3 Tabellen als [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Quelldatendokumentation#quelldatentabellen) relevant:

* [Tabelle patients](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients')  
* [Tabelle conditions](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'conditions')  
* [Tabelle medications](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'medications')  
  
## Identifikation der für die Auswertung relevanten Informationen aus den Datenbanken 
In den [oben](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datawarehouse#studienrelevante-daten) genannten 3 Tabellen sind nicht alle Attribute für die Beantwortung unserer Forschungsfrage relevant. Nach entsprechender Selektion der Attribute wurden neue, so genannte [Dimensionstabellen ersten Grades](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datawarehouse#dimensionstabellen-1-grades) generiert, die sich um die [Faktentabelle](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datawarehouse/_edit#faktentabelle) herum anlagern. Zusätzlich wurden 2 neue Tabellen als [Dimensionstabellen zweiten Grades](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datawarehouse/_edit#dimensionstabellen-2-grades) erstellt, die die Beschreibungen der [SNOMED-CT](https://www.snomed.org/snomed-ct/Use-SNOMED-CT) und [RxNorm](https://www.nlm.nih.gov/research/umls/rxnorm/index.html) Codes enthalten. Durch diese Auslagerung der Code-Beschreibungen wird die Analyse der Daten effizienter.
Somit sind folgende Tabellen entstanden:

### Faktentabelle

* [Tabelle patients_info](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients_info')  

### Dimensionstabellen 1. Grades
 
* [Tabelle conditions_info](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'conditions_info')
* [Tabelle medications_info](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'medications_info') 

### Dimensionstabellen 2. Grades  

* [Tabelle conditions_codes](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'conditions_codes')  
* [Tabelle med_codes](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'med_codes')  

## Erstellung neuer Datenbank - Datawarehouse
Es wird eine neue Datenbank erstellt, die nur diejenigen Informationen enthält, die für unsere Forschungsfrage wesentlich sind. Das sind die o.g. Tabellen, den Code zum Erstellen des Datawarehouses ist hier zu finden. (NOCH ZU VERLINKEN)
  
Nach Star-Schema  wird in unserem Projekt die 'patients_info' Tabelle die zentrale Tabelle, die am häufigsten abgefragt wird. Diese wird mit der Tabelle 'conditions_info' und 'medications_info' verknüpft, diese werden hiernach mit den Tabellen 'conditions_codes' und 'med_codes' mittels Foreign Key Constraints verknüpft.  
  
  
## Schema

![](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/DWHscheme.png)


