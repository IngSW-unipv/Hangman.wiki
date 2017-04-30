![Diagramma delle classi](https://github.com/IngSW-unipv/Hangman/blob/master/docs/hangman_prj.png?raw=true)

- La classe `Hangman` assume il ruolo di *Facade Controller*. 
- `Game` mette a disposizione tutte le informazioni relative ad una partita, e consente di eseguire le azioni di gioco (scelta di una lettera).
- Le istanze della classe `Player` vengono interrogate dal controller quando il gioco prevede che il giocatore scelga una lettera.
- Le comunicazioni da `Game` a `Player` avvengono tramite l'applicazione del pattern Observer.