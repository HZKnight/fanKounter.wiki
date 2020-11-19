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