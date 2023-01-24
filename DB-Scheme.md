## [Table _conditions_](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/conditions.csv) 
| Idx | Field Name | Data Type |
|---|---|---|
|  | <a name='public.conditions_START'>START</a>| DATE  |
|  | <a name='public.conditions_STOP'>STOP</a>| DATE  |
| 🔎 ⬈ | <a name='public.conditions_PATIENT'>PATIENT</a>| VARCHAR  |
|  | <a name='public.conditions_ENCOUNTER'>ENCOUNTER</a>| VARCHAR  |
|  | <a name='public.conditions_CODE'>CODE</a>| VARCHAR  |
| 🔎 | <a name='public.conditions_DESCRIPTION'>DESCRIPTION</a>| VARCHAR  |
| Indexes |
| 🔎  | index&#95;conditions || ON PATIENT&#44; DESCRIPTION|
| Foreign Keys |
|  | fk_conditions | ( PATIENT ) ref [public&#46;patients](#patients) (Id) |


## [Table _patients_](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Quelldaten/patients.csv) 
| Idx | Field Name | Data Type |
|---|---|---|
| *🔑 ⬋ | <a name='public.patients_Id'>Id</a>| VARCHAR  |
|  | <a name='public.patients_BIRTHDATE'>BIRTHDATE</a>| DATE  |
|  | <a name='public.patients_DEATHDATE'>DEATHDATE</a>| DATE  |
|  | <a name='public.patients_SSN'>SSN</a>| VARCHAR  |
|  | <a name='public.patients_DRIVERS'>DRIVERS</a>| VARCHAR  |
|  | <a name='public.patients_PASSPORT'>PASSPORT</a>| VARCHAR  |
|  | <a name='public.patients_PREFIX'>PREFIX</a>| VARCHAR  |
|  | <a name='public.patients_FIRST'>FIRST</a>| VARCHAR  |
|  | <a name='public.patients_LAST'>LAST</a>| VARCHAR  |
|  | <a name='public.patients_SUFFIX'>SUFFIX</a>| VARCHAR  |
|  | <a name='public.patients_MAIDEN'>MAIDEN</a>| VARCHAR  |
|  | <a name='public.patients_MARITAL'>MARITAL</a>| VARCHAR  |
| 🔎 | <a name='public.patients_RACE'>RACE</a>| VARCHAR  |
| 🔎 | <a name='public.patients_ETHNICITY'>ETHNICITY</a>| VARCHAR  |
| 🔎 | <a name='public.patients_GENDER'>GENDER</a>| VARCHAR  |
|  | <a name='public.patients_BIRTHPLACE'>BIRTHPLACE</a>| VARCHAR  |
|  | <a name='public.patients_ADDRESS'>ADDRESS</a>| VARCHAR  |
|  | <a name='public.patients_CITY'>CITY</a>| VARCHAR  |
|  | <a name='public.patients_STATE'>STATE</a>| VARCHAR  |
|  | <a name='public.patients_COUNTY'>COUNTY</a>| VARCHAR  |
|  | <a name='public.patients_ZIP'>ZIP</a>| VARCHAR  |
|  | <a name='public.patients_LAT'>LAT</a>| VARCHAR  |
|  | <a name='public.patients_LON'>LON</a>| VARCHAR  |
|  | <a name='public.patients_HEALTHCARE_EXPENSES'>HEALTHCARE&#95;EXPENSES</a>| INTEGER  |
|  | <a name='public.patients_HEALTHCARE_COVERAGE'>HEALTHCARE&#95;COVERAGE</a>| INTEGER  |
| Indexes |
| 🔑 | pk&#95;patients || ON Id|
| 🔎  | index&#95;patients || ON RACE&#44; ETHNICITY&#44; GENDER|

## Overview

![](https://github.com/Fuenfgeld/DMA2023TeamC/blob/main/Datenbank/DBscheme_light.png)
