# Guida all'installazione
In questa sezione cercherò di spiegare il più chiaro possibile come installare l'ambiente Php zts (v7.0) e come aggiungere i diversi driver necessari al nostro progetto.<br />
**NOTA**: Questa guida è intesa per gli utenti unix (nello specifico è stata testata su Ubuntu 16.04 (Xenial)).
***

### Passo 1/5 (Installazione Php-zts)
_Scaricamento Php7.0-zts (Zend Thread Safe) e compilazione dai file di sorgente._
* Scaricare il pacchetto base en_US utf-8<br />
`sudo apt-get install -y language-pack-en-base`
* `sudo locale-gen en_US.UTF-8`<br />
  `sudo dpkg-reconfigure locales`<br />
  `LC_ALL=en_US.UTF-8`<br />
* Aggiungere la repository php-zts <br />
 `sudo add-apt-repository ppa:ondrej/php-zts`
* Aggiornare le repo<br />
  `sudo apt-get update`
* Installare php7.0-zts<br />
 `sudo apt-get install php7.0-zts php7.0-zts-dev`

Installazione terminata. A questo punto php è pronto per l'utilizzo.

### Passo 2/5 (PThreads.so)
_Compilazione da file sorgete dell'estensione pthreads di php_

* Installare git (se non lo si ha già installato)<br />
`sudo apt-get isntall git`

* Clonare la repo remota di pthreads<br />
`git clone https://github.com/krakjoe/pthreads.git`
* `cd pthreads`
* Qui ci serve il pacchetto php7.0-zts-dev (che abbiamo installato sopra)<br />
`phpize`
* `./configure`
* Compilazione dello shared object (.so)<br />
`make -j8`
* Installazione <br />
`sudo make install`

A questo punto abbiamo ottenuto quello che ci serviva: **pthreads.so**.
Non siamo ancora pronti per utilizzare i thread paralleli in php. Dobbiamo abilitarli nei file di configurazione.

### Passo 3/5 (Configurazione)
* Mi assicuro che la directory di configurazione esista<br />
`sudo mkdir -p /etc/php/7.0-zts/conf.d/`
* Creare ed editare il file /etc/php/7.0-zts/conf.d/pthreads.ini, specificando quindi l'estensione da abilitare:<br />
`extension=pthreads.so`
* Navigare nella directory di configurazione del client php<br />
`cd /etc/php/7.0-zts/cli/conf.d`
* Creare un link simbolico al file di configurazione precedentemente modificato<br />
`sudo ln -s ../../conf.d/pthreads.ini`

### Passo 4/5 (mysqli)
_Installazione di mysql-server e dell'estensione mysqli per php7.0-zts_<br />
E' importante notare che il nostro ambiente non utilizza un server apache, perciò l'installazione di pacchetti secondari (come LAMPP, XAMPP) non sono necessari, e per questa ragione molte estensioni comuni non sono preinstallate.<br />
Una di queste estensioni è l'estensione **mysql**.
* Installo mysql-server<br />
`sudo apt-get install mysql-server`
* Configurazione sicuro dell'installazione mysql-server<br/>
`mysql_secure_installation`
* Controllo le estensioni diponibili per php7.0-zts<br />
`apt-cache search php7.0-zts*`
* Ci interessano 2 estensioni in particolare: **php7.0-zts-mysql** e **php7.0-zts-odbc**
* Installazione mysql<br />
`sudo apt-get install php7.0-zts-mysql`
* Installazione Open Database Connectivity (odbc)<br />
`sudo apt-get install php7.0-zts-odbc`
### Passo 5/5 (server GlorepSyncIO)
_Procurazione file del server locale in ascolto_
* Navigo sulla directory home dell'utente<br />
`cd ~`
* Mi procuro una copia della repo **php_socket_io**<br />
`git clone https://github.com/tncrazvan/php_socket_io.git`
* Navigo all'interno della repository<br />
`cd ~/php_socket_io`
* Eseguo il dump dei dei database (local e shared)<br />
`mysql < utils/database/dump/local.sql -u root -p`<br />
`mysql < utils/database/dump/shared.sql -u root -p`

# FINE