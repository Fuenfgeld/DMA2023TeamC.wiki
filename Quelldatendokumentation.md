## Einleitung
Das METAHEART Project basiert auf den synthetischen Daten generiert durch [Synth TM synthetic patient generator](https://github.com/synthetichealth/synthea). Es werden künstliche, aber realistische Daten von Patienten und deren Krankengeschichte generiert in Form von .csv Dateien. Für die Zwecke des Projektes werden diese Daten als reale Daten behandelt.

## Datenerhebung / Datenquelle
Retrospektive Daten, ggf welche KH usw.

## Umfang der Daten
Die folgenden Dateien sind verfügbar, hier mit kurzer Beschreibung bzgl. des Inhaltes. Alle sind in Form von .csv Dateien.

|Datei|Inhalt|
|---|---|
|patients.csv|Patientenbezogene demografische Daten|
|organizations.csv|Unternehmen, auch Krankenhäuser|
|payers.csv|Krankenkassendaten|
|providers.csv|KlinikerInnenk, die die Patienten behandeln|
|encounters.csv|Patientenbezogene Ereignisse|
|conditions.csv|Diagnosen bzw. Krankheiten|
|devices.csv|Patientenbezogene permanente bzw. semipermanente medizinische Geräte|
|careplans.csv|Patientenbehandlungpläne|
|immunizations.csv|Immunisierung-, bzw. Impfdaten der Patienten|
|medications.csv|Medikamente der Patienten|
|observations.csv|Klinische Befunde, Beobachtungen|
|payer_transitions.csv|Krankenkassenwechel|
|procedures.csv|Medizinische Prozeduren, Operationen|


## Datenbankerstellung
Von den oben genannten Dateien wird eine relationale Datenbank erstellt.
Der vollständige Code ist als Google Colab Notebook [hier](https://github.com/Fuenfgeld/DMA2023TeamC/blob/5834191e76c498bee871512fdabe519cbe3a2d79/creating_db.ipynb) verfügbar.

## Einzelne Tabellen
In folgenden Kapiteln werden die von den o.g. Dateien erstellte Tabellen besprochen. Anschließend wird ein grafisches Datenbankschema erstellt zur Übersicht der Daten, die für die Forschungsfrage des Projektes wesentlich sind. 

# Todo: Links erstellen

Tabelle patients  
Tabelle organizations  
Tabelle payers  
Tabelle providers  
Tabelle encounters  
Tabelle conditions  
Tabelle devices  
Tabelle careplans  
Tabelle immunizations  
Tabelle medications  
Tabelle observations  
Tabelle payer_transitions  
Tabelle procedures  
