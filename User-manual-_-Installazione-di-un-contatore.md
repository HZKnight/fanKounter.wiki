Installare un contatore è molto semplice. Esistono, tuttavia, impostazioni avanzate che verranno trattate successivamente. Per ora preoccupiamoci dei concetti di base.

1. Nel caso in cui questa fosse la prima istanza di contatore, copiare sul WEB tutti i file direttamente inclusi nella cartella radice della distribuzione, rigorosamente nella stessa directory WEB (ad es. in 'fkounter5/').

2. Madiante un qualsiasi editor di testi, aprire il file '_conf_example.php_', che si trova nella cartella '_conf/_'.

3. Modificare in base alle proprie preferenze le sue impostazioni, descritte in dettaglio nel paragrafo 5 (CONFIGURAZIONE DI UN CONTATORE). Queste, tuttavia, sono già configurate correttamente e possono essere raffinate in un secondo momento.

4. Salvare il file '_conf_example.php_' (sempre nella cartella '_conf/_') con un altro nome della forma '_config_ID.php_', dove ID sarà il suo identificatore.

   Un ID può essere costituito solamente da caratteri alfanumerici, può avere qualsiasi lunghezza, ed è case-sensitive, ossia "test" e "TesT" identificheranno normalmente due diverse istanze di contatore, ma questo dipende dal sistema operativo in uso.

   Se, ad esempio, si decide di identificare questo contatore con '_test1_', allora salvare il file con il nome '_conf_test1.php_' (senza apici).

5. Copiare nel WEB, in una cartella chiamata '_conf/_' e posta nella cartella radice dello script, il file '_conf_test1.php_' appena creato (ad es. '_fkounter5/conf/conf_test1.php_').

 Il contatore è stato creato. Per vederlo in anteprima, navigare con il browser lo scirpt '_counter.php_' come segue: '_http://...etcetc.../fkounter5/counter.php?id=test1_'.
