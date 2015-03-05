# IBM Power8 Linux Edition

## Linux distribution
- [x] Fedora
- [x] Debian
- [x] RedHat
- [x] Suse
- [ ] Gentoo
- [ ] FreeBSD
- [ ] Mint
- [ ] Lindows

## Database DB2
* Avviare il servizio DB2 su Linux se è bloccato:

Collegarsi con un utente con privilegi sufficienti (es. db2inst1) e digitare:

`db2 start database manager`

* Esempio comando per creazione DB:

`CREATE DATABASE ASUP_053 USING CODESET ISO-8859-1 TERRITORY IT PAGESIZE 32 K`

Si noti che la dimensione minima delle pagine deve essere 8 K per garantire la creazione di tabelle con grande lunghezza record. Si veda ad esempio:
http://www.ibm.com/developerworks/data/library/techarticle/0212wieser/

Per ottimizzare l'utilizzo dello spazio disco è anche possibile usare due TableSpace con pagine di dimensioni diverse:

`CREATE DATABASE ASUP_053 USING CODESET ISO-8859-1 TERRITORY IT`

`CREATE BUFFERPOOL BP3 SIZE 2000 PAGESIZE 8K`

`CREATE TABLESPACE USERSPACE3 PAGESIZE 8K MANAGED BY SYSTEM ('/home/db2inst1/db2inst1/NODE0000/ASUP_053/T3/C3.LRG') BUFFERPOOL BP3`

* Comandi per aumentare dimensione file log transazioni

Nel caso si debbano inserire/cancellare molte informazioni in una sola transazione, occorre modificare i parametri relativi a numero e dimensione dei file di log (altrimenti è possibile generare l'errore: `SQL0964C
Il file di log transazioni per il database è pieno`

`UPDATE DATABASE CONFIGURATION FOR db_name USING LOGFILSIZ 1024`

`UPDATE DATABASE CONFIGURATION FOR db_name USING LOGPRIMARY 20`

`UPDATE DATABASE CONFIGURATION FOR db_name USING LOGSECOND 236`


* Esempio comando per attribuzione permessi amministativi ad un utente

`GRANT DBADM, CREATETAB, BINDADD, CONNECT, CREATE_NOT_FENCED, IMPLICIT_SCHEMA, LOAD ON DATABASE TO USER ASUP`

* Script di utilità

Si veda:

https://github.com/asupdev/asup/tree/master/ZScripts/db2

#### Compatibilita' distros con DB2
- [x] Fedora
- [ ] Debian
- [x] RedHat
- [x] Suse
 
#### Endianness
- [x] Big-endian
- [ ] Little-endian

#### Clonare una macchina virtuale
Collegarsi con SSH alla console KVM (medesimi indirizzo/utente/password usati per Kimchi) e digitare

`./asupclone  nomeMacchinaOrigine nomeNuovaMacchina nuovo.indirizzo.ip`

Quindi avviare la nuova macchina con
`virsh start nomeNuovaMacchina `