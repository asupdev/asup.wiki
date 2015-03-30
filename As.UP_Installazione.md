### Ambiente demo
// TODO

### Ambiente di sviluppo base

L'ambiente di sviluppo As.UP e' basato su Eclipse 4.4 (Luna), si consiglia di partire dal package [Eclipse Modeling Tools](https://www.eclipse.org/downloads/packages/eclipse-modeling-tools/lunasr2) ed aggiungere ai repository p2 le seguenti estensioni:

* [SVN Integration] (http://download.eclipse.org/technology/subversive/2.0/update-site)

A partire dall'ambiente base è poi possibile attivare gli specifici ambienti di sviluppo (plugin e core) secondo le istruzioni presentate nei punti seguenti.

##### Ambiente per sviluppo applicativo
// TODO

##### Ambiente per sviluppo plugin

E' l'ambiente di sviluppo As.UP di alto livello, dedicato allo sviluppo dei plugin. Per settare questo ambiente, partire dall'ambiente di sviluppo base ed aggiungere le seguenti estensioni ai repository p2:

* [As.UP framework](http://asupdev.github.io/asup/p2/)

##### Ambiente per sviluppo core

E' l'ambiente di sviluppo As.UP a basso livello, che da accesso a tutto il progetto. Per settare questo ambiente, partire dall'ambiente di sviluppo base ed aggiugere le seguenti estensioni ai repository p2:

* [DTP 1.12] (http://download.eclipse.org/datatools/updates/1.12)
* [ECF 3.9.2] (http://download.eclipse.org/rt/ecf/3.9.2/site.p2)
* [AJDT 4.3] (http://download.eclipse.org/tools/ajdt/43/update)
* [CDO Updates] (http://download.eclipse.org/modeling/emf/cdo/updates/integration)
* [Net4J Updates] (http://www.elver.org/eclipse/2.1.0/update)

### Repository sorgenti

* [Framework] (https://github.com/asupdev/asup.git)

Include tutti i sorgenti del framework, inviare una mail a asupdev@gmail.com per partecipare allo sviluppo

* [Sme.UP Plugin] (https://gilberto.smea.it/asup/svn/)

Include i sorgenti per le estensioni Sme.UP, inviare una mail a sviluppo@smeup.com per ottenere le credenziali di accesso

* [Sme.UP ERP] (https://gilberto.smea.it/smeup-erp/svn)

Include i sorgenti delle librerie Sme.UP ERP convertite, inviare una mail a sviluppo@smeup.com per ottenere le credenziali di accesso
