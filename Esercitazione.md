L'esercitazione consiste nello sviluppo di un piccolo sistema client/server.

Il sistema implementerà il **gioco dell'impiccato** (le [[Regole del gioco]] sono illustrate in una pagina apposita).
Per accelerare l'esercizio, il repository contiene già una versione funzionante del progetto.
La versione distribuita interagisce con il giocatore tramite il terminale (non si tratta quindi di un **sistema distribuito**).

Lo scopo principale del progetto consiste nella modifica del progetto in modo da trasformarlo in un sistema client/server in cui
- il server sceglie le parole da indovinare e gestisce il gioco;
- il client interagisce con il giocatore mostrandogli lo stato del gioco e comunicando le sue decisioni al server. 

Si consiglia di affrontare l'esercitazione in coppia, utilizzando due calcolatori diversi: uno sviluppatore si occuperà di realizzare il server, mentre l'altro programmerà il client.
Lo sviluppo del  server avverrà modificando il progetto già esistente.
Il client dovrà essere sviluppato da zero.

## Setup del server

Il codice di partenza è memorizzato nel [repository github](https://github.com/IngSW-unipv/Hangman).
Le modifiche effettuate non dovranno essere condivise, pertanto si inizierà creando una propria copia del
progetto.  Per fare ciò è sufficiente premere il pulsante **fork** che si trova nella pagina principale del progetto, in alto a destra.

Una volta effettuato il fork si potrà procedere con la **clonazione** del repository, digitando al terminale il comando `git clone <indirizzo>`, oppure tramite il menu *team* di netbeans.  In entrambi i casi bisognerà specificare l'indirizzo disponibile nella pagina della propria copia del repository, sotto il pulsante **Clone or download**.

Il [[Diagramma delle classi]] illustra la struttura del progetto. Lo sviluppo dell'applicativo server avverrà estendendo opportunamente il package `net`.
Non dovrebbero essere necessarie modifiche al package `hangman` (principio di separazione modello/vista).


## Setup del client

Per il client non è disponibile un progetto di partenza.
Occorrerà creare un nuovo repository tramite il proprio account github, e procedere poi all'inizializzazione del progetto netbeans.


## Protocollo di comunicazione

Server e client comunicheranno tramite il protocollo TCP/IP, utilizzando le **socket** come interfaccia software.
Occorrerà definire un qualch *protocollo di comunicazione*.  Si consiglia di basare il protocollo sullo scambio di righe di testo che rappresentino dati e comandi.  In questo modo sarà possibile effettuare il debug del server connettendosi con il comando `telnet`.

## Estensioni e varianti

Una volta implementata una prima versione di client e server si può complicare il progetto in diversi modi:
- client con interfaccia grafica;
- comandi aggiuntivi (richiesta di aiuto, elenco delle parole coerenti con lo stato del gioco, ...).
- gestione di client multipli (vedi sotto);
- comunicazione con messaggi strutturati tramite formati standard (XML, JSON, YAML...);
- ...

## Concorrenza

La prima versione del server dovrà consentire la connessione con un singolo client per volta.
Una versione successiva del server dovrà prevedere la possibilità di client multipli, ciascuno dei quali comunicherà tramite una socket diversa.  La gestione dei client da parte del server avverrà assegnando un diverso **thread** a ciascuno dei client connessi.

