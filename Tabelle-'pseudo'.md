Es wurde eine neue Tabelle erstellt mit Patienten-IDs und zufälligen Strings, die als pseudonymisierte IDs dienen. Jeder ID wird ein einmaliges zufälliges String zugeschrieben, um später die originalen IDs entziffern zu können. In der späteren Analyse werden nur die pseudonymisierten IDs benutzt.



-- | Field Name | Data Type | Beschreibung | Quelldatenbank | Quelltabelle | Quellspalte
-- | -- | -- | -- | -- | -- | --
  | Id | STRING | Die originale ID des Patienten | [teamc_db.db](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/teamc_db.db) | [patients](https://github.com/Fuenfgeld/DMA2023TeamC/wiki/Tabelle-'patients') | Id
  | new_Id | STRING | Zuffälliger String, die neue ID des Patienten. | keine | keine | keine
