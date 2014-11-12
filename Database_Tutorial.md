### Gestione connessione

// Connessione a Microsoft SQL Server
	QConnectionConfig connectionConfig =QDatabaseCoreFactory.eINSTANCE.createConnectionConfig();
	connectionConfig.setPluginName("MSSQL");		
	connectionConfig.setDatabaseName("*LOCAL");
	connectionConfig.setDriver("net.sourceforge.jtds.jdbc.Driver");
	connectionConfig.setUrl("jdbc:jtds:sqlserver://ASUP-DB1/ASUP_0.5.0");
	connectionConfig.setUser("ASUP");
	connectionConfig.setPassword(null);
	connectionConfig.setUseCatalog(false);

	QConnection connection = connectionManager.getDatabaseConnection(connectionConfig);	

### Accesso ai dati

	java.sql.PreparedStatement statement = connection.prepareStatement("SELECT * FROM MYTAB");

### Manipolazione strutture

### Conversione dialetti