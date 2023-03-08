## Datenmanagement und -verarbeitung

### Datenlebenzyklus von Forschungsdaten

Forschungsdaten und Gesundheitsdaten stehen schon immer im Zentrum naturwissenschaftlicher Forschung und medizinischer Studien. Mit dem Beginn des digitalen Zeitalters sind diese Daten nicht nur einfacher zu generieren und einheitlicher zu erheben, sondern erlauben auch eine Langzeitspeicherung und Zugriff weltweit, sodass Forschungsergebnisse überprüft, erweitert oder verworfen werden können, indem Dritte zugreifen und re-analysieren. Generell ist ein komplexes System entstanden, in dem digitale und weitere Forschungsdaten aufgezeichnet und aufbewahrt werden. Zudem gibt es seit Langem Bestrebungen, für die weltweite Forschungsgemeinschaft die Daten zugänglich und nutzbar zu machen. 

[Datenlebenszyklus](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Dokumentation/2023_01_17_Datalife_AC_V2.pptx)

<img width="852" alt="image" src="https://user-images.githubusercontent.com/122311423/215530614-81f0ad51-7a0a-4603-95a6-90986089c653.png">

### FAIR-Prinzipien und Standards in Forschungsdatensätzen

In der letzten Decade gab es in Europa große Anstrengungen Forschungs- und Entwicklungsdaten nutzbar zu machen, jenseits der eigentlichen Verwendungszwecke. Dieser Ansatz wurde für angewandte als auch für Grundlagenforschung weiterentwickelt und ist im Prozess der Entwicklung von Standards und einheitlicher Terminologie. Dass der Prozess noch lange nicht abgeschlossen ist, wird deutlich anhand der Forderungen, Daten zur Nachnutzung verfügbar zu machen und so Wirtschaft, als auch Wissenschaft, zu fördern. Oft sind auch  die Grundbedingungen, wie in den FAIR-Prinzipien verankert, häufig noch nicht erfüllt. Gegenwärtig nehmen Forschende diese Entwicklung verstärkt wahr, da inzwischen Forschungsförderung und Berichtswesen auf diesen FAIR-Prinzipien bestehen und so zu einer Auseinandersetzung damit zwingen. Ungeachtet der Verbreitung und Nutzung werden in diesem Projekt diese Kriterien erfüllt. 
Unsere Datensätze sind **"FINDABLE"** da wir eine umfangreiche Beschreibung der Daten durch Metadaten durchgeführt haben, so dass Suchbegriffe aus dem technischen, administrativen, operativen, strukturellen oder auch prozessionellen Metadaten verfügbar sind und so eine sehr gute Beschreibung des MetaHeart-Projektes vorliegt. Des Weiteren sind sie **"ACCESSIBLE"** durch die Einspeisung der Daten in öffentlich zugängliche Repositorien, aus denen die Daten geladen und wiederverwendet werden können. Die vorhergegangen Anoymisierungs-/Pseudonymisierungsschritte sorgen für das Einhalten der Patientendatenschutzverordnung und somit dem gesicherten Schutz der Patientendaten insgesamt. Im Bereich der **"INTEROPERABILITY"** ist das Datenverarbeitungskonzept, wie es für diese Studie genutzt wurde, ebenfalls gegeben, da ausschließlich Dokumentenformate verwendet werden, die allgemein lesbar sind und weder gesonderte Software noch Konvertierung notwendig machen. Diese Standarddateiformate sind, wie im [Datenmanagementplan](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Datenmanagementplan-(DMP)--METAHEART,) beschrieben in Übereinstimmung mit gängigen Applikationen und Schnittstellen. In Fällen von spezifischeren Formaten, wurden die Daten umgewandelt (leicht lesbar als `.csv`, `.xml`,`.pdf` u.a.). 
Die letzte Bedingung, die eine **"REUSABILITY"** fordert, ist ebenfalls gegeben, da die Daten in bereinigter Form und annotiert in öffentlich zugänglichen Repositorien abgelegt werden, von wo aus sie durch Dritte für weitere Analysen als Datengrundlage genutzt werden können. Die Rechte bleiben bei den Erzeugern und werden über eine [Creative Commons Lizenz 4.0](https://creativecommons.org/)
![image](https://user-images.githubusercontent.com/122311423/223393555-ebcd489e-ca28-4222-bbac-fa6629f015e3.png) geregelt und jene an code über eine [MIT-Lizenz](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/LICENSE) geregelt. 

![image](https://user-images.githubusercontent.com/122311423/218304318-ca5b978f-c462-467c-b7c3-45a3386356f2.png)

Schema, das beispielhaft die in den FAIR-Prinzipien beschriebenen Vorgänge zur guten Praxis bei der Datenlagerung und -verarbeitung darstellen. 

### Datenquelle und Qualität

Die im beschriebenen Projekt verwendeten Daten entstammen Datenmanagementsystemen verschiedener Krankenhäuser im Raum Massachusetts (USA). Die Daten wurden im Rahmen von Untersuchungen durch behandelndes Personal aufgenommen und dokumentiert. Die Datendokumentation erfolgte nach Prozessen, die für Krankenhäuser vorgeschrieben sind. Die in SOPs (**S**tandard **O**peration **P**rocedures) beschriebenen Vorgänge sind bindend für alle Angestellten, die Patientendaten aufnehmen und dokumentieren. Daher sind alle Daten in standardisierter Form erfasst und vollständig. Die Qualität der Daten ist somit sehr hoch und bedarf keiner weiteren Bereinigung oder Überprüfung. Die Daten wurden von den Patienten zur Verfügung gestellt und diese haben in einer schriftlichen Einwilligungserklärung zugestimmt, sodass die Daten in anonymisierter Form für die Studie verwendet werden dürfen.
Die Quelldaten wurden im zentralen Rechenzentrum der Krankenhäuser für die Forschenden der Studie freigegeben, der Zugang zu den Daten und deren Verwendung ist entsprechend der Einwilligungserklärung in nicht anoymisierter Form lediglich für diese Studie erlaubt. Die weitere Verwendung und Speicherung beziehen sich auf prozessierte Daten, die keine Identifikation der Probanden ermöglicht.

### Datenprozessierungsschema

Die Datenverarbeitungsprozesse sind in der folgenden Graphik dargestellt. 
<img width="1848" alt="image" src="https://user-images.githubusercontent.com/122311423/218303959-5bf1f6b8-495c-4921-8be0-cc7a95e666db.png">