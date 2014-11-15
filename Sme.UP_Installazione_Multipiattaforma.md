#### Installazione

* Collegarsi alla [console](As.UP_Console) con il profilo utente QASUP

* Ricevere la libreria P_MULT 

    RCVXMI LIB(P_MULT)

* Eseguire il restore della libreria P_MULT 

     RSTXMI OBJ(P_MULT/*ALL)

* Ricevere le librerie del sistema informativo

     RUNMBR FILE(P_MULT/MUSRC) MBR(RECEIVE)

* Restorare le librerie del sistema informativo

     RUNMBR FILE(P_MULT/MUSRC) MBR(RESTORE)

* Compilare le librerie del sistema informativo

     RUNMBR FILE(P_MULT/MUSRC) MBR(COMPILE)