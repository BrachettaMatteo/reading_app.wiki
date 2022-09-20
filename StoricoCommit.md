**Autore: <matteo.brachetta@studenti.unicam.it>**

# Commit iniziale 

**Data:** *16/08/2022*

## Referenze

 * [a20c56ce34ec4ac112b81e477dbe6d59fe15d956](https://github.com/BrachettaMatteo/reading_app/commit/a20c56ce34ec4ac112b81e477dbe6d59fe15d956)
 * [c4b7f711b5bb62f4de7ab95f9ebc3b656a6d6c00](https://github.com/BrachettaMatteo/reading_app/commit/c4b7f711b5bb62f4de7ab95f9ebc3b656a6d6c00)
 * [1b93be01d68b17b808d35d652ebd82a08cb8e1ed](https://github.com/BrachettaMatteo/reading_app/commit/1b93be01d68b17b808d35d652ebd82a08cb8e1ed)

## Dettagli

 Con questi tre commit ho inizializzato e strutturato il progetto, ovvero, ho creato la struttura dell'app con FLutter ed ho inserito le prime pagine. Nel dettaglio:
1.  Divisione del progetto:
    * Creazione cartelle componenti e screen per dividere il codice. La cartella **Screen** conterà le pagine implementate mentre la cartella **Component** conterrà alcuni degli elementi utili alle pagine.
2. Creazione [mainPage](https://github.com/BrachettaMatteo/reading_app/blob/1b93be01d68b17b808d35d652ebd82a08cb8e1ed/lib/main.dart): 
    * verifica se l'utente è autenticato o ospite. Se l'utente è un ospite verrà indirizzato verso il login altrimenti lo introdurrà verso l'homepage.
    * presenza di selezione theme automatico in base al sistema. I temi sono : *Brightness.light e Brightness.dark*
    * creazione della BottomBar, utilizzato la [google_nav_bar 5.0.6](https://pub.dev/packages/google_nav_bar)

3. Creazione [Screen](https://github.com/BrachettaMatteo/reading_app/tree/1b93be01d68b17b808d35d652ebd82a08cb8e1ed/lib/screen):
    * [Library](https://github.com/BrachettaMatteo/reading_app/blob/1b93be01d68b17b808d35d652ebd82a08cb8e1ed/lib/screen/Library.dart) contenitore di tutti i Book creati dagli utenti e disponibili agli altri utenti.
    * [Home Page](https://github.com/BrachettaMatteo/reading_app/blob/1b93be01d68b17b808d35d652ebd82a08cb8e1ed/lib/screen/homePage.dart) home page dell'applicazione conterrà i book preferiti, creati e la possibilità di creare un nuovo book.
    * [Profile](https://github.com/BrachettaMatteo/reading_app/blob/1b93be01d68b17b808d35d652ebd82a08cb8e1ed/lib/screen/Profile.dart) profilo utente conterrà le principali informazioni con il bottone per le relative modifiche e il bottone per il logout
    * [Login](https://github.com/BrachettaMatteo/reading_app/blob/1b93be01d68b17b808d35d652ebd82a08cb8e1ed/lib/screen/login.dart) schermata di login per accedere all'applicazione ovvero una semplice pagine con un forma per inserire i dati di accesso.
    * [Register](https://github.com/BrachettaMatteo/reading_app/blob/1b93be01d68b17b808d35d652ebd82a08cb8e1ed/lib/screen/registrer.dart) schermata per creare un nuovo utente.
3. Creazione [Component](.https://github.com/BrachettaMatteo/reading_app/tree/1b93be01d68b17b808d35d652ebd82a08cb8e1ed/lib/component):
    * [SEC](https://github.com/BrachettaMatteo/reading_app/blob/1b93be01d68b17b808d35d652ebd82a08cb8e1ed/lib/component/SEC.dart) costruisce un contenitore per i books.
    * [Book](https://github.com/BrachettaMatteo/reading_app/blob/1b93be01d68b17b808d35d652ebd82a08cb8e1ed/lib/component/book.dart) costruisce il contenitore per il book esso conterrà autore [author], titolo [title] ed il colore della card del book [color]. 
    * **section** Contenitore statico che comprende una sezione di due libri. Il principale scopo di questo file e creare una sezione per dare il risultato dell'aspetto.
4. Aggiunta immagini nel workspace di Xcode.
### Flutter

Il Progetto implementa contiene uno ScaffolId principale che caricherà all'occorrenza gli screen [Home Page](https://github.com/BrachettaMatteo/reading_app/blob/1b93be01d68b17b808d35d652ebd82a08cb8e1ed/lib/screen/homePage.dart), [Library](https://github.com/BrachettaMatteo/reading_app/blob/1b93be01d68b17b808d35d652ebd82a08cb8e1ed/lib/screen/Library.dart) e [Profile](https://github.com/BrachettaMatteo/reading_app/blob/1b93be01d68b17b808d35d652ebd82a08cb8e1ed/lib/screen/Profile.dart)  che saranno dei "Contenitori". Per gestire una l'autenticazione verrà caricato un nuovo ScaffolId

# Add registration and set code

**Data:** *17/08/2022*

## Referenze
* [85c379499211f73fef6cda5bed7bf8a2d86555c9](https://github.com/BrachettaMatteo/reading_app/commit/85c379499211f73fef6cda5bed7bf8a2d86555c9)

## Dettagli

Sistemazione generale del codice e grafica. In questo commit ho aggiunto:

1. [Login:](https://github.com/BrachettaMatteo/reading_app/blob/85c379499211f73fef6cda5bed7bf8a2d86555c9/lib/screen/login.dart) Validator per login come prima verifica per i requisiti 'basilari' come @ nell'email  e lunghezza password. Verificata tramite [firebaseAunth](https://firebase.google.com/products/auth?gclid=CjwKCAjw6raYBhB7EiwABge5KgyoG2lcZF8Z8w-8mKisza_HVY5EtkG1jWHe-rChyuW4ds1AqIYZHhoC3YIQAvD_BwE&gclsrc=aw.ds) per il login e gestione errori.
2. [Register:](https://github.com/BrachettaMatteo/reading_app/blob/85c379499211f73fef6cda5bed7bf8a2d86555c9/lib/screen/registrer.dart) Validator ed aggiunta della creazione di un nuovo account, sempre utilizzando [firebaseAunth](https://firebase.google.com/products/auth?gclid=CjwKCAjw6raYBhB7EiwABge5KgyoG2lcZF8Z8w-8mKisza_HVY5EtkG1jWHe-rChyuW4ds1AqIYZHhoC3YIQAvD_BwE&gclsrc=aw.ds), 
3. [google-service.jasno](https://github.com/BrachettaMatteo/reading_app/commit/85c379499211f73fef6cda5bed7bf8a2d86555c9#diff-6e90a675296b4fc8873eba10f2a741ea4f511bf93b7244a005e97bbb97e27b97) Sistemazione package_name. 


## Update section information and connect to firestore cloud

**Date:** *18/08/2022*

## Referenze

 * [277a19655cb8af8dd5e1e8fc2eadff1cc34766ae](https://github.com/BrachettaMatteo/reading_app/commit/277a19655cb8af8dd5e1e8fc2eadff1cc34766ae)

## Dettagli

1. Aggiunta [Firebase Firestone](https://firebase.google.com/products/firestore) al progetto.
2. Implementazione "collection" per memorizzare i dati degli utenti. 
3. [Setting user](https://github.com/BrachettaMatteo/reading_app/blob/277a19655cb8af8dd5e1e8fc2eadff1cc34766ae/lib/screen/settingUser.dart) "pagina" di modifica delle informazioni utente: username, nome e cognome
4. [Profile](https://github.com/BrachettaMatteo/reading_app/blob/277a19655cb8af8dd5e1e8fc2eadff1cc34766ae/lib/screen/Profile.dart) sistemazione e collegamento a Firebase .
5. Aggiunta selezione pagina quando viene chiamato il main.
6. [Register](https://github.com/BrachettaMatteo/reading_app/blob/277a19655cb8af8dd5e1e8fc2eadff1cc34766ae/lib/screen/registrer.dart) sistemazione e ridefinizione controlli per nuovo utente.

## Dettagli Flutter

Sia per la registrazione che la modifica dei dati salvati verrano utilizzato due diversi ScaffolId

## Struttura Cloud Firestone
Il cloud Firestone contiene due Collection:
1. **Users**: in cui ogni email memorizzata creerà un documento contenente:
    * name -> stringa che conterrà il nome dell'utente
    * surname -> stringa che conterrà il cognome dell'utente
    * username -> stringa che conterrà l'username dell'identificativo, verrà utilizzato come autore nei libri. 
    * saved -> array contente gli id dei libri.
2. **Books**: in cui verrano memorizzati tutti i libri creati dagli utenti, l'id del book verrà generato automaticamente e formerà un documento del libro. Nel dettaglio ogni libro conterrà:
    * title -> titolo del libro
    * author -> autore del libro
    * category -> categoria del libro
    * text -> contenuto del libro

# Add cloud firestone and update all

**Data:** 31/08/2022

## Referenze
 * [d34098e7c03bd8dab67729d38945aed76f83564c](https://github.com/BrachettaMatteo/reading_app/commit/d34098e7c03bd8dab67729d38945aed76f83564c)

## Dettagli

1. Sistemazione problema run in app Android. Riconfigurazione con firebase, sistemazione minSdkVersion impostato alla versione 19 e sistemazione file gradle.
2. [main](https://github.com/BrachettaMatteo/reading_app/blob/d34098e7c03bd8dab67729d38945aed76f83564c/lib/main.dart) Creazione delle variabili globali *(**homepage**, **library** e **profile**)* che verrano utilizzate per indicare a quale screen far riferimento.
3. [screen](https://github.com/BrachettaMatteo/reading_app/tree/d34098e7c03bd8dab67729d38945aed76f83564c/lib/screen):
    * [Library](https://github.com/BrachettaMatteo/reading_app/blob/d34098e7c03bd8dab67729d38945aed76f83564c/lib/screen/Library.dart) aggiunto collegamento con [Cloud Firestore](https://www.googleadservices.com/pagead/aclk?sa=L&ai=DChcSEwiXjsWUmPP5AhVIjGgJHQnICOwYABAAGgJ3Zg&ohost=www.google.com&cid=CAASJeRo44F9dI8-TK_aGTuEM1bCh88qcs5OyW2eNHWdV9iSeMWCgEY&sig=AOD64_3tnqPJkp3akbm7o5_f9eSIkPHBjg&q&adurl&ved=2ahUKEwjfkr2UmPP5AhWh_rsIHbIoBvYQ0Qx6BAgEEAE&nis=8).Le categorie verrano create prendendo le risorse salvate nel cloud. Inserimento del metodo *getElement()* che restituisce le categorie presenti nel cloud.
    * [Profile](https://github.com/BrachettaMatteo/reading_app/blob/d34098e7c03bd8dab67729d38945aed76f83564c/lib/screen/Profile.dart) sistemazione codice e sistemazione grafica.
    * [Homepage](https://github.com/BrachettaMatteo/reading_app/blob/d34098e7c03bd8dab67729d38945aed76f83564c/lib/screen/homePage.dart) sistemazione grafica homepage e aggiunta del bottone trova libro che indirizzerà verso la library.
    * [Setting User](https://github.com/BrachettaMatteo/reading_app/blob/d34098e7c03bd8dab67729d38945aed76f83564c/lib/screen/settingUser.dart) sistemazione codice e risoluzione del problema del mancato aggiornamento degli "author" del libro. Creazione di una query che all cambiamento dell'username cambierà anche l'autore del proprio libro.
4. [component](https://github.com/BrachettaMatteo/reading_app/tree/d34098e7c03bd8dab67729d38945aed76f83564c/lib/component):
    * [Book](https://github.com/BrachettaMatteo/reading_app/blob/d34098e7c03bd8dab67729d38945aed76f83564c/lib/component/book.dart) aggiunto collegamento con [Cloud Firestore](https://www.googleadservices.com/pagead/aclk?sa=L&ai=DChcSEwiXjsWUmPP5AhVIjGgJHQnICOwYABAAGgJ3Zg&ohost=www.google.com&cid=CAASJeRo44F9dI8-TK_aGTuEM1bCh88qcs5OyW2eNHWdV9iSeMWCgEY&sig=AOD64_3tnqPJkp3akbm7o5_f9eSIkPHBjg&q&adurl&ved=2ahUKEwjfkr2UmPP5AhWh_rsIHbIoBvYQ0Qx6BAgEEAE&nis=8). Il book verrà creato dalle informazione ottenute dal cloud, analizzando queste informazioni otterremo due differenti sezioni d'interazione:
        1. Il proprietario del book è l'utente, quindi comparirà solamente l'interazione per visualizzare il book.
        2. L'utente non è il proprietario, quindi comparirà il bottone collabora e il bottone like  (U+2665)  per aggiungerlo ai preferiti, che si troveranno nell'homepage.
    * [Section](https://github.com/BrachettaMatteo/reading_app/blob/d34098e7c03bd8dab67729d38945aed76f83564c/lib/component/section.dart) sistemazione codice e creazione delle categorie particolari. Nel dettaglio:
        * **SAVED** che consulterà l'array "saved" e restituirà i book salvati, il loro background sarà verde.
        * **MYPAPER** consulterà la collection Books e restituirà i book creati dall'utente.

# Add reader screen and upgrade code

**Data:** 08/09/2022

## Referenze: 
 * [9b51103c74e7c2f3f73beadc45bf40d337ad3269](https://github.com/BrachettaMatteo/reading_app/commit/9b51103c74e7c2f3f73beadc45bf40d337ad3269)

## Dettagli

1. Sistemazione [wiki](https://github.com/BrachettaMatteo/reading_app/wiki).
2. Sistemazione progetto: rinominazione cartella component in [Widget](https://github.com/BrachettaMatteo/reading_app/tree/9b51103c74e7c2f3f73beadc45bf40d337ad3269/lib/widget), creazione sottocartelle screen e creazione cartella [Features](https://github.com/BrachettaMatteo/reading_app/tree/9b51103c74e7c2f3f73beadc45bf40d337ad3269/lib/features).
3. [Widget](https://github.com/BrachettaMatteo/reading_app/tree/9b51103c74e7c2f3f73beadc45bf40d337ad3269/lib/widget):
    * creazione delle sottocartelle 
        * [Book](https://github.com/BrachettaMatteo/reading_app/tree/9b51103c74e7c2f3f73beadc45bf40d337ad3269/lib/widget/book)

            * Aggiunta avviso quando viene inserito/eliminato un book tra i preferiti. L'avviso mostrato in basso sarà verde quando il book è stato aggiunto e rosso quando è stato eliminato.

            * Aggiunto bottone per eliminare il libro dalla libreria.

        * [Section](https://github.com/BrachettaMatteo/reading_app/tree/9b51103c74e7c2f3f73beadc45bf40d337ad3269/lib/widget/section) cartella contenente tutte le possibili section da applicare al progetto. In questo caso conterrà l'implementazione della [sezione preferiti](https://github.com/BrachettaMatteo/reading_app/blob/9b51103c74e7c2f3f73beadc45bf40d337ad3269/lib/widget/section/favorite_section.dart), della [sezione creati](https://github.com/BrachettaMatteo/reading_app/blob/9b51103c74e7c2f3f73beadc45bf40d337ad3269/lib/widget/section/my_book_section.dart) ed infine [sezione di default](https://github.com/BrachettaMatteo/reading_app/blob/9b51103c74e7c2f3f73beadc45bf40d337ad3269/lib/widget/section/section.dart) che comprende tutto il resto.

4. [Screen](https://github.com/BrachettaMatteo/reading_app/tree/9b51103c74e7c2f3f73beadc45bf40d337ad3269/lib/screen):

    * Risestimazione cartella. La cartella conterrà sottocartelle nominate in base alle pagine principali, ovvero vengono create le seguenti cartelle: [HomePage](https://github.com/BrachettaMatteo/reading_app/tree/9b51103c74e7c2f3f73beadc45bf40d337ad3269/lib/screen/homepage), [Library](https://github.com/BrachettaMatteo/reading_app/tree/9b51103c74e7c2f3f73beadc45bf40d337ad3269/lib/screen/library), [Profile](https://github.com/BrachettaMatteo/reading_app/tree/9b51103c74e7c2f3f73beadc45bf40d337ad3269/lib/screen/profile) e  [Login](https://github.com/BrachettaMatteo/reading_app/tree/9b51103c74e7c2f3f73beadc45bf40d337ad3269/lib/screen/login).

    * [new document](https://github.com/BrachettaMatteo/reading_app/blob/9b51103c74e7c2f3f73beadc45bf40d337ad3269/lib/features/new_book.dart) ovvero la "pagina" che si occupa della creazione di un nuovo documento:

        * Esso comprenderà i campi per inserire il titolo, la categoria e il testo del nuovo book.

        * Aggiunti relativi controlli per il controllo dell'inserimento.

    * [readerBoook](https://github.com/BrachettaMatteo/reading_app/blob/9b51103c74e7c2f3f73beadc45bf40d337ad3269/lib/features/reading_book.dart) ovvero la pagina che si occuperà di visualizzare il testo:

        * aggiunta di un bottone in basso a destra per gestire le funzione di zoom e un exit aggiuntivo.
        
5. Sistemazione nomi file e classi.

6. aggiunta route di destinazione per una maggiore leggibilità.

### Flutter

Aggiunta dipendenza [SpeedDial](https://pub.dev/packages/flutter_speed_dial) per il bottone in basso a destra nella pagina di lettura del libro.

# Update and update secure project
**Data:** 14/09/2022

## Referenze: 
 * [e7a682baeca91f636f638494674a86663b761f1a](https://github.com/BrachettaMatteo/reading_app/commit/e7a682baeca91f636f638494674a86663b761f1a)

## Dettagli

1. inserimento immagini per android app
2. aggiunta var currentUser così da rendere più leggibile il codice, infatti basterà consultare il dispalyname dell'account senza dover richiedere l'username al cloud
3. aggiunta file secure.dart così da non rendere "visibili" le chiavi api di Google
4. aggiunta sezione activity nel profilo così da mostrare le attività dell'utente come i book creati e i book salvati
5. aggiunta il rimuovi book dai preferiti
6. ottimizzazioni varie

# add update book and set README.md
**Data:** 15/09/2022

## Referenze: 
 * [0f8df4a329afa43a83276bf507ca2a682dc17c82](https://github.com/BrachettaMatteo/reading_app/commit/0f8df4a329afa43a83276bf507ca2a682dc17c82)

 * [924c53731af2153c4cecde1ac2202eb548b3e245](https://github.com/BrachettaMatteo/reading_app/commit/924c53731af2153c4cecde1ac2202eb548b3e245)
 * [dc485bc4136f95144581fa56d140a70023486c64](https://github.com/BrachettaMatteo/reading_app/commit/dc485bc4136f95144581fa56d140a70023486c64)
 * [a8a3c4d90aac6ea33cedf8c0a9b0c1bdd7fed633](https://github.com/BrachettaMatteo/reading_app/commit/a8a3c4d90aac6ea33cedf8c0a9b0c1bdd7fed633)

## Dettagli:

1. aggiornamenti README.md
2. inserimento [update_book](https://github.com/BrachettaMatteo/reading_app/blob/0f8df4a329afa43a83276bf507ca2a682dc17c82/lib/features/update_book.dart) per gestire l'aggiornamento del book.
3. aggiunta route update book nel main 

# update and add doc
**Data:** 18/09/2022

# Referenze
 * [da26fd14523388ef0ecf667cd4a9c10c9352d652](https://github.com/BrachettaMatteo/reading_app/commit/da26fd14523388ef0ecf667cd4a9c10c9352d652)

# Dettagli

1. aggiunta slide presentazione progetto
2. **[sistemazione Bug]** in determinate situazioni in modalità chiara scompariva le informazioni di sistema in alto.
3. sistemazione query login

# Set README and insert image

**Data:** 19/09/2022

# Referenze

 * [939edcd0b66f52a3d016327f87fc722352c6e791](https://github.com/BrachettaMatteo/reading_app/commit/939edcd0b66f52a3d016327f87fc722352c6e791)
 * [e51930daba6ac3f80587b93dff81cb4cd3cef4c5](https://github.com/BrachettaMatteo/reading_app/commit/e51930daba6ac3f80587b93dff81cb4cd3cef4c5)
 * [bced496892ea77722802e973fca42df1cc953608](https://github.com/BrachettaMatteo/reading_app/commit/bced496892ea77722802e973fca42df1cc953608)
 * [5fb21f100276b5e083e212fac9144887a99d230f](https://github.com/BrachettaMatteo/reading_app/commit/5fb21f100276b5e083e212fac9144887a99d230f)
 * [922a5164eddf1e256bd21a5a53adde9c4ee6d79e](https://github.com/BrachettaMatteo/reading_app/commit/922a5164eddf1e256bd21a5a53adde9c4ee6d79e)
 * [ebe9f7719aa8c9c8b85fc956f6c0b6e6cec6a937](https://github.com/BrachettaMatteo/reading_app/commit/ebe9f7719aa8c9c8b85fc956f6c0b6e6cec6a937)

## Dettagli

1. Aggiunta immagine per wiki e readMe così da dare in output visivo del risultato finale.
