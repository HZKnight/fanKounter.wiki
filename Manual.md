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

A1 - Impostazioni avanzate
--------------------------
In questo paragrafo sono trattati argomenti che riguardano la configurazione avanzata del fanKounter e argomenti per approfondire alcune caratteristiche dello script.


### Creazione automatica dei contatori
In alternativa all'installazione manuale di ogni singolo contatore, è possibile attivare un meccanismo automatico di istanziamenti. In altre parole, ogni qualvolta occorra servirsi di un nuovo contatore, non dovremo far altro che includerlo nella nostra pagina WEB, come descritto nel paragrafo 6 (INSERIMENTO DI UN CONTATORE IN UNA PAGINA WEB), senza preoccuparci di creare un file di configurazione per esso: questo lavoro lo farà per noi il fanKounter.

Per attivare questa funzionalità occorre aprire con un editor di testi il file di nome '_cnf.inc.php_' ed impostare:

* la configurazione default per un contatore in base alle proprie preferenze, sulla quale si baserà la configurazione di ogni nuovo contatore creato;
* la costante '_MAKE_PATHS_', che deve contenere un elenco di paths assoluti, separati da una virgola, da cui autorizzare richieste di istanziamenti di nuovi contatori.

***
#### Esempio

```php
define( "MAKE_PATHS" , "http://www.miosito.it,http://www.altrosito.it/path1" );
```
 * una richiesta da "http://www.miosito.it/MiaPagina.html"               è lecita
 * una richiesta da "http://www.miosito.it/path/MiaPagina.html"          è lecita
 * una richiesta da "http://www.altrosito.it/MiaPagina.html"         NON è lecita
 * una richiesta da "http://www.altrosito.it/path1/MiaPagina.html"       è lecita
 * una richiesta da "http://www.altrosito.it/path2/MiaPagina.html"   NON è lecita

_NOTA: solo per le richieste ritenute *lecite* verrà istanziato un nuovo contatore._
***
Ogni URL verrà normalizzato per il confronto, come da paragrafo A3 (NORMALIZZAZIONE DI UN URL).


### Programmazione della rilevazione dei reports
Il fanKounter è molto flessibile dal punto di vista della programmazione della rilevazione dei reports.
Le variabili, proprie di ciascun contatore, che permettono di configurare questo aspetto sono le tre seguenti:

 * _$cnf__mtime_unique_accs_  : INTEGER
 * _$cnf__expire_on_midnight_ : BOOLEAN
 * _$cnf__count_per_pages_    : BOOLEAN

Si rimanda al paragrafo 5 (CONFIGURAZIONE DI UN CONTATORE) per il loro significato.

Quando si inserisce un'istanza di contatore su più pagine WEB, i reports saranno globali, ma comunque sarà possibile leggere il numero degli accessi totali che ha avuto ognuna. In questa ipotesi, supposto che una stessa istanza di contatore sia presente su ogni pagina del nostro sito, impostando la variabile '_$cnf__count_per_pages_' al valore TRUE potremo conoscere quali sono le pagine di *accesso* al sito più accreditate e nel frattempo rilevare gli accessi per visitatore (del sito, vale a dire di almeno una pagina del sito, quella di entrata).

***
#### Esempio
```php
// se questa istanza di contatore è presente in tutte le pagine del nostro sito
// rileva una sola visita per ogni visitatore del sito nell'arco di mezz'ora
// e sapremo quali sono le pagine di accesso al sito più accreditate

$cnf__mtime_unique_accs  = 30;
$cnf__expire_on_midnight = FALSE;
$cnf__count_per_pages    = TRUE;
``` 
***
Solitamente è consigliabile inserire un'istanza di contatore diversa per ogni pagina WEB, così da ottenere reports statistici mirati. Il lavoro è reso estremamente semplice dalla funzione di auto-istanziamento, trattato nel paragrafo precedente. In questa ipotesi, la variabile '_$cnf__count_per_pages_' non ha più senso.

***
#### Esempi
```php
// rileva una sola visita per ogni visitatore nell'arco di un'ora
$cnf__mtime_unique_accs  = 60;
$cnf__expire_on_midnight = FALSE;
$cnf__count_per_pages    = FALSE;

// rileva i visitatori al giorno
$cnf__mtime_unique_accs  = 1440;   // 24 * 60 mins
$cnf__expire_on_midnight = TRUE;
$cnf__count_per_pages    = FALSE;

// rileva tutte le visite senza distinguere tra visitatori e visite
$cnf__mtime_unique_accs  = 0;
$cnf__expire_on_midnight = FALSE;
$cnf__count_per_pages    = FALSE;
```
***
Si consiglia di non modificare, col tempo, il metodo di rilevazione per un contatore dopo l'installazione, così che le statistiche possano essere sempre coerenti.


### Convalidare le chiamate al contatore
Questa funzione, attivabile dalla variabile '_$cnf__licit_domains_list_' a livello di ogni singolo contatore, permette di riconoscere chiamate lecite da chiamate falsate.

Prima di decidere se o no attivarla, è bene valutare i pro e i contro.

 * _**Pro**_: Non permette, ad esempio, che qualcuno sistemi impropriamente un nostro contatore sul suo sito. Le chiamate al contatore da altre locazioni non lo farebbero incrementare.
 * _**Contro**_: Alcuni browser, come ad esempio Opera, danno la possibilità di disabilitare il referrer logging. In base a questa impostazione, un visitatore che accede al nostro sito non verrebbe rilevato.

### Impostare una password
Per ragioni di sicurezza, la password in un file di configurazione non va inserita in chiaro, ma come risultato della funzione "md5".

Così, la password va memorizzata nel modo seguente:
```php
$cnf__userpass = "21232f297a57a5a743894a0e4a801fc3";
```
perché ovviamente risulta che:
```php
md5("admin") = 21232f297a57a5a743894a0e4a801fc3
```
Per impostare una nuova password, sia questa "lucertola", basta creare ed eseguire un semplice script in PHP contenente la seguente riga:
```php
<?php echo md5("lucertola"); ?>
```
Il risultato che si otterrà andrà sostituito al valore di '_$cnf__userpass_'.

### Eliminazione automatica di dati obsoleti
Il fanKounter elimina periodicamente dal database alcuni dati obsoleti e con pochi hits, quali chiavi di ricerca, referrer che forse non esistono più o non linkano più il nostro sito, etc. Tuttavia, i punti di questi non vengono perduti, ma vengono sommati in una apposita voce riepilogativa. Così facendo, periodicamente si sfoltisce il database.

Le variabili che programmano questo aspetto, inserite nel file '_cnf.inc.php_', sono le seguenti:

```php
define( "CUTTIME" , 60*60*24*180 );   // funzione attivata ogni 6 mesi
define( "CUTSIZE" , 150 );            // limita le strutture dati alle prime 150 voci
```

### Supporto alla multiutenza
Il fanKounter attualmente non prevede la modalità multiutente e tutti i contatori creati appartengono all'utente che li amministra.

Tuttavia, sono state previste alcune variabili proprie di ogni istanza di contatore che possono tornar utili se si volesse sviluppare il fanKounter per un utilizzo simile.

```php
$cnf__username = "admin";
$cnf__usermail = "user@email.com";
$cnf__userpass = md5("admin");
```
Allo stato attuale, solo la variabile '_$cnf__userpass_' viene utilizzata dal fanKounter per limitare l'accesso alle statistiche di un contatore.


A2 - Dettagli tecnici
---------------------
Il fanKounter memorizza i dati statistici di un contatore in un file ben strutturato e conforme a PHP. I vantaggi principali che ne conseguono sono due: un file di dati non tende a crescere in termini di dimensioni col tempo, ma resta pressochè costante; per acquisire i dati non occorrono cicli di lettura e rielaborazioni, ma basta un'inclusione nello stile PHP.

La creazione di un file di dati in formato PHP è immune da errori, grazie a degli accorgimenti adottati che vengono riassunti nel seguente algoritmo:

```
  - inizio esecuzione -
  1 se esiste un backup del database,
    sostituiscilo al database originale // exit() in caso di errore
    e cancellalo
  2 carica il database nello script
  3 aggiorna i dati statistici sulla base dei precedenti dati
  4 effettua un backup del database // exit() in caso di errore
  5 crea un database aggiornato e sostituiscilo al precedente // exit() in caso di errore
  6 ricarica il database nello script // exit() in caso di errore
  7 cancella il backup del database
  - fine esecuzione -
```

Lo script è provvisto di una libreria di funzioni sui file che garantiscono che le operazioni di copia, cancellazione, etc o si compiano (sicuramente) correttamente o provochino l'interruzione immediata dell'esecuzione dell'intero script. In questo modo, l'algoritmo precedente diventa sicuro.

Altra caratteristica importante del fanKounter è l'auto controllo che tiene sulla crescita delle strutture dati che col tempo possono eccedere in numero di elementi. Si pensi, ad esempio, ai referrer: un sito molto popolare può essere linkato da centinaia di altri siti. Può capitare, tuttavia, che alcuni di questi abbiano successivamente rimosso il link ed i loro hits non abbiano più modo di crescere col tempo, sprofondando tra le ultime posizioni *in eterno*. Così, periodicamente il fanKounter rimuove i dati con queste caratteristiche e riassume i loro hits in una voce riepilogativa creata per lo scopo.


A3 - Normalizzazione di un url
------------------------------
Ogni URL viene normalizzato ad una forma canonica, eliminando inoltre l'informazione ritenuta non utile. Cosè, due URL apparentemente differenti vengono riconosciuti uguali, mediante confronto stringa a stringa, quando questi rappresentino lo stesso indirizzo WEB.

Nelle variabili di configurazione di un contatore è consigliabile inserire URL in forma normalizzata, ma non è obbligatorio. Non tralasciare comunque mai il protocollo "_http://_" o "_https://_" per i siti con connesione sicura.

Volendo formalizzare, un generico indirizzo WEB rispetta questa sintassi:

```
URL      ::= http://DOMAIN[PORT][PATH][FILE[PARAMS]]
DOMAIN   ::= ((www.|(Alias.)*)DomainName.Extension|IpAddress)
PORT     ::= :PortNumber
PATH     ::= (/PathName)*
FILE     ::= /FileName.Extension
PARAMS   ::= ?ParamName=Value(&ParamName=Value)*
```
dove
```
[ELEM]          è un elemento opzionale;
(Elem1|Elem2)   vale "Elem1" oppure "Elem2";
(Elem)*         è nullo oppure vale "Elem" ripetuto una o più volte.
```
La normalizzazione di un URL si basa, fondamentalmente, su questi passi:

1. i caratteri maiuscoli di DOMAIN vengono ridotti in minuscolo;
2. se DOMAIN è sia privo di "www." che di un Alias, viene prefissato con "www.";
3. PORT, quando presente, viene eliminato se PortNumber è uguale a "80";
4. tutta la parte PARAMS viene cancellata;
5. FILE viene cancellato se FileName è uguale ad "index";
6. se un PathName è nullo o uguale a ".", "/PathName" viene cancellato;
7. se un PathName è uguale a "..", "/PathName" e "/PathName" genitore vengono cancellati.

***
### Esempi

```
  http://MioSito.it:80/Path/index.htm?id=15       equivale a...
  http://miosito.it:80/Path/index.htm?id=15       equivale a...
  http://www.miosito.it:80/Path/index.htm?id=15   equivale a...
  http://www.miosito.it/Path/index.htm?id=15      equivale a...
  http://www.miosito.it/Path/index.htm            equivale a...
  http://www.miosito.it/Path/                     equivale a...
  http://www.miosito.it/Path

  http://www.AltroSito.com/Path/../Pagina.htm?param=ciao   equivale a...
  http://www.altrosito.com/Path/../Pagina.htm?param=ciao   equivale a...
  http://www.altrosito.com/Path/../Pagina.htm              equivale a...
  http://www.altrosito.com/Pagina.htm
```
***
Quando si inserisce un URL nelle variabili di configirazione, quali '_MAKE_PATHS_' e '_$cnf__licit_domains_list_', è sufficiente inserire solo una delle forme equivalenti, possibilmente quella normalizzata.

***
#### Esempio
```php
  // cinque espressioni equivalenti, di cui tutte tranne la prima sono superflue

  $cnf__licit_domains_list = array(
   "http://www.miosito.it/news",                   // questa è ok
   "http://miosito.it/news",                       // questa è superflua
   "http://www.miosito.it/news/",                  // questa è superflua
   "http://www.miosito.it/news/index.php",         // questa è superflua
   "http://www.miosito.it/news/index.php?page=1"   // questa è superflua
  );
```
***
C'è da notare che alcuni siti caricano tutte le pagine avvalendosi di un unico modulo speciale che fa le veci di loader, utilizzando un parametro di pagina. In questi casi, purtroppo, si perderà il riferimento alla pagina, come mostra quest'ultimo esempio di normalizzazione.

***
#### Esempio
```
  http://www.ulterioresito.net/module.php?page=4    equivale a...
  http://www.ulterioresito.net/module.php
```
***