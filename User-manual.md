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
