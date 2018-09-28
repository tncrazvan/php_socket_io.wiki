# Guida all'installazione
In questa sezione cercherò di spiegare come installare ed eseguire il daemon di sincronizzazione.<br />
**NOTA**: Questa guida è intesa per gli utenti unix (nello specifico è stata testata su Ubuntu 16.04 Xenial).
***

### Passo 1/3 (Installazione Php-cli)
* Aggiornare le repository<br />
  `sudo apt-get update`
* Installare php7.0-cli<br />
 `sudo apt-get install php7.0-cli`

Installazione terminata. A questo punto php è pronto per l'utilizzo.

### Passo 2/3 (mysqli)
_Installazione di mysql-server e dell'estensione mysqli per php7.0_<br />
E' importante notare che il nostro ambiente non utilizza un server apache, perciò l'installazione di pacchetti secondari (come LAMPP, XAMPP) non sono necessari, e per questa ragione molte estensioni comuni non sono preinstallate.<br />
Una di queste estensioni è l'estensione **mysql**.
* Installo mysql-server<br />
`sudo apt-get install mysql-server`
* Configurazione sicuro dell'installazione mysql-server<br/>
`mysql_secure_installation`
* Ci interessano 2 estensioni di php in particolare: **php7.0-mysql** e **php7.0-odbc**
* Installazione mysql<br />
`sudo apt-get install php7.0-mysql`
* Installazione Open Database Connectivity (odbc)<br />
`sudo apt-get install php7.0-odbc`

### Passo 3/3 (clonazione del daemon)
* Navigo sulla directory home dell'utente<br />
`cd ~`
* Mi procuro una copia della repo **php_socket_io**<br />
`git clone https://github.com/tncrazvan/php_socket_io.git`
* Navigo all'interno della repository<br />
`cd ~/php_socket_io`
* Eseguo il dump dei database (local e shared)<br />
`mysql < utils/database/dump/local.sql -u root -p`<br />
`mysql < utils/database/dump/shared.sql -u root -p`

# FINE