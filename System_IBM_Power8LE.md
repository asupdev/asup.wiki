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
* Nomenclatura database ASUP_VRM (Es: ASUP_051 - As.UP Version 0 Release 5 Modify 1)
* Esempio comando per creazione DB:

`CREATE DATABASE ASUP050 USING CODESET UTF-8 TERRITORY IT PAGESIZE 32 K`

Si noti che la dimensione minima delle pagine deve essere 8 K per garantire la creazione di tabelle con grande lunghezza record. Si veda ad esempio:
http://www.ibm.com/developerworks/data/library/techarticle/0212wieser/

Per ottimizzare l'utilizzo dello spazio disco è anche possibile usare due TableSpace con pagine di dimensioni diverse:

`CREATE DATABASE ASUP050 USING CODESET UTF-8 TERRITORY IT`

`CREATE BUFFERPOOL BP3 SIZE 2000 PAGESIZE 8K`

`CREATE TABLESPACE USERSPACE3 PAGESIZE 8K MANAGED BY SYSTEM ('/home/db2inst1/db2inst1/NODE0000/ASUP050/T3/C3.LRG') BUFFERPOOL BP3`

* Esempio comando per attribuzione permessi amministativi ad un utente

`GRANT DBADM, CREATETAB, BINDADD, CONNECT, CREATE_NOT_FENCED, IMPLICIT_SCHEMA, LOAD ON DATABASE TO USER ASUP`

#### Compatibilita' distros con DB2
- [x] Fedora
- [ ] Debian
- [ ] RedHat
- [ ] Suse
 
#### Endianness
- [x] Big-endian
- [ ] Little-endian

#### Clonare una macchina virtuale
Collegarsi con SSH alla console KVM (medesimi indirizzo/utente/password usati per Kimchi) e digitare

`./asupclone  nomeMacchinaOrigine nomeNuovaMacchina nuovo.indirizzo.ip`

Quindi avviare la nuova macchina con
`virsh start nomeNuovaMacchina `