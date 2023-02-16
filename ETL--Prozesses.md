# DRAFT
## Einleitung 

Im Rahmen des MetaHeart Projekt wurden zur Vorbereitung der Datenwarehouseerstellung die Daten aus den Quelldaten **extrtahiert** und zunächst jene identifiziert, die für die Studie notwendig sind. Das reduzierte Datensatz wurde dann so verändert und angepasst, dass die im Datensatz verbleibenden Daten ausreichend umfangreich ist, um die Analyse durchzuführen. Gleichfalls sind die Daten soweit reduziert, dass nur notwendige Daten vorhanden sind, so dass Analysezeit und -komplexität reduziert werden können. Die verbleibenenden **transfomierten** Daten werden im Anschluss ins Datenwarehouse **geladen**. Die Durchführung der Schritte schloß in diesem Fall auch die Annoymisierung der Patientendaten ein, dies war in vorherigen Schritten nicht möglich, da die Datenerhebung von Dritten duchgeführt worden ist, und so lediglich die vollständigen Informationen erhältlich waren. 

## Dokumentation der einzelnen Schritte

### Extraktion der relevanten Daten
Nicht alle Daten, die in unserer Datenbank enthalten sind, sind für unsere Forschungsfrage wichtig. Zunächst werden die entsprechenden Tabellen identifiziert. Das sind:
* [Tabelle patients](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients')
* [Tabelle medications](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'medications')
* [Tabelle conditions](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'conditions')
  
### Reduktion der Spalten
Des weiteren, nicht alle Spalten in den einzelnen Tabellen sind relevant. Die **Reduktion der Spaltenanzahl** dient nicht lediglich **Optimierung**, sondern auch dem **Schutz der vulnerablen Daten**, durch welche Personen identifiziert werden können. Somit entfallen in den o.g. Tabellen mehrere Spalten, wie folgt:
  
Eine Tabelle ['patients_info'](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients_info') entsteht aus ['patients'](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients'). Es entfallen:
* SSN 
* DRIVERS
* PASSPORT
* PREFIX 
* FIRST 
* LAST 
* SUFFIX 
* MAIDEN 
* MARITAL
* GENDER
* BIRTHPLACE
* ADDRESS
* CITY
* STATE
* COUNTY
* ZIP
* LAT
* LON
* HEALTHCARE_EXPENSES 
* HEALTHCARE_COVERAGE


Eine Tabelle ['medications_info'](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'medications_info') entsteht aus ['medications'](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'medications'). Es entfallen:
* Payer 
* Encounter 
* Description 
* Base_Cost
* Payer_Coverage
* Dispenses
* TotalCost
* ReasonCode 
* ReasonDescription
  
Eine Tabelle ['conditions_info'](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'conditions_info') entsteht aus ['conditions'](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'conditions'). Es entfallen:
* Encounter
* Description

### Auslagern bestimmter Spalten
Im Projekt wird die Frage nach **Anzahl** der Medikamente und Begleiterkrankungen gestellt. Jedes Medikament wird durch seinen Code identifiziert und dieser ist mit einer Beschreibung verknüpft, also einem String. Strings sind variablen die verhältnismäßig viel Platz im Speicher nehmen können und deren Wiederholen für jeden Eintrag in der Tabelle bringt keine Vorteile. Um gegebenenfalls auf die Medikamentennamen Zugriff zu haben, werden diese nicht gelöscht, sondern nur in eine getrennte Tabelle ausgelagert. Somit wird die Spalte 'Description' von der Tabelle medicaments_info entfernt. Es wird dann eine neue Tabelle generiert 'med_codes', die nur die entsprechenden Codes enthält zusammen mit deren Beschreibungen.  
Dieser Schritt ähnelt der **Normalisierung** von Tabellen, ist jedoch in diesem Fall nur zwecks Optimierung der Analyse durchgeführt worden.  
Das selbe Prozess wird an der Tabelle 'conditions_info' durchgeführt.  
Somit entstehen die folgenden Tabellen:
* [med_codes](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'med_codes')  
* [conditions_codes](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'conditions_codes')  
  
Somit entsteht ein **Datawarehouse**. Mehr zu dessen Struktur auf dieser [Wiki-Seite](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datawarehouse#identifikation-der-für-die-forschungsfrage-relevanten-daten)
  
### Pseudonymisierung der IDs der Patienten
Selbst wenn der Name, die Adresse und Verknüpfung zur entsprechenden Krankenkasse eliminiert oder ausgeblendet werden, jede Person in der Studie kann eindeutig durch ihre Identifikationsnummer identifiziert werden. Es ist dann wichtig, dass diese IDs nicht in der Analyse gezeigt werden. Man kann sie jedoch nicht eliminieren, denn genau durch diese Identifikationsnummer sind die einzelnen Tabellen miteinander verknüpft. Es werden somit neue Identifikationsnummer vergeben in Form von zufälligen Strings.  
  
Im Verlauf einer Studie ist es jedoch manchmal vorteilhaft, den Prozess rückgängig machen zu können, beispielweise um mit einem Studienteilnehmer Kontakt aufzunehmen. Somit wird ein Dictionary erstellt, das die IDs der Patienten zusammen mit den für jede ID vergebenen Pseudo-IDs zusammensetzt. Es wird anschließend als getrenntes .csv Datei auf dem Google Drive gespeichert:
* [Tabelle 'pseudo'](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'pseudo')  
Eine Funktion wird definiert ([Link zum Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/ETL.ipynb#scrollTo=Vr6ddez3blUs&line=3&uniqifier=1)), um einen zufälligen String zu generieren. Danach werden die originalen und neuen IDs in einem Dictionary gespeichert ([Link zum Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/ETL.ipynb#scrollTo=izHtf-ZRWg-i&line=3&uniqifier=1)). Anschließend wird das Dictionary als ein .csv File auf dem Google Drive gespeichert ([Link zum Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/ETL.ipynb#scrollTo=0-t8AtVpPaTZ&line=5&uniqifier=1)).



### [ETL-Code Zugang Colab](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/ETL.ipynb)