Con questo progetto abbiamo realizzato una chat tra più clients, che possono comunicare tra loro utilizzando il server, che riceve e invia i messaggi agli altri clients.

Inizialmente abbiamo creato un socket, utilizzato per comunicare tra server e client:

***
**DatagramSocket nomeSocket = new DatagramSocket();**
***
Nel client sono presenti due threads che lavorano insieme:

* **ReceiveFromServerAndPrint**: riceve i messaggi del server che poi vengono stampati su schermo. Viene utilizzato un DatagramPacket che riceve i pacchetti inviati dal server. I messaggi vengono convertiti e poi stampati su schermo.
* **SendUserInputToSever**: invia il messaggio dell'utente al server. Viene inserito in un buffer il messaggio da inviare che poi viene convertito in un array di byte. Il messaggio viene inviato al server utilizzando un DatagramPacket e passando come parametri la porta, l'indirizzo e il buffer.
Il server si occupa di ricevere i messaggi dai client per poi tradurli in stringhe e mandarli agli altri client.


# MODIFICHE
***

**Aggiunta di una richiesta di inserimento di uno username all'utente**: per effettuare questo cambiamento abbiamo modificato la classe **SendUserInputToServer**. Abbiamo creato la stringa user_name che poi, dopo l'inserimento da parte dell'utente, abbiamo unito al messaggio utilizzando **user_name.concat**.


***


**Modifica del server per inviare gli ultimi dieci messaggi ad un utente appena connesso**: abbiamo creato un ArrayList:

**ArrayList<String> nomeArray = new ArrayList<String>();**

e abbiamo salvato i messaggi inviati utilizzando un **for**.


***

**Aggiunta di una GUI**: abbiamo creato una classe per la GUI che abbiamo collegato alla classe principale(Main). I campi che abbiamo inserito sono: JTextField, JButton, JTextArea, JScrollPane, JPanel, JFrame. Abbiamo inserito le azioni da svolgere con un ActionListener.