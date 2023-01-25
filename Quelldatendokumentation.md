## Einleitung
Das METAHEART Project basiert auf den synthetischen Daten generiert durch [Synth TM synthetic patient generator](https://github.com/synthetichealth/synthea). Es werden künstliche, aber realistische Daten von Patienten und deren Krankengeschichte generiert in Form von .csv Dateien. Für die Zwecke des Projektes werden diese Daten als reale Daten behandelt.

## Datenerhebung / Datenquelle
Wie oben erwähnt, die uns verfügbaren Daten sind synthetische Patiententaten, die durch den o.g. Generator erstellt wurden. Die Daten sind zwar nicht wahr, ähneln jedoch in ihrer Struktur reale retrospektive Patientendaten. Anhand der retrospektiven Daten wird in unserem Projekt versucht, die gestellte Forschungsfrage zu beantworten.

## Umfang der Daten
Die folgenden Dateien sind verfügbar, hier mit kurzer Beschreibung bzgl. des Inhaltes. Alle sind in Form von .csv Dateien.

|Datei|Inhalt|
|---|---|
|[patients.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/patients.csv)|Patientenbezogene demografische Daten|
|[organizations.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/organizations.csv)|Unternehmen, auch Krankenhäuser|
|[payers.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/payers.csv)|Krankenkassendaten|
|[providers.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/providers.csv)|KlinikerInnenk, die die Patienten behandeln|
|[encounters.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/encounters.csv)|Patientenbezogene Ereignisse (Untersuchungen, Notfälle usw.)|
|[conditions.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/conditions.csv)|Diagnosen bzw. Krankheiten|
|[devices.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/devices.csv)|Patientenbezogene permanente bzw. semipermanente medizinische Geräte|
|[careplans.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/careplans.csv)|Patientenbehandlungpläne|
|[immunizations.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/immunizations.csv)|Immunisierung-, bzw. Impfdaten der Patienten|
|[medications.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/medications.csv)|Medikamente der Patienten|
|[observations.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/observations.csv)|Klinische Befunde, Beobachtungen|
|[payer_transitions.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/payer_transitions.csv)|Krankenkassenwechel|
|[procedures.csv](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/procedures.csv)|Medizinische Prozeduren, Operationen|


## Datenbankerstellung
Von den oben genannten Dateien wird eine relationale Datenbank erstellt. Der Code wurde in Google Colab Notebook geschrieben.
Der vollständige Code ist als Google Colab Notebook [hier](https://github.com/Fuenfgeld/DMA2023TeamC/blob/5834191e76c498bee871512fdabe519cbe3a2d79/creating_db.ipynb) verfügbar.

## Einzelne Tabellen
In folgenden Kapiteln werden die von den o.g. Dateien erstellte Tabellen vorgestellt mit kurzer Beschreibung der einzelnen Spalten. 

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
  
  
## Datenbankschema [#6](https://github.com/Fuenfgeld/DMA2023TeamC/issues/6)
Hierunter ist ein graphisches Datenbankschema vorgestellt. Somit sind die einzelne Abhängigkeiten zwischen den Tabellen, inklusive Fremdschlüssel, übersichtlicher zu sehen.
![](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/DBscheme_light.png)