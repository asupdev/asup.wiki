### Gestione connessione

	QConnectionConfig connectionConfig = QDatabaseCoreFactory.eINSTANCE.createConnectionConfig();
	connectionConfig.setPluginName("DB2");		
	connectionConfig.setDatabaseName("*LOCAL");
	connectionConfig.setDriver("net.sourceforge.jtds.jdbc.Driver");
	connectionConfig.setUrl("jdbc:jtds:sqlserver://ASUP-DB1/ASUP_0.5.0");
	connectionConfig.setUser("ASUP");
	connectionConfig.setPassword(null);
	connectionConfig.setUseCatalog(false);

	QConnection connection = connectionManager.getDatabaseConnection(connectionConfig);	