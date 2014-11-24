### Nomenclatura
* Database ASUP_VRM (Es: ASUP_051 - As.UP Version 0 Release 5 Modify 1)

### Definizione (DDL)

Il modello del database viene classificato in:
* Sorgente -> org.asup.db.core
* Oggetto -> org.eclipse.datatools.modelbase.sql


##### Sorgente
Si riferisce alla parte sorgente del database, funzionale all'esportazione/restore delle strutture  IBMi, fatta eccezione per alcune [limitazioni] (./Database_IBMi_Vincoli)

Non ha obblighi di consistenza, nel caso di errori, i sorgenti risultano semplicemente non compilabili/restorabili

La modellazione pone particolare attenzione alla manutenzione applicativo (utente di sistema/sviluppatore)

La serializzazione XMI puo' a tutti gli effetti essere analoga alle DDS del sistema origine IBMi

##### Oggetto
Si riferisce alla parte di runtime, necessita' quindi di una connessione al database

La classificazione poggia sul progetto [Eclipse DTP] (http://eclipse.org/datatools) modellato secondo lo standard [SQL ANSI 2003] (./docs/SQL2003-standard.pdf)


### Manipolazione (DML)

Al fine di gestire i differenti dialetti SQL..

//TODO


#### Sintassi
Riferimento al package org.asup.db.syntax
