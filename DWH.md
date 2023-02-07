in progress...
  
  
  

# Identifikation der für die Forschungsfrage relevanten Daten
  
  
## Identifikation der relevanten Tabellen
Das Projekt hat zum Ziel festzustellen, ob eine Häufung von Begleiterkrankungen bei Patienten mit methabolischem Syndrom mit der Ethnie der Patienten korreliert. Zusätzlich wird überprüft, ob eine Gesamtanzahl der Medikamente sich zwischen den Gruppen unterscheidet.  
Somit sind für die Zwecke des Projektes die folgenden 3 Tabellen wichtig:

* [Tabelle patients](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients')  
* [Tabelle conditions](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'conditions')  
* [Tabelle medications](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'medications')  
  
Die folgenden Tabellen entfallen und werden ins neuerstellte DataWarehouse **nicht** geladen:  
  
* [Tabelle organizations](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'organizations')  
* [Tabelle payers](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=wOC7H0NSBImi&line=8&uniqifier=1)  
* [Tabelle providers](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'providers')  
* [Tabelle encounters](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'encounters')  
* [Tabelle devices](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'devices')  
* [Tabelle careplans](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'careplans')  
* [Tabelle immunizations](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'immunizations')  
* [Tabelle observations](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'observations')  
* [Tabelle payer_transitions](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'payer_transitions')  
* [Tabelle procedures](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'procedures')  
  

## Identifikation der für die Auswertung relevanten Informationen aus den Datenbanken 
In den oben genannten 3 Tabellen sind nicht alle Attribute für unsere Forschungsfrage relevant. Nach entsprechender Selektion der Attribute wurden neue Tabellen generiert, diese werden unten präsentiert. Zusätzlich wurden 2 neue Tabellen erstellt um auf ausgelagerte Beschreibungen der SNOMED und RxNorm Codes zu erfassen und separiert abzulegen, da diese größtenteils für die analytischen Prozesses irrelevant sind und einfacher an numerischen Codes durchgeführt wird, diese dienen lediglich am Ende der entsprechenden Kennzeichnung.  
Somit sind folgende Tabellen entstanden:

[Tabelle medications_info](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'medications_info')  
[Tabelle conditions_info](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'conditions_info')  
[Tabelle patients_info](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients_info')  
[Tabelle conditions_codes](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'conditions_codes')  
[Tabelle med_codes](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'med_codes')  


## Erstellung neuer Datenbank - Datawarehouse
Es wird eine neue Datenbank erstellt, die nur diejenigen Informationen enthält, die für unsere Forschungsfrage wesentlich sind. Das sind die o.g. Tabellen, den Code zum Erstellen des Datawarehouses ist hier zu finden. (NOCH ZU VERLINKEN)
  
Nach Star-Schema  wird in unserem Projekt die 'patients_info' Tabelle die zentrale Tabelle, die am häufigsten abgefragt wird. Diese wird mit der Tabelle 'conditions_info' und 'medications_info' verknüpft, diese werden hiernach mit den Tabellen 'conditions_codes' und 'med_codes' mittels Foreign Key Constraints verknüpft.  
  
  
## Schema

![](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/DWHscheme.png)


