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

 * Sistema Operativo: qualunque
 * Server HTTP: qualunque
 * PHP: versione 5.3.0 o successiva (testato fino a PHP 7.4)
 * libreria GD (opzionale): versione 2.0 o successiva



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

