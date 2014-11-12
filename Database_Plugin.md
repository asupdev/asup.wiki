Packages: org.asup.db.core, org.asup.db.syntax

Insieme dei plugin software per interfacciare database di tipo SQL. Implementato tramite JDBC, si occupa di:
* Connettersi a un database 
* Accedere ai metadati e manipolarne le strutture
* Gestire i differenti dialetti per funzioni DDL e DML

Tipicamente porta il nome di un prodotto database o del vendor relativo:
* DB2   IBM DB2
* MSSQL Microsoft SQL Server
* JTDS  Microsoft SQL Server (open)
* MYSQL Oracle MySQL
* IBMi  IBM DB2/400 (AS/400)

Servizi coinvolti:
* org.asup.db.core.QConnectionManager: Gestione connessione al database


* org.asup.db.core.QDatabaseManager: Accesso metadati e manipolazione strutture
* org.asup.db.syntax.QSyntaxBuilder: Gestione sintassi specifiche per funzioni DDL e DML
* org.asup.db.syntax.QQueryParser: Plug-in del circuito [MIMO](Definizione_Circuito_Mimo)
* org.asup.db.syntax.QQueryConverter: Plug-out del circuito [MIMO](Definizione_Circuito_Mimo)


Per il database IBM DB2 avremo ad esempio:
* Plugin: org.asup.db.core.db2, org.asup.db.syntax.db2
* Services: org.asup.db.core.db2.DB2ConnectionFactoryImpl, org.asup.db.syntax.db2.DB2SyntaxBuilderImpl, org.asup.db.syntax.db2.DB2QueryConverterImpl