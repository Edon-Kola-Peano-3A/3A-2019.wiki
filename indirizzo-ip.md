**indirizzo ip**

ip = internet protocol (è l’indirizzo della macchina)

**ifconfig**

ping "indirizzo inet" (è il segnale che la macchina manda, per poi tornare al mittente. il tempo che impiega a tornare può indicare la distanza dei due). l’unità di misura è in ms (millisecondi).

nc = netcat

server: nc -l -p "porta"

client: nc "indirizzo inet" "porta" / nc <ip> <porta>

**figlet**

sudo apt install figlet (comando per installare pacchetto figlet)

figlet ciao|nc "indirizzo inet" "porta" / nc <ip> <port> (comando per inviare messaggio con figlet in netcat)
