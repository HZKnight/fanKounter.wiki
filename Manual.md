Informazioni sullo script                                                              
-------------------------
 
**fanKounter** è uno script in PHP gratuito, per creare e gestire una quantità indefinita di contatori (grafici, testuali o invisibili) di accessi alle pagine WEB.

E' indicato per un uso personale (mono-utenza), nel senso che è possibile programmare nuovi contatori solo configurandoli manualmente e non attraverso un processo guidato via WEB e lo stesso discorso vale per amministrarli. La creazione di una nuova istanza di contatore può avvenire anche in modo automatico, non appena se ne faccia richiesta da una pagina WEB ritenuta lecita.

E' possibile monitorare gli accessi per qualunque tipo di pagina (HTML, PHP, etc) ed in qualunque locazione del WEB esse sono poste, anche esterne al dominio in cui è installato lo script. Per richiamare il contatore da una pagina WEB, è sufficiente includere un  piccolo file di codice JavaScript auto-generato dal fanKounter.

Ogni istanza di contatore che si crea, funziona in modo indipendente dalle altre. Lo  script è molto flessibile, altamente personalizzabile e facile da configurare. Si può programmare la modalità con cui i reports devono essere acquisiti, definire i tempi di una  visita, escludere IP e maschere di IP, convalidare gli accessi.

Ogni contatore tiene traccia dei visitatori e fornisce completi report statistici, tra cui referrer di provenienza, compresi i motori di ricerca e le parole chiave usate per trovare il nostro sito.

Lo script non necessita di database, ma memorizza i dati in file, in maniera efficace ed occupando poco spazio fisico.


Requisiti per il funzionamento                                                          
------------------------------
Lo script non dovrebbe aver bisogno di requisiti HW/SW specifici, anche se i test sono stati effettuati su un numero limitato di sistemi.

| Requisiti             | Versione                         |
| --------------------- | -------------------------------- |
| **Sistema Operativo** | qualunque                        |
| **Server HTTP**       | qualunque                        |
| **PHP**               | >=5.3.0 (testato fino a PHP 7.4) |
| **libreria GD***      | >=2.0                            | 

*_la libreria GD è opzionale se non si intende utilizzare il contatore grafico_


File inclusi nella distribuzione                                                       
------------------------------------------------------------------------------------------
Decomprimendo l'archivio 'fkounter.zip', verrà ricostruita la seguente struttura di file:

 [fkounter5]                   (cartella radice)

 + [conf]                      (cartella contenente i file di configurazione)
   - conf_example.php          (esempio di configurazione per un contatore)

 + [docs]                      (cartella contenente la documentazione)
   - faqs.txt                  (domande e risposte comuni)
   - history.txt               (cronologia delle versioni, modalità di aggiornamento)
   - license.txt               (licenza per utenti finali e sviluppatori)
   - manual.txt                (la guida all'installazione e alla configurazione)
   - readme.txt                (documento di riferimento iniziale)

 + [tool]                      (cartella contenente utilita varie)
   - db4to5.php                (tool per convertire i contatori dalla versione 4 alla 5)
   - db4to5.txt                (informazioni sull'uso del tool 'db4to5')

 - cal.inc.php                 (libreria per gestire un calendario)
 - cnf.inc.php                 (configurazione globale dello script)
 - counter.js.php              (generatore di file JS per visualizzare il contatore)
 - counter.php                 (motore per la rilevazione e l'elaborazione dei dati)
 - dic.inc.php                 (informazioni sulle proprieta che può avere un visitatore)
 - lan.inc.php                 (file di testi generici in lingua italiana)
 - mak.inc.php                 (generatore automatico di istanze di contatore)
 - out.inc.php                 (gestore di stampa del contatore)
 - stats.css                   (foglio di stile per la pagina di statistiche)
 - stats.php                   (visualizzatore di statistiche)
 - sys.inc.php                 (funzioni generiche per la gestione di file)
 - url.inc.php                 (libreria per gestire URL, referrer e motori di ricerca)
 - ver.inc.php                 (definizioni per la compatibilità con PHP versione 4.2.0)


Installazione di un contatore
-----------------------------
Installare un contatore è molto semplice. Esistono, tuttavia, impostazioni avanzate che verranno trattate successivamente. Per ora preoccupiamoci dei concetti di base.

1. Nel caso in cui questa fosse la prima istanza di contatore, copiare sul WEB tutti i file direttamente inclusi nella cartella radice della distribuzione, rigorosamente nella stessa directory WEB (ad es. in 'fkounter5/').

2. Madiante un qualsiasi editor di testi, aprire il file '_conf_example.php_', che si trova nella cartella '_conf/_'.

3. Modificare in base alle proprie preferenze le sue impostazioni, descritte in dettaglio nel paragrafo 5 (CONFIGURAZIONE DI UN CONTATORE). Queste, tuttavia, sono già configurate correttamente e possono essere raffinate in un secondo momento.

4. Salvare il file '_conf_example.php_' (sempre nella cartella '_conf/_') con un altro nome della forma '_config_ID.php_', dove ID sarà il suo identificatore.

   Un ID può essere costituito solamente da caratteri alfanumerici, può avere qualsiasi lunghezza, ed è case-sensitive, ossia "test" e "TesT" identificheranno normalmente due diverse istanze di contatore, ma questo dipende dal sistema operativo in uso.

   Se, ad esempio, si decide di identificare questo contatore con '_test1_', allora salvare il file con il nome '_conf_test1.php_' (senza apici).

5. Copiare nel WEB, in una cartella chiamata '_conf/_' e posta nella cartella radice dello script, il file '_conf_test1.php_' appena creato (ad es. '_fkounter5/conf/conf_test1.php_').

 Il contatore è stato creato. Per vederlo in anteprima, navigare con il browser lo scirpt '_counter.php_' come segue: '_http://...etcetc.../fkounter5/counter.php?id=test1_'.


Configurazione di un contatore
------------------------------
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

 
Inserimento di un contatore in una pagina web
---------------------------------------------
Per monitorare gli accessi ad una pagina WEB, che sia posta in qualsiasi locazione in rete e che sia scritta in qualsiasi linguaggio (HTML, PHP, etc), è sufficiente includere, da qualche parte nella stessa, il codice JavaScript auto-generato da '_counter.js.php_'.

I parametri per lo script 'counter.js.php' sono 2:

* id     obbligatorio, uguale all'identificatore dell'istanza di contatore da usare;
* mode   opzionale, uguale a "graphic" (default), "text" (testo) o "hidden" (nascosto).


***
#### Esempi
```html
<!-- Il seguente esempio visualizza il contatore "test1" in modalità grafica -->
<script 
  type="text/javascript" language="javascript" 
  src="fkounter5/counter.js.php?id=test1">
</script>

<!-- Il seguente esempio visualizza il contatore "test1" in modalità testo -->
<script 
  type="text/javascript" language="javascript" 
  src="fkounter5/counter.js.php?id=test1&mode=text">
</script>


<!-- Il seguente esempio nasconde nella pagina il contatore "test1" -->
<script 
  type="text/javascript" language="javascript" 
  src="fkounter5/counter.js.php?id=test1&mode=hidden">
</script>
```
***


Visualizzazione delle statistiche
---------------------------------
Lo script 'stats.php', incluso nella distribuzione, provvede alla visualizzazione delle statistiche raccolte per un contatore, avvalendosi anche di semplici grafici. Da questo modulo potranno leggersi interessanti report statistici di vario genere.

Per accedere alle statistiche di un contatore basta navigare al seguente indirizzo:

```
http://...../fkounter5/stats.php?id=test1
```

dove a "test1", parametro opzionale, va sostituito l'identificatore del contatore.


Crediti e contatti
------------------------------------------------------------------------------------------
Il fanKounter è stato ideato e programmato da *fanatiko*. Oggi il suo sviluppo è affidato a *lucliscio* che puoi contattarlo all'indirizzo email: <lucliscio@h0model.org>.
Il sito ufficiale del fanKounter è: https://fankounter.hzknignt.org

### Risorse
| Url                                      | Descrizione                                                              | 
| ---------------------------------------- |--------------------------------------------------------------------------| 
| https://www.php.net                      | homepage ufficiale del progetto PHP                                      |
| https://libgd.github.io                  | homepage delle librerie grafiche GD                                      |
| https://www.php.net/manual/en/book.image | Uso delle librerie grafiche GD con PHP                                   | 
| https://browscap.org                     | '_browscap.ini_', per il riconoscimento di browser ed OS                 |
| https://github.com/bestiejs/platform.js  | homepage ufficiale di Platform.js per il riconoscimento di browser ed OS |

### Special thanx to... 
 * *fanatiko* ideatore e sviluppatore originale di fanKounter
 * Tutti coloro che segnalano problemi e malfunzionamenti o danno suggerimenti.

