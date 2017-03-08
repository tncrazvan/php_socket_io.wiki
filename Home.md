# Guida all'installazione
In questa sezione cercherò di spiegare il più chiaro possibile come installare l'ambiente Php zts (v7.0) e come aggiungere i diversi driver necessari al nostro progetto.<br />
**NOTA**: Questa guida è intesa per gli utenti unix (nello specifico è stata testata su Ubuntu 16.04 (Xenial).
***

### Passo 1/3 (Installazione)
_Scaricamento Php7.0-zts (Zend Thread Sage) e compilazione dai file di sorgente._
* Aggiungere la repository php-zts <br />
 `sudo apt-get install -y add-apt-repository ppa:ondrej/php-zts`
* Aggiornare le repo<br />
  `sudo apt-get update`
* Installare php7.0-zts<br />
 `sudo apt-get install php7.0-zts php7.0-zts-dev`

Installazione terminata. A questo punto php è pronto per l'utilizzo.

### Passo 2/3 (PThreads.so)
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

### Passo 3/3 (Configurazione)
* Mi assicuro che la directory di configurazione esista<br />
`sudo mkdir -p /etc/php/7.0-zts/conf.d/`
* Creare ed editare il file /etc/php/7.0-zts/conf.d/pthreads.ini, specificando quindi l'estensione da abilitare:<br />
`extension=pthreads.so`
* Navigare nella directory di configurazione nel client php<br />
`cd /etc/php/7.0-zts/cli/conf.d`
* Creare un link simbolico al file di configurazione precedentemente modificato
`ln -s ../../conf.d/pthreads.ini`

#FINE