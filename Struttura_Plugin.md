#### Indirizzo
* URI = asup:/omac/bundleName/className

#### Nomenclatura
Ogni package dovrebbe avere un nome cosi' composito **_org.asup.xx.yyyy.zz_**
* xx = applicazione (2 caratteri)
* yyyy = modulo (>= 4 caratteri)
* zz = tecnologia (opzionale, >=2 caratteri)

Se un package non possiede la tecnologia si intende come plugin modello del framework, tipicamente con le sole caratteristiche:
* definisce un modello
* non esporta oggetti (tipicamente _ASUP-INF/file.xmi_)
* non esporta servizi

#### Struttura
org.asup.xx.yyyy

#### .GenModel

#### Creazione di un product
Il file plugin.xml nel progetto ord.asup.os.core definisce le estensioni a org.eclipse.core.runtime.products che possono essere utilizzate in un .product
