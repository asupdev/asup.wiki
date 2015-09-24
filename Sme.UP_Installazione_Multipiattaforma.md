#### Installazione

### Requisiti

## Tabella Host
asup-as1 127.0.0.1

asup-db1 127.0.0.1

asup-co1 127.0.01


modificare gli indirizzi 127.0.0.1 secondo le necessita'


## Database
ASUP053

Sono attualmente supportati i database UDB DB2 e SQL Server

## Installazione ambiente

##### Metodo 1

* Collegarsi alla [console](As.UP_Console) con il profilo utente QASUP

* Eseguire il comando di installazione
     CALL PGM(QSYS/MUAPIUT07)
* Eseguire il comando per ricezione database
     CALL PGM(QSYS/MUAPIUT10)

##### Metodo 2

* Collegarsi alla [console](As.UP_Console) con il profilo utente QASUP

* Ricevere la libreria P_MULT 

    RCVXMI OBJ(P_MULT/*ALL)

* Eseguire il restore della libreria P_MULT 

     RSTXMI OBJTYPE(\*MSGF) OBJ(P_MULT/*ALL)

     RSTXMI OBJ(P_MULT/*ALL) REPLACE(N)

* Ricevere le librerie del sistema informativo

     RUNMBR FILE(P_MULT/SCP_ASUP) MBR(RECEIVE)

* Restorare le librerie del sistema informativo

     RUNMBR FILE(P_MULT/SCP_ASUP) MBR(RESTORE)

* Compilare le librerie del sistema informativo

     RUNMBR FILE(P_MULT/SCP_ASUP) MBR(COMPILE)

* Restore del database

     RCVDTB LIB(LIBRERIA) TBL(\*ALL) REPLACE(\*YES)