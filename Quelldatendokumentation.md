
## Datenerhebung / Datenquellen
Die dieser Studie zugrundeliegenden Daten sind Patientendaten, die im Rahmen von Untersuchungen in Krankenhäusern erfasst worden sind. Die Gesamtheit der Daten entstammt den Krankenhausinformationssystemen verschiedener Krankenhäuser in Massachusetts (USA) und wurden in Übereinstimmung mit denen für Kliniken vorgeschriebenen Kriterien und Prozessen erhoben. Die für diese Studie verwendeten Daten sind somit retrosprtive Bestandsdaten, die in der Studie Verwendung finden.  

## Umfang der Daten
Die folgenden .csv-Dateien stehen diesem Projekt zur Verfügung und werden im Folgenden bzgl. ihres Inhaltes kurz beschrieben:

|Datei|Inhalt|
|---|---|
|[patients.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/patients.csv)|Patientenbezogene demografische Daten|
|[organizations.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/organizations.csv)|Unternehmen, auch Krankenhäuser|
|[payers.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/payers.csv)|Krankenkassendaten|
|[providers.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/providers.csv)|KlinikerInnen, die die Patienten behandeln|
|[encounters.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/encounters.csv)|Patientenbezogene Ereignisse (Untersuchungen, Notfälle usw.)|
|[conditions.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/conditions.csv)|Diagnosen bzw. Krankheiten|
|[devices.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/devices.csv)|Patientenbezogene permanente bzw. semipermanente medizinische Geräte|
|[careplans.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/careplans.csv)|Patientenbehandlungspläne|
|[immunizations.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/immunizations.csv)|Immunisierungs-, bzw. Impfdaten der Patienten|
|[medications.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/medications.csv)|Medikamente der Patienten|
|[observations.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/observations.csv)|Klinische Befunde, Beobachtungen|
|[payer_transitions.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/payer_transitions.csv)|Krankenkassenwechsel|
|[procedures.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/procedures.csv)|Medizinische Prozeduren, Operationen|

## Datenbankerstellung
Von den oben genannten Dateien wird eine relationale Datenbank erstellt. Der Code wurde in Google Colab Notebook geschrieben.
Der vollständige Code ist als Google Colab Notebook [hier](https://github.com/Fuenfgeld/DMA2023TeamC/blob/5834191e76c498bee871512fdabe519cbe3a2d79/creating_db.ipynb) verfügbar.

## Quelldatentabellen
In folgenden Kapiteln werden die aus den o.g. Dateien erstellten Tabellen vorgestellt und die einzelnen Spalten kurz beschrieben. 

[Tabelle patients](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients')  
[Tabelle organizations](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'organizations')  
[Tabelle payers](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/creating_db.ipynb#scrollTo=wOC7H0NSBImi&line=8&uniqifier=1)  
[Tabelle providers](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'providers')  
[Tabelle encounters](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'encounters')  
[Tabelle conditions](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'conditions')  
[Tabelle devices](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'devices')  
[Tabelle careplans](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'careplans')  
[Tabelle immunizations](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'immunizations')  
[Tabelle medications](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'medications')  
[Tabelle observations](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'observations')  
[Tabelle payer_transitions](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'payer_transitions')  
[Tabelle procedures](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'procedures')  
  
  
## Datenbankschema
Im Folgenden ist das Datenbankschema graphisch dargestellt. Somit sind die einzelne Abhängigkeiten zwischen den Tabellen, inklusive Fremdschlüssel, übersichtlicher zu erkennen.  
![](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/DBscheme_light.png)