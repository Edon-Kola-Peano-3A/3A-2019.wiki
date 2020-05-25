# Memory


Questo programma in HTML e Javascript consiste nella simulazione di una partita a memory, in cui le carte sul tavolo sono sempre nello stesso ordine.


Il codice è suddiviso in due file: il primo html, che, essendo quello sorgente, contiene la parte grafica e testuale; mentre il secondo, essendo un file javascript, contiene tutti i comandi e tutte le risposte. Dato che questo gioco è truccato, conosciamo tutte le posizioni delle varie carte.


Quando due carte vengono cliccate, si controlla che esse siano uguali e se non lo sono vengono coperte, se sono uguali vengono sostituite con un'immagine vuota. Il sistema di conteggio del punteggio sottrae un punto ogni volta che le carte selezionate non coincidono, altrimenti ne viene aggiunto uno.


## Definizioni e Codice


array = sequenza di oggetti dello stesso tipo


oggetto = regione di una memoria allocata


In questo programma sono stati utilizzati nuovi attributi, diversi tra loro, come:


* document.querySelector ("#element") = seleziona tutto il documento all'interno dell'elemento specificato
* elemento.setAttribute = imposta il valore di un attributo sull'elemento specificato
* elemento.addEventListener = imposta una funzione che verrà chiamata ogni volta che l'evento specificato verrà eseguito
* elemento.removeEventListener = rimuove un evento specificato precedentemente aggiunto
* elemento.push = aggiunge uno o più elementi alla fine di un array
* console.log ("messaggio") = scrive nella console il messaggio specificato, a cui si possono aggiungere variabile per vederne il valore