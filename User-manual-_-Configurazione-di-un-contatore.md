Le seguenti variabili sono proprie di ogni istanza di contatore e vanno impostate nei rispettivi file di configurazione (ad es. '_fkounter5/conf/conf_test1.php_' per il contatore identificato con "test1").

### $cnf__userpass (STRINGA)
Memorizza la password per proteggere le statistiche. Tuttavia, per ragioni di sicurezza, non dev'essere inserita in chiaro, ma come risultato della funzione "md5".

Per semplicità, se la password scelta è "admin", possiamo scriverla come segue:

```php 
$cnf__userpass = md5("admin");
```

Per attivarla nella visualizzazione delle statistiche, fare riferimento alla variabile '_$cnf__passwd_protect_'.

### $cnf__start_count (INTERO)
Numero iniziale di conteggio, valido solo in fase di installazione. Normalmente 0.

### $cnf__mtime_unique_accs (INTERO)
Definisce un tempo di visita. E' un intervallo di tempo, espresso in minuti, dentro il quale un visitatore viene ignorato se visualizza una stessa pagina WEB più di una volta. Normalmente 30.

Se non si vogliono distinguere visitatori da visite, impostare questa variabile a 0.

Il valore di questa variabile può essere influenzato da '_$cnf__expire_on_midnight_'.
Il significato di questa variabile può essere modificato da '_$cnf__count_per_pages_'.

### $cnf__expire_on_midnight (BOOLEANO)
Se questa variabile è impostata a TRUE, il tempo di visita scadrà improrogabilmente alla mezzanotte *solo* se in base alla variabile '_$cnf__mtime_unique_accs_' si sarebbe protratta nel giorno successivo. Normalmente FALSE.

### $cnf__count_per_pages (BOOLEANO)
Definisce il comportamento del contatore qualora una stessa istanza sia inserita in più pagine del sito.

Se questa variabile è impostata a TRUE, per ogni visitatore, solo l'accesso alla prima pagina farà incrementare il contatore e le altre pagine visitate saranno ignorate per l'intero intervallo di tempo definito in '_$cnf__mtime_unique_accs_'.

Al contrario, se questa variabile è impostata a FALSE, il contatore incrementerà di una unità per ogni pagina WEB visitata nell'intervallo di tempo '_$cnf__mtime_unique_accs_'. Normalmente FALSE.

### $cnf__licit_domains_list (SEQUENZA DI STRINGHE)
Validatore di chiamata. Può memorizzare la sequenza di URLs (paths assoluti e pagine) che contengono l'istanza di contatore. Se il contatore viene caricato da una locazione che non trova riscontro in questa sequenza, non verrà incrementato.

Per disabilitare questa funzione, lasciare la sequenza vuota, ma è sconsigliato.


***
#### Esempio 1
```php
$cnf__licit_domains_list = array(
   "http://www.miosito.it/path1",
   "http://www.altrosito.it/path1/pagina.html"
);
```

  * la locazione "http://www.miosito.it/path1/MiaPagina.html"             è lecita
  * la locazione "http://www.miosito.it/path2/MiaPagina.html"         NON è lecita
  * la locazione "http://www.miosito.it/path1/path2/MiaPagina.html"       è lecita
  * la locazione "http://www.altrosito.it/path1/pagina.html"              è lecita
  * la locazione "http://www.altrosito.it/path1/pagina2.html"         NON è lecita

_NOTA: il contatore verrà incrementato solo se inserito in una locazione *lecita*_.

***
#### Esempio 2
```php
// tre locazioni equivalenti, ma espresse in tre modi diversi
$cnf__licit_domains_list = array(
   "http://www.profitterol.altervista.org/fankounter",
   "http://profitterol.altervista.org/fankounter",
   "http://207.44.208.11/fankounter"
);
```

***
Ogni URL verrà normalizzato per il confronto, come da paragrafo A3 (NORMALIZZAZIONE DI UN URL).

#### $cnf__IPmasks_ignore_list (SEQUENZA DI STRINGHE)
Validatore di chiamata. Può memorizzare una sequenza di IPs e maschere da escludere. Se il contatore è invocato per conto di un IP che trova un qualche riscontro in questo array, non verrà incrementato.

Nelle maschere è possibile utilizzare i due caratteri jolly:
``` 
 *   rappresenta un numero compreso tra 0 e 255;
 ?   vale (sempre e solo) una cifra da 0 a 9.
```

***
#### Esempio
```php
$cnf__IPmasks_ignore_list = array( "191.91.*.*" , "192.92.126.1??" );
```
* Banna tutti gli IP che iniziano con 191.91
* Banna 192.92.126.118 ma NON banna 192.92.126.11
***
Per disabilitare questa funzione, lasciare l'array vuoto.

#### $cnf__htime_sync_server (INTERO)
Regola l'ora del server rispetto al tempo locale, aggiungendo o sottraendo ore.

Se, ad esempio, l'ora del server è avanti 2 ore, assegnare alla variabile il valore -2; se l'ora del server è indietro di 1 ora, assegnare alla variabile il valore +1.

#### $cnf__last_entries (INTERO)
Numero degli ultimi accessi da tenere in memoria. Normalmente 15.

#### $cnf__passwd_protect (BOOLEANO)
Se uguale a TRUE, i dati statistici saranno visualizzabili solo previa identificazione tramite la password inserita in '_$cnf__userpass_'.

#### $cnf__limit_view (INTERO)
Imposta il limite massimo di righe per le tabelle con un elevato numero di entrate. Verrà poi aggiunta un'ultima riga riepilogativa il cui valore sarà la somma delle righe escluse nella stampa. Normalmente 15.

Questa variabile ha effetto solamente nella fase di stampa delle statistiche.