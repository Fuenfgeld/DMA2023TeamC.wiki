### METAHEART 
Eine Studie über das Metabolische Syndrom und seine Auswirkungen auf das Herz-Kreislaufsystem

## Inhaltsverzeichnis
1. [Administrative Daten](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenmanagementplan-(DMP)--METAHEART#1-administrative-daten)
2. [Verantwortlichkeiten](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenmanagementplan-(DMP)--METAHEART#2-verantwortlichkeiten)
3. [Datenmanagement](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenmanagementplan-(DMP)--METAHEART#3-datenmanagement)

   3.1 [Datenerhebung](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenmanagementplan-(DMP)--METAHEART#31--datenerhebung-und--prozessierung) (Daten generieren und bearbeiten)

   3.2 [Datenspeicherung und Datenzugriff](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenmanagementplan-(DMP)--METAHEART#32-datenspeicherung-und-datenzugriff)

   3.3 [Datendokumentation und Metadaten erstellen](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenmanagementplan-(DMP)--METAHEART#33-datendokumentation-und-metadaten-erstellen)

   3.4 [Data Sharing](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenmanagementplan-(DMP)--METAHEART#34-data-sharing)

## 1. Administrative Daten

Projekt ID | 2023_GC_DMP_METAHEART
-- | --
Projektname | MetaHeart
Projekttitel | Begleiterkrankungen des Herz-Kreislaufsystems in Patienten mit Metabolischem Syndrom untersucht mit besonderem Fokus auf ethnische Herkunft
Projektbeschreibung mit Datensatzbeschreibung | Die Daten werden im Rahmen einer Studie erhoben in der medizinische Daten von Patienten, diagnostiziert mit dem Metabolischen Syndrom, in Routineuntersuchungen hinsichtlich von Herz-Kreislauferkrankungen untersucht wurden. Die Daten enthalten die vollständige Krankenakte der teilnehmenden Patienten. Die Feststellung der jeweiligen Ethnie beruht auf Selbsteinschätzung und ist auf vier Kategorien begrenzt (Hispanoamerikaner, Afroamerikaner, Asiat and Kaukasier)
Projektlaufzeit (Beginn/Ende) | 5 Wochen
Forschungsförderer und –programm bzw. Eigenfinanzierung | -Stiftung zur Förderung personalisierter medizinischer Behandlung, Bonn, Deutschland, Förderlinie: Personalisierte Medizin (2022 bis 2030), Fördernummer:SFPMB_2023_007 -BMBF, Berlin Deutschland, Förderaufruf Medizinische Datenanalyse (2020 bis 2025), Fördernummer: HM_2022_0583
Projektleiter ICON | Dr. Hanna Hausmann
Studienleiter (Principal Investigator), falls bekannt ORCID | Dr. Piotr Nowak
Zuständige Ethikkommission, Votum | Ethikkommission der Universität Rohrblick, Studie als unbedenklich eingestuft
Relevante Policies (falls vorhanden) | Datenmanagement in Übereinstimmung mit den Richtlinien der Open Data Policy des Universitätsklinikums Würzburg, auf Grundlage der FAIR Standards und unter Berücksichtigung der besonderen Datenschutz-Regeln für Patientendaten
Zu beachtende Vorgaben von Dritten, optional | Keine
Geplantes Publikationsdatum / Zeitraum der Datenpublikation | Nach Abschluß des Projekts, 3/2023
Geplante Kosten (falls Kosten nicht durch Dritte getragen werden, z.B. für Datenmanagement (FAIRe Daten), Archivierung) | Kosten für Archivierung ca. 10.000€ für 10 Jahre
Datum der Erstellung/Änderung DMP, Version | 2023_01_17_DMP_GroupC_META_V1

## 2. Verantwortlichkeiten

Rolle | Name / Kontaktdaten | Kommentar
-- | -- | --
Forscher, | Dr. Alexandra Mazur Städtisches Klinikum Rohrblick Hauptstrasse 10 69133 Rohrblick Tel.: 0152/49384392 Email: PS_2034(at)clinic-HD.de |  
DIZ, optional | DIZ Universität Heidelberg |  
Datenmanager | Dr. Hanna Hausmann, DIZ Rohrblick, Bereich Medizindaten Dr. Hanna Hausmann, IT-Unit Klinikum Rohrblick, Bereich Datensicherheit | Organisation des Datenmanagements und der sicheren Speicherung und Langzeitarchivierung der generierten digitalen Forschungsdaten
Externe Partner | Klinkkonsortium East Coast US |  

## 3. Datenmanagement

### 3.1  Datenerhebung und -prozessierung

A. Beschreibung der zu erhebenden Forschungsdaten 

Die Forschungsdaten werden aus einer bereits existierenden Patientendatenbank der Krankenhäuser unter Leitung des Unternehmens "Healthpay" in Massachusetts (USA) entnommen. Die in der Klinik verwendeten Datenbanksysteme sind zusammengefasst im Krankenhausinformationssystem der Firma “Kranksein”. Dieses System enthält eine Untereinheit für die Speicherung bzw. zur Verfügungstellung der Patientendaten im Patientendatenmanagementsystem (PDMS). 
Die Patienten werden über die Verwendungszwecke ihrer Daten und über den Umfang der Datennutzung informiert. Hierbei werden sie ebenfalls darüber in Kenntnis gesetzt, dass die Daten anoymisiert werden, um ihre Identität zu schützen. Diese Informationen sind in der schriftlichen Vereinbarung, in der die Patienten der Datennutzung zustimmen, aufgelistet und werden in für medizinische Laien verständlicher Sprache erklärt. Die Zustimmung der Patienten erfolgt mit ihrer Unterschrift. 
Die Auswertung der Daten wird anhand des [Codes](https://github.com/Fuenfgeld/DMA2023TeamC/blob/5834191e76c498bee871512fdabe519cbe3a2d79/creating_db.ipynb), wie unter [Datenprozessierung](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/ETL--Prozesses) aufgeführt, analysiert. Die Daten werden vor ihrer Auswertung bzgl. der Qualität überprüft. Hierbei werden Vollständigkeit, Verlässlichkeit, sowie Repräsentativität berücksichtigt. 
Die Verfügbarkeit der pseudononymisierten Daten und der Informationen über die einzelnen Schritte der Analyse und deren Ergebnisse wird sichergestellt durch die Speicherung in dem öffentlich zugänglichen Repositorium [Dyard](https://datadryad.org/stash) unter dem Namen DMA2023TeamC unter der [MIT License](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/LICENSE). Die Rechte bleiben bei den Datenproduzenten und Art und Umfang der Zugriffsrechte sind über eine [Creative Commons Lizenz 4.0](https://creativecommons.org/).
![image](https://user-images.githubusercontent.com/122311423/223393555-ebcd489e-ca28-4222-bbac-fa6629f015e3.png) geregelt Die Daten werden damit zur Sekundärnutzung freigegeben (siehe auch 3.4 [Data sharing](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenmanagementplan-(DMP)--METAHEART#34-data-sharing)).
Im und aus dem Projekt entstehende Dokumente werden also projektbezogenen Dokumenten zugeordnet und erhalten eine Identifikationsnummer [doi](https://de.wikipedia.org/wiki/Digital_Object_Identifier) durch die europäische Organisation [mEDRA](https://www.medra.org/en/index.htm) nach [ISO 26324](https://www.iso.org/standard/81599.html) zur permanenten eindeutigen Zuordnung. 
Metadaten werden entsprechend zu den Rohdaten, Analysen und der Verarbeitung erhoben und als Projektdaten zum Projekt assoziiert, siehe [Sektion 3.3. Datendokumentation](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenmanagementplan-(DMP)--METAHEART#33-datendokumentation-und-metadaten-erstellen).

Die in der Studie genutzten Daten sind Bestandsdaten, die in standardisierter Form ins Krankenhausinformationssystem eingetragen worden sind. Die Bezeichnung, Art der Daten und Codierung sind identisch und orientieren sich an den Richtlinien und SOPs der Kliniken unter Verwendung des üblichen Codierungssystems für Diagnostik ([ICD10](https://www.who.int/classifications/classification-of-diseases)) und für die Behandlungsarten ([OPS-Kode](https://www.icd-code.de/ops-suche.html)).
Die erhobenen Daten umfassen solche Informationen, die die Diagnose und die Behandlung einbeziehen, sowie Daten hinsichtlich von Begleiterkrankungen des Herz-Kreislaufsystems.  
Entsprechend sind die Daten an einem Ort zusammengefasst und können von dort zentral abgerufen werden.
Voraussetzung für die Nutzung der Patientendaten ist die Zustimmung des Patienten und die Anonymisierung der Datensätze. Dafür haben die Patienten, wie oben beschrieben, eine Einverständniserklärung unterzeichnet und die Dokumentation dieses Vorgangs ist nicht Teil der Projektdaten. 

B. Verarbeitungsschritte der [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Quelldatendokumentation) und Datenanalyse

Die Daten liegen alle in elektronischer Form vor und werden vom krankenhauseigenen Informationssystem nach Vorlage des Projektplans, der Einwilligungserklärungen und Anonymisierung zugänglich gemacht. Der Zugriff ist reguliert und auf die Forschenden in der Studie beschränkt. Nach Erstellung der vollständigen Dokumentation werden die Daten im etablierten Standardverfahren anonymisiert und als Forschungsdatensatz außerhalb des Krankenhausinformationssystems abgelegt. 
Damit sind die Daten verfügbar und können im nächsten Schritt bereinigt werden. Dieser Vorgang beschränkt sich im Falle dieses Datensatzes auf die Identifizierung von duplizierten Einträgen. 

Die Datenanalyse orientiert sich an den für die Patientenakten genutzten Codiersystemen und gegebenenfalls einer kurzen textlichen Beschreibung von Besonderheiten. Umfang und Art der Daten sind im Klinikum standardisiert und erfolgen nach SOP Patientendaten/Klink.

Die Datenanalyse erfolgt im [Code](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/ETL.ipynb) und wird als projektbezogene Information behandelt und abgelegt.

C. Maßnahmen zur Qualitätssicherung

Die Daten werden nach den allgemeinen Standards der Forschungseinrichtung anhand von [Metadaten](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Metadata-file), wie [unten](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenmanagementplan-(DMP)--METAHEART#33-datendokumentation-und-metadaten-erstellen) aufgeführt, beschrieben und die eindeutige Zuordnung durch einen Identifikationscode in Form einer [DOI](https://de.wikipedia.org/wiki/Digital_Object_Identifier) sichergestellt. Die Metadaten werden unter Berücksichtigung des [Standards METS](http://www.loc.gov/standards/mets/) erstellt, mit weiteren fachspezifischen Metadatenstandards beschrieben in [Eurostats](https://ec.europa.eu/eurostat/cros/content/data-and-metadata-exchange-standards_en). Die in tabellarischer Form angegebenen Daten sind für alle Patienten vom Klinkbetreiber zur Verfügung gestellt worden und vollständig. Die Dokumentation der Metadaten ist unter der Tabelle [2022_01_Metadata_Study_MetaHeart](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Dokumentation/Metadata_MetaHeart_Study_2023_V1.pdf) der Gesamtdokumentation beigefügt. Die Vollständigkeit der Metadaten wird als qualitätsbestimmendes Merkmal angesehen.

Eine sehr hohe Datenqualität wird als gesichert angesehen, da die Erhebung der Daten auf den standardisierten Prozessen der Patientendatenaufnahme und -speicherung beruht. Die Anwendung von SOPs durch geschultes Fachpersonal garantieren Korrektheit, Konsistenz, Aktualität, Relevanz und Eindeutigkeit der Daten. Fehlende Einträge oder Ausreißer (sehr hohe oder sehr niedrige Werte) wurden nicht identifiziert und die Datensätze waren vollständig. Ein Screening zur Identifizierung von doppelten Dateneinträgen wird durchgeführt und Redundanzen entfernt.

### 3.2 Datenspeicherung und Datenzugriff

A. Datenorganisation inklusive Versionierung

Die Daten sind in einer festgelegten Ordnerstruktur abgelegt und Datenstruktur als auch Ablagesystem sind an die Daten angepasst und dokumentiert. Die zu verwendenden Daten sind in Tabellen als SQL-Datenbank angelegt. Die vorliegenen Quelldaten wurden reduziert, so dass lediglich die Daten bzw. Tabellen angelegt werden, die auch in der Analyse verwendet werden. 
Die Gesamtheit der Daten werden als unbearbeitete Daten auf dem Server des Rechenzentrums der Universität HD gespeichert und sind für die Projektdauer den Projektmitarbeitern zur Verfügung, die über Zugangskontrollen mit persönlicher Kennung als Hochschulmitarbeiter als auch in einer zweiten Kennung einer zugewiesenen PassID mit Passwort Zugang zu den Originaldaten ermöglicht. Damit ist Zugang auch mit der Universitätszugehörigkeit verbunden und erlaubt nach dem Ausscheiden aus der Institution oder dem Projekt keinen Datenzugriff mehr. 

Die Daten werden im `.csv` Format abgelegt, deren Erhebung und Beschreibung unter [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Quelldatendokumentation) zugänglich ist.

B. Datenerhaltung 

Die Daten werden durch den institutionellen Speicherservice verwaltet, die Übergabe an das interne Datenverwaltungssystem im Informationssystem der studienleitenden Institution Universität Heidelberg (HD-Box) erfolgt jeweils nach Abschluss eines Vorgangs. Hierbei werden Metadaten, Quelldateien und auch neue Analysedaten regelmäßig wöchentlich synchronisiert. Nächtliche Backups auf Servern der Universität dienen der Datensicherung und erfolgen nach Mindeststandards mit wenigstens 2 Kopien der Backups je Zeitperiode, um Datenverlust zu vermeiden. Datensätze die nach der Datenschutzgrundverordnung (DSGVO) sensible Daten enthalten werden gesondert hinsichltich des Zugangs mit Access-Codes geschützt nach Speicherung durch das DIZ und können nur von den Projektmitarbeitern abgerufen werden (siehe auch Zugriffssicherheit). 
Mit Hilfe der Versionskontrolle durch timestamped Log-Protokolle werden dazugehörige Datensätze und verarbeitete Daten sowie Metadaten dokumentiert und gespeichert. 

C. Zugriffssicherheit

Die Zugriffsrechte auf die Rohdaten sowie auf die Ergebnisse sind klar definiert und durch Zugangscodes implementiert. Wobei hier die pseudononymisierten Daten nur einer einfachen Zugangsberechtigung der Mitarbeiter des Projekts bedürfen und allgemein für alle zugänglich sind, da es sich nicht um sensible Daten handelt. Der allgemeine, durch die Universität gewährte, Zugang zu den Daten des Rechenzentrums wird durch die Zugangsdaten der einzelnen Personen geregelt und dokumentiert. 
Rohdaten und projektbezogene Metadaten werden, wie oben beschrieben, in enkrypteter Form und auf speziellen Servern des DIZ gespeichert, auf die nur Projektleiter und wissenschaftlicher Projektmitarbeiter Zugriff haben, welcher durch einen zweiten Zugangscode geschützt ist. Die Daten sind im Sinne der DSGVO sensibel, weil sie personenbezogene Daten, Gesundheitsdaten und Angaben zur Ethnie der Patienten enthalten. Im Vorfeld wird vor der Analyse daher eine Pseudonomysierung durchgeführt, und deren Code auf dem Server mit den Rohdaten gespeichert. Zugang zum Verschlüsselunngscode und den Rohdaten unterliegen somit besonderem Schutz und erschwertem Zugriff. Eine zeitperiodische Abschaltung der Verbindung zum zentralen Server nach 5 min bei geringer oder keiner Aktivität verhindert den unauthorisierten Zugriff durch Dritte auch bei fehlerhafter Bedienung bzw. fahrlässigem Verhalten.
In einem Logging-Verfahren bzw. durch Versionskontrolle werden jegliche Transaktionen der Daten dokumentiert und deren Ursache kann in der Regel identifiziert werden, sowie die Person die den Datenzugriff angefordert hat.
Die angewendeten Prozeduren entsprechen den Schutzvorkehrungen der universitären Einrichtungen und detaillierte Informationen wurden vom Sicherheitsbeauftragten der IT-Abteilung im Vorfeld zur Verfügung gestellt. Die Möglichkeiten und notwendigen Schutzmaßnahmen sind in Zusammenarbeit mit der IT-Abteilung angelegt und umgesetzt worden. 
Die Schutzmaßnahmen sind umgesetzt durch die üblichen Verfahren, einschließlich Passwortschutz, Firewall und Zeitintervallverbindungsabschaltung. Lagerung von Pseudononymisierungcodes der Patientendaten werden von der Klinik auf Servern des Rechenzentrums ermöglicht und sind daher bereits in die Planung der Studie unter Berücksichtigung der Regularieren zum Datenschutz eingeflossen. 

### 3.3 [Datendokumentation](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Quelldatendokumentation) und [Metadaten](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Metadata-file) erstellen

Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für alle verwendeten Datensätze, die Parameter bei der Datenextraktion und Datentransformationen, sowie der Ergebnisse werden zusammengestellt. Die Gesamtheit aller Dokumente ist die vollständige Dokumentation des Projekts MetaHeart. Fachübergreifende Metadaten beinhalten mindestens die, welche als [Dublin Core](https://de.wikipedia.org/wiki/Dublin_Core) bezeichnet werden, zudem sind [fachspezifische Metadaten](https://www.ghga.de/news/detail/release-of-version-070-of-the-ghga-metadata-model) in Anlehnung an die Ansätze im [GHGA](https://www.ghga.de/) zur Verwendung in biomedizinischen Forschungsansätzen eingeschlossen.
Die Auflistung der Metadaten spiegelt die Struktur wieder und erlaubt das Projekt als Ganzes nachzuvollziehen und Informationen zu erhalten die ebenfalls die Reproduzierbarkeit der Analyse ermöglichen. Des Weiteren sind das Daten über die Zusammenarbeit und die Mitwirkung der einzelnen Projektmitarbeiter und ermöglicht die direkte Ansprache bei Fragen oder Kommentaren auch von Außenstehenden.

Die Dokumentation der Parameter und Informationen in den Metadaten beinhaltet eine 
* Beschreibung des Projekts in Form einer Faktensammlung (Namen, Daten und auch die Definitionen für Bezeichungen und Standards)
* eine Liste der verarbeiteten Daten und deren Metadaten
* Auflistung der Methoden, Software, Versionen und weitere Informationen 
* Zusammenstellung der Informationen zur Analyse 
* Aufstellung der Ergebnisse und der dazugehörigen Daten zu deren Generierung und Dokumentation

Die beschriebenen Metadaten werden ebenfalls in einem XML Schema zur Verfügung gestellt [Metadate_MetaHeart_Study_2023_V1](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Dokumentation/Metadata_MetaHeart_Study_2023_V1.xml).

Die Metadaten werden regelmäßig auf den neuesten Stand gebracht, wobei dies entweder im Rahmen des Backups (siehe Langzeitarchivierung unter [3.4](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenmanagementplan-(DMP)--METAHEART#34-data-sharing)) zur Langzeitspeicherung geschieht oder, wenn neue oder veränderte Metadaten zur Verfügung stehen. Ebenso geschieht es, wenn weitere Dokumente durch Dritte entstehen, die sich auf die Studie oder die hierfür verwendeten Daten beziehen. 

Neben der Bereitstellung als [PDF](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Dokumentation/Metadata_MetaHeart_Study_2023_V1.pdf), werden die Metadaten in XML Format bereitgestellt:
[Metadate_MetaHeart_Study_2023_V1](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Dokumentation/Metadata_MetaHeart_Study_2023_V1.pdf)

### 3.4 Data Sharing

A. Bedingungen der Zugänglichkeit der Daten durch Dritte

Die Institutionen, die an der Erstellung der Studie und deren Auswertung beteiligt sind, befürworten generell eine OpenScience Policy und damit auch eine OpenData Policy. Im Klinikum ist der Umgang mit Patientendaten aus Datenschutzgründen reglementiert und erst nach Pseudononymisierung werden Zugriffsrechte auch Außenstehenden gewährt. In diesem Fall werden die verwendeten Daten nach Abschluss der Arbeit in pseudononymisierter Form in einem öffentlichen Repositorium gelagert und können von dort ohne weitere Restriktionen weiter genutzt werden.
Wie bereits in [Abschnitt 3.1](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenmanagementplan-(DMP)--METAHEART#31--datenerhebung-und--prozessierung) erwähnt, dürfen die Daten, wie in der [Creative Commons Lizenz 4.0](https://creativecommons.org/)
![image](https://user-images.githubusercontent.com/122311423/223393555-ebcd489e-ca28-4222-bbac-fa6629f015e3.png) geregelt, genutzt werden, während
die Nutzungsrechte der Codes über die [MIT License](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/LICENSE) definiert sind.
Zur Vorbereitung einer Langzeitarchivierung und regelmäßiger Vervollständigung der Folgeforschung werden Identifizierungscodes für die zum Projekt gehörigen Dokumente erstellt. Diese sogenannten [doi](https://de.wikipedia.org/wiki/Digital_Object_Identifier) werden durch die europäische Organisation [mEDRA](https://www.medra.org/en/index.htm) nach [ISO 26324](https://www.iso.org/standard/81599.html) erstellt und sind dann Teil der Dokumentation.
Die Verfügbarkeit der peusononymisierten Daten und der Informationen über die einzelnen Schritte der Analyse und deren Ergebnisse wird sichergestellt durch die Speicherung in dem öffentlich zugänglichen Repositorium [Dyard](https://datadryad.org/stash) unter dem Namen DMA2023TeamC. Die Daten werden damit, unter Geltung der genannten Lizenzen, zur Sekundärnutzung freigegeben. 

B. Langzeitarchivierung

In Übereinstimmung mit den Regularien der meisten europäischen Förderorganisationen, werden Forschungsdaten auch in diesem Fall für mindestens 10 Jahre aufbewahrt und durch mehrfache Speicherung langfristig gesichert. Das Rechenzentrum der Universität übernimmt diese Aufgabe für deren Angehörige, so dass nach Abschluss der Arbeit die Daten in pseudononymisierter Form an das Rechenzentrum zur Langzeitlagerung in die Datenbank aufgenommen werden. Der Erhalt der Lesbarkeit und Nutzbarkeit über den gesamten Lagerzeitraum von 10 Jahren wird von der Universität übernommen, die sich in diesem Falle auch als Besitzer der Daten sieht. Die Universität unterhält gegenwärtig das HD-DMS_2023, allerdings ist festgelegt, dass die Datenbestände migrieren, wenn neue Speichermedien oder -formate im Laufe der Mindestaufbewahrungszeit genutzt werden. 
Aufgrund der relativ geringen Datenmengen, die zu erwarten sind, wird davon ausgegangen, dass das Gesamtdatenvolumen, das im Projekt entsteht, nicht größer als 200 GB ist. Die interne Struktur der Daten und deren Ablage bleibt auch nach Beendigung des Projektes beibehalten, wie unter [3.3.](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenmanagementplan-(DMP)--METAHEART#33-datendokumentation-und-metadaten-erstellen) beschrieben. Insgesamt wird die gesamte Dokumentation des Projekts gesondert abgelegt und steht jederzeit zur Überprüfung oder Nachnutzung zur Verfügung. Veröffentlichungen und frei zugängliche Datensätze sind auch Teil der Langzeitarchivierung und geänderte Metadaten, Veröffentlichungen und daraus resultierende veränderte Datensätze werden regelmäßig abgefragt und zu den bestehenden Daten hinzugefügt.  

C. Datenschutz-Folgeabschätzung

In der [Datenschutz-Folgeabschätzung](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenschutzfolgeabschätzung) sind die relevanten Daten der Studie hinsichtlich der Bedeutung für den Datenschutz aufgeführt. In der Analyse wurde festgestellt, dass die ergriffenen Maßnahmen ausreichend sind, um von einem sehr geringen Risiko für die Probanden auszugehen. Es bestehen in keiner Weise gesundheitliche Risiken und gesellschaftliche Risiken sind minimiert. 



