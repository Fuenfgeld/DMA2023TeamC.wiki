
# Datengrundlage
## Einleitung
Das METAHEART Project basiert auf den synthetischen Daten generiert durch [Synth TM synthetic patient generator](https://github.com/synthetichealth/synthea). Es werden künstliche, aber realistische Daten von Patienten und deren Krankengeschichte generiert in Form von .csv-Dateien. Für die Zwecke des Projektes werden diese Daten als reale Daten behandelt.

## Datenerhebung / Datenquelle
Wie oben erwähnt sind die dieser Studie zugrundeliegenden Daten synthetische Patiententaten, die strukturell realen Daten entsprechen. Zum Zwecke dieses Projektes werden sie als reale retrospektive Daten, entnommen aus den Datenbanken verschiedener Krankenhäuser in Massachusetts(USA), verwendet, um die Forschungsfrage zu beantworten.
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

## Metadaten _Abschnitt noch mal überarbeiten?_ 

Die Metadaten der Studie sind in dem File Metadata_MetaHeart_Study_2023_V erfasst, die Versionen werden mit dem Backup upgedated und erhalten werden als solche gekennzeichnet. Jede Version ist durch eine doi eindeutig zu identifizieren. Die gegenwärtig aktuelle Version kann unter doi: [20394.dat.MetHea23_HD_Data_V2.2](https://github.com/Fuenfgeld/DMA2023TeamC/files/10675102/20394.dat.MetHea23_HD_Data_V2.2.pdf) abgerufen werden.

[Metadata_MetaHeart_Study_2023_V1.pdf](https://github.com/Fuenfgeld/DMA2023TeamC/files/10675181/Metadata_MetaHeart_Study_2023_V1.pdf)
