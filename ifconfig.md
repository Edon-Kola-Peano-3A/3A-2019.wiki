**ifconfig**

ping "indirizzo inet"

ip = internet protocol

nc = netcat

client ---> server

server: nc -l -p "porta"

client: nc "indirizzo inet" "porta"
        nc <ip> <porta>


sudo apt install figlet

figlet ciao|nc "indirizzo inet" "porta" 
               <ip> <port>