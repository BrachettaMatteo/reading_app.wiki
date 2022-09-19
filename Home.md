# Descrizione

L'idea alla base è creare un'applicazione con cui si possa condividere con la comunity dei 'book'. I 'book' sono delle piccole raccolte di testo in cui l'utente spiega un argomento o un ragionamento. Ogni 'book' contiene un bottone in cui è possibile contattare l'utente, così da approfondire ancora di più l'argomento. 

Il contatto con l'utente avviene tramite una mail, così da far rimanere l'applicazione incentrata sulla consultazione/creazione di Book.

**[Presentazione progetto](https://github.com/BrachettaMatteo/reading_app/blob/main/doc/slide_reading_app.pdf)** 

# Implementazione

Il progetto è un app ibrida, sviluppato tramite il framework [Flutter](https://flutter.dev), così da risparmiare tempo nella realizzazione grazie alla scrittura di un solo codice. Questo comporta ance ad avere l'applicazione molto simile in tutte e due i sistemi operativi. 
<img src="https://img.icons8.com/color/48/000000/android-os.png"/>
<img src="https://img.icons8.com/ios-filled/50/000000/ios-logo.png"/>

## FrontEnd
La realizzazione è stata eseguita tramite il framework [Flutter](https://flutter.dev).

Il progetto è diviso nelle seguenti cartelle:

 * **Features** contiene l'implementazione delle features del progetto ovvero la creazione e consultazione di un nuovo book e la pagina di collaborazione.
 * **Screen** contiene le "pagine" dell'applicazione
 * **Widget** contiene gli elementi personalizzati creati per l'applicazione

## Backend

 La gestione di tutto il Backend è stata affidata a [Firebase](https://firebase.google.com), è stata scelta questa soluzione per:
 *  efficenza  con il framework [Flutter](https://flutter.dev)
 *  sicurezza dei dati collegati all'app;
 * possibilità di monitorare l'utilizzo dell'applicazione tramite [Analytics](https://firebase.google.com/products/analytics);


Nello specifico vengono utilizzate i seguenti servizi

 * [Cloud Firestone](https://firebase.google.com/products/firestore) gestione dei dati utente e memorizzazione dei book. È stato utilizzato questo servizio per una efficenza con il lavoro di grandi mole di dati. 
```mermaid
flowchart TD
    id1[(Cloud Firestone)] --> Users & Books
```
Come mostrato dal grafico il cloud firebase è composto da due collection:

* BOOKS: contiene documenti con un identificativo automatico, ogni documento rispetta la seguente tabella

|Tipo|Nome|
|----|----|
|String|author|
|String|text|
|String|title|
|String|category|
   
* Users: contiene documenti con email come identificativo, ogni documento rispetta la seguente tabella

|Tipo|Nome|
|----|----|
|String|name|
|String|surname|
|Array|saved|
|String|username|

 * [Firebase Authentication](https://firebase.google.com/products/auth) gestione dell'autenticazione di utenti. È stato utilizzato questo servizio per avere una maggiore sicurezza nell'autenticazione e la possibilità di implementare, in futuro, login tramite servizi esterni più diffusi come Google, Apple ...

 * [Cloud Storage](https://firebase.google.com/products/storage)per la gestione dell'immagini presenti nell'applicazione.

# Aspetto

L'applicazione implementa un tema chiaro e sicuro che si sintonizza alla modalità in uso nel device.

### main screen

screen principale. E uno scaffolId che in base alla richiesta carica il corrispettivo container così da rendere più fluida l'interazione.

![](https://github.com/BrachettaMatteo/reading_app/blob/main/doc/img/screen/main_screen.png)


### service screen

screen di servizio. Ogni screen effettua un verifica dei campi e in seguito aggiorna i dati nel database
![](https://github.com/BrachettaMatteo/reading_app/blob/main/doc/img/screen/service_screen.png)

### features screen

screen che implementa le principali azione con un book.

![](https://github.com/BrachettaMatteo/reading_app/blob/main/doc/img/screen/feature_screen.png)

<a target="_blank" href="https://icons8.com/icon/"> icon by Icons8</a>