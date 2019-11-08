# CHAT UDPecho
Sistema di comunicazione in tempo reale che permette a più utenti di scambiarsi brevi messaggi scritti, emulando una conversazione o chiacchierata.
## Protocollo di trasporto utilizzato
UDP - User Datagram Protocol è un protocollo di tipo connectionless, non mantiene l'ordine dei pacchetti né la ritrasmissione di quelli persi, ed è perciò generalmente considerato di minore affidabilità. In compenso è molto rapido ed efficiente per le applicazioni "leggere" o time-sensitive(es. video streaming).
## Componenti principali
Server - sta sempre in ascolto, appena riceve un messaggio lo inoltra a tutti gli utenti presenti nella chat e ha un **Buffer** per contenere gli ultimi 10 messagi. <br>
Client - un utente generico, che può inviare un messaggio a tutti gli utenti presenti nella chat e ricevere gli messaggi da tutti gli utenti presenti nella stessa chat. <br>
Socket - Un socket è un oggetto software che permette l'invio e la ricezione di dati, tra host remoti (tramite una rete) o tra processi locali (Inter-Process Communication). I componenti principali per una socket sono: IPaddress -32bit, Porta - 16 bit.<br>
## Linguaggio di implementazione
JAVA - linguaggio di programmazione ad alto livello. <br>
## Classi utilizzate
DatagramSocket - permette di realizzare un socket in linguaggio JAVA per inviare e ricevere dei pacchetti <br>
DatagramPacket - permette di implementare un servizio di consegna dei pacchetti (connectionless) <br>
InetAddress - permette di rappresentare un indirizzo di _Internet Protocol(IP)_<br>
Clients - una _inner class_ per comodità, rende la gestione della porta e dell'indirizzo IP più facile <br>
HashMap<k, v> - permette di salvare un oggetto in base a un valore specifico(KEY-chiave), in questo caso HashMap<String, Clients>. <br>
LinkedList<TIPO> - la lista doppiamente concatenata che memorizza la posizione in cui è stato inserito un oggetto, pertanto può essere considerate la struttura di dati ordinata.<br>
Thread - permette di realizzare la concorrenza dei più flussi di esecuzione contemporariamente(_multithreading_), così è possibile contemporariamente ricevere e inviare i messaggi. <br>
## Commandi utilizzati
[_codice client_](https://github.com/Boris-Turcan-Peano-5A/chatUDP/blob/master/chatudpclient/ClientFrame.java)
<br>
[_codice server_](https://github.com/Boris-Turcan-Peano-5A/chatUDP/blob/master/serverudpchat/UDPEcho.java)
* DatagramSocket socket= new DatagramSocket()- serve per creare la socket, sia il SERVER sia il CLIENT devono istanziare il socket, un'unica differenza sostanziale è che server ha bisogno di una _porta_ specificata nel costruttore (... new DatagramSocket(int PORT)) in modo da poter rimanere "in ascolto" sulla porta stabilita, mentre per il _client_ non c'è tale definizione della porta, perchè il _Sistema Operativo_ si occupa di provvedere (e quindi gestire) una porta al client.<br>
* DatagramPacket(Byte[] buffer, int length, InetAddress address, int Port)- un pacchetto da inviare e/o da ricevere è composto da vari campi: buffer - un'area di memoria dedicata nella RAM per contenere i dati da ricevere e/o da mandare, length - lunghezza del buffer, address - l'indirizzo IP del server, porta alla quale si dovono inoltrare i pacchetti.
* socket.send(DP)- viene inviato un pacchetto al server.
* socket.receive(DP)- il client sta in ascolto per ricevere un pacchetto, nel DP è specificato il buffer, ovvero lo spazio di memoria nella RAM, dove verra salvato il pacchetto ricevuto(lo spazio dedicato).

## Compiti
### Associare il nickname ad ogni client
Prima di inviare il pacchetto l'utente deve inserire un _NICKNAME_ nel apposito campo (FIELD) di interfaccia grafica. Succesivamente puo' inserire il messagio sempre nel apposito campo, altrimenti il nickname di _default_ è **UTENTE**, e concatenato all'intero messaggio.
### Creare l'interfaccia grafica
_ClientFrame.java_ rappresenta l'interfaccia grafica con i campi per inserire il nickname, messagio da inviare, pulsante _INVIA_ e CAMPO di testo dove vengono mostrati i messaggi ricevuti dagli altri utenti.
### Memorizzazione degli ultimi 10 messaggi da poter inoltrare a nuovi utenti
LinkedList<String> ltm (LastTenMessages)= new LinkedList<>(); - UDPEcho.java-> riga 57, permette di contenere fino a 10 messaggi inviati da tutti gli utenti e inviati a un utente appena collegato. <br>
<br>
![ImageGroupChat](https://github.com/Boris-Turcan-Peano-5A/chatUDP/blob/master/chatudpclient/chatImage.png)


