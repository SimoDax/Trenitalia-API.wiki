
**Attenzione: ** Queste Api non sono più attive, di recente il sito mobile Trenitalia è stato unificato con quello Desktop causando una modifica strutturale anche al backend. Una guida work in progress alle nuove Api è disponibile in questa wiki alla pagina https://github.com/SimoDax/Trenitalia-API/wiki/Nuove-API-Trenitalia-lefrecce.it

Qualche dato, frutto di studi personali, sulle api usate dal sito mobile di Trenitalia per cercare i viaggi. Tutte le risposte dell'api sono in formato json, i campi di cui non sono riuscito a capire l'utilizzo sono stati omessi.

Ho deciso di redarre questa wiki perchè, nonostante l'immensità di app non ufficiali sui treni italiani là fuori, quando [ho dovuto svilupparne una io](https://github.com/SimoDax/RapidoTreno) su internet non c'era uno straccio di indizio su dove partire. Spero così che se qualcuno si troverà in futuro nella mia stessa situazione non rifarà inutilmente lavoro che è stato già fatto da altri e parta direttamente dal contenuto di questa pagina. Se utilizzi i dati contenuti in questa pagina per sviluppare software per favore includi il link alla repo nei riconoscimenti, in modo che tutti quelli interessati possano usufruire di queste informazioni (e se ti va scrivimi una riga a s(punto)dassi(punto)pub(at)gmail(punto)com, oppure <a href="https://saythanks.io/to/s.dassi.pub%40gmail.com" target="_blank">
      Say Thanks!
  </a>, così almeno saprò che non è stato lavoro inutile).

Aggiornamento (18/11/2017): ho aggiunti nei file della repo un dump delle stazioni completo di coordinate gps, vedi [Elenco  stazioni](#elenco-stazioni)

Se ti interessa Italo, [qui](https://github.com/SimoDax/Italo-API/wiki/API-Italo) c'è una wiki equivalente

## Ricerca soluzioni di viaggio
L'url per cercare soluzioni di viaggio è:

**GET:** https://www.lefrecce.it/msite/api/solutions?origin=[STAZIONEPARTENZA]&destination=[STAZIONEARRIVO]&arflag=[AR]&adate=[DATA]&atime=[ORA]&offset=[OFFSET]&adultno=[ADULTI]&childno=[BAMBINI]&direction=[DIREZIONE]&frecce=[FRECCE]&onlyRegional=[REGIONALI]&rdate=[DATARITORNO]&rtime=[ORARITORNO]&codeList=[CODICE_CARTAFRECCIA]

I formati dei parametri sono i seguenti:

    [STAZIONEPARTENZA]: Il nome della stazione di partenza, come restituito dall'autocompletamento stazione (vedi sotto)
    [STAZIONEARRIVO]: Il nome della stazione di arrivo
    [AR]: Può valere 'A' oppure 'R', la prima se si stanno cerando viaggi di sola andata, la seconda per viaggi a/r
    [DATA]: Data in formato dd/mm/yyyy
    [ORA]: L'ora di partenza in formato hh
    [OFFSET]: Se specificato, ritorna le soluzioni a partire dalla n-esima trovata fino alla n+5-esima. Essenziale per espandere la finestra di ricerca oltre le prime 5 soluzioni ritornate di default, che potrebbero non coprire tutte quelle esistenti nell'ora selezionata
    [ADULTI]/[BAMBINI]: Rispettivamente il numero di adulti o bambini per cui cercare il viaggio
    [DIRECTION]: Può valere solo 'A' se [AR] è 'A', altrimenti vale 'A' oppure 'R' a seconda se si stanno cercando le soluzioni di andata o di ritorno in un viaggio a/r
    [FRECCE]/[REGIONALI]: Booleani, 'true' per cercare solo soluzioni con alta velocità / treni regionali, 'false' altrimenti. Settarli entrambe a true non ha effetto. (Sì, ci ho provato :P)
    [DATARITORNO]/[ORARITORNO]: Questi campi sono omessi se [AR] è 'A', altrimenti sono il duale di [DATA] e [ORA] per il viaggio di ritorno
    [CODICE_CARTAFRECCIA]: Campo opzionale. Se fornito verranno mostrati i prezzi al netto di eventuali promozioni attive per quella specifica cartafreccia. Il codice deve essere valido. Se il parametro viene specificato, va aggiunto in coda all'url '&positions=0', altrimenti restituisce un errore

Query d'esempio: https://www.lefrecce.it/msite/api/solutions?origin=MILANO%20CENTRALE&destination=ROMA%20TERMINI&arflag=A&adate=28/05/2019&atime=17&adultno=1&childno=0&direction=A&frecce=false&onlyRegional=false

### Risposta

Array di max. 5 oggetti con i seguenti campi:

    idsolution: identificatore univoco della soluzione di viaggio
    origin: stazione di partenza
    destination: stazione di arrivo
    direction: 'A' se un viaggio di andata, 'R' altrimenti
    departuretime: ora di partenza, formato timestamp unix in millisecondi
    arrivaltime: ora di arrivo, formato come sopra
    minprice: prezzo più economico disponibile per la soluzione. Vale 0 se la soluzione non è acquistabile
              NOTA: minprice è un float, nonostante i float non debbano **MAI** essere usati per memorizzare valute. Va pertanto troncato alle prime cifre decimali, perchè dopo di esse c'è una sfilza di cifre non significative generate dalle successive approssimazioni della codifica in binario di valori decimali. (Quando l'ho visto volevo cavarmi gli occhi.)
    duration: durata viaggio in formato hh:mm
    changesno: numero di cambi previsti
    bookable: booleano, indica se la soluzione è prenotabile. (Abbastanza inutile)
    saleable: booleano, indica se la solzuione è acquistabile.
    trainlist: array di oggetti che descrivono i treni che fanno parte della soluzione
    (
        trainidentifier: stringa con codice e tipolgia del treno
        trainacronym: stringa con tipologia del treno abbreviata (ex: FR per FRECCIAROSSA)
        traintype: tipologia del treno ancora più abbreviata, spesso è la lettera iniziale di trainacronym
    )
    
<br/><br/>
## Autocompletamento stazione

Questa query restituisce le prime cinque stazioni che iniziano con le lettere passate come parametro

**GET:** https://www.lefrecce.it/msite/api/geolocations/locations?name=[INIZIALE]

    [INIZIALE]: stringa con i caratteri iniziali della stazione

### Risposta

Array di max. 5 oggetti con i seguenti campi:

    name: stringa contenente il nome completo della stazione. E' quello che va usato per lanciare la query sovrastante
    id: l'id stazione (inutile al momento)
    geographicCoordinates: è stato aggiunto di recente, in teoria dovrebbe contenere le coordinate, in realtà è sempre null. (?)

<br/><br/>
## Dettagli soluzione

Con questa chiamata si ottengono i dettagli su treni che compongono una soluzione.
**ATTENZIONE:** Funziona solo se la richiesta viene effetuata da un client che abbia già aperto una sessione con il sito, ad esempio facendo una ricerca soluzioni. Non può pertanto essere usata come prima richiesta verso il server. A questo proposito, assicurarsi che i cookie siano abilitati e condivisi tra le richieste, in modo che quelli che settati vengano poi inviati al server nelle successive

**GET:** https://www.lefrecce.it/msite/api/solutions/[IDSOLUTION]/details

    [IDSOLUTION]: L'ID soluzione restituito dalla ricerca soluzioni

### Risposta

Array di oggetti - tanti quanti i treni della soluzione - con i seguenti campi:

    idsolution: l'id soluzione cercato
    direction: 'A' oppure 'R'. Probabilmente l'idsolution viene generato anche tenendo conto del viaggio di andata/ritorno
    trainidentifier: stringa con codice e tipolgia del treno
    trainacronym: stringa con tipologia del treno abbreviata (ex: FR per FRECCIAROSSA)
    departuretime: ora di partenza, formato timestamp unix in millisecondi
    arrivaltime: ora di arrivo, formato come sopra
    departurestation: stazione di partenza singolo treno
    arrivalstation: stazione di arrivo singolo treno
    duration: durata viaggio su singolo treno
    stoplist: array di oggetti rappresentanti le fermate effettuate tra departurestation e arrivalstation
    (
        stationname: stringa con il nome stazione
        arrivaltime: orario di arrivo previsto, in formato ISO date (Fare tutto o in timestamp o in iso era difficile..) Null se è il primo oggetto in stoplist
        departuretime: orario di ripartenza previsto, formato come sopra. Null se è l'ultimo oggetto in stoplist
    )
    servicelist: array di oggetti rappresentanti i servizi disponibili a bordo treno (classe, ristorante, bici al seguito ecc)
    (
        servicedesc: stringa con la descrizione del servizio
        imagedata: icona del servizio codificata in base64
        imagetype: formato immagine rappresentato da imagedata
    )

<br/><br/>
## Dettagli soluzione #2

Restituisce gli stessi dati di [/details](#dettagli-soluzione), omettendo stoplist e servicelist dalla risposta. Utile per risparmiare traffico dati se tali oggetti sono inutili.
**ATTENZIONE:** Funziona solo se la richiesta viene effetuata da un client che abbia già aperto una sessione con il sito, ad esempio facendo una ricerca soluzioni. Non può pertanto essere usata come prima richiesta verso il server. A questo proposito, assicurarsi che i cookie siano abilitati e condivisi tra le richieste, in modo che quelli che settati vengano poi inviati al server nelle successive

**GET:** https://www.lefrecce.it/msite/api/solutions/[IDSOLUTION]/info

    [IDSOLUTION]: L'ID soluzione restituito dalla ricerca soluzioni

<br/><br/>
## Dettaglio prezzi - Standard

Restituisce le opzioni d'acquisto standard della soluzione. Per l'elenco completo delle opzioni usare [/customizedoffers](#dettaglio-prezzi---customized)

**GET:** https://www.lefrecce.it/msite/api/solutions/[IDSOLUTION]/standardoffers[?codeFiltered=true]

    [IDSOLUTION]: L'ID soluzione restituito dalla ricerca soluzioni
    ?codeFiltered=true: se aggiunto all'url, e se avete avviato la ricerca soluzioni specificando il codice cartafreccia, toglie tutte le offerte che sa già non essere  usufruibili con quella specifica cartafreccia

### Risposta

Oggetto con i seguenti campi:

    idsolution: l'id della soluzione
    leglist: array di oggetti contenenti i dati sui singoli treni/gruppi di treni (vedi nota sotto questa sezione) che compongono il viaggio
    (
        departurestation: stazione di partenza del treno
        arrivalstation: stazione di arrivo del treno
        departuretime: orario di partenza in formato ISO date
        arrivaltime: orario di arrivo, formato come sopra
        segments: array di oggetti, vedi nota sotto questa sezione
        (
            departurestation: stazione di partenza del treno
            arrivalstation: stazione di arrivo del treno
            departuretime: orario di partenza in formato ISO date
            arrivaltime: orario di arrivo, formato come sopra
            trainidentifier: stringa con codice e tipolgia del treno
            trainacronym: stringa con tipologia del treno abbreviata (ex: FR per FRECCIAROSSA)
        )
        servicelist: array di oggetti, tanti quante le classi di servizio della soluzione
        (
            name: tipo di classe (1°, 2°, business, excetuive...)
            subservicelist: se la classe ha delle sottoclassi questo elenco viene popolato con un array analogo a servicelist e offerlist viene spostata qui, dover fornisce i prezzi per ogni sottoclasse
            offerlist: lista delle offerte/convenzioni con le quali viene calcolato il prezzo per la specifica classe. In /standardoffers è spesso lunga 1
            (
                name: nome dell'offerta (ordinaria, flex, convenzioni studenti, ...)
                available: numero di posti ancora disponibili per questa offerta. Se il biglietto non assegna uno specifico posto a sedere il campo vale 32767 (valore positivo massimo memorizzabile in un signed int a 16 bit)
                message: stringa che descrive le condizioni dell'offerta
                price: prezzo dell'offerta per la specifica classe
                points: punti ottenuti dall'acquisto
                saleable: booleano, indica se l'offerta è ancora vendibile
            )
        )
    )


**Nota**: treni **consecutivi** con le stesse classi di servizio vengono raggruppati nello stesso oggetto `leglist`, più specificamente vengono immagazzinati come oggetti nell'array `segments`. Ad esempio una soluzione composta da un regionale, un regionale veloce ed un frecciarossa, con i due regionali aventi le stesse classi acquistabili, avrà `leglist` lunga 2 e i due treni regionali vengono descritti da un unico oggetto, `leglist[0]` che avrà `segments` lungo 2, mettendo così in comune l'array 'servicelist'. 
Al contrario una soluzione analoga riordinata in regionale->frecciarossa->regionale veloce avrà 3 oggetti in `leglist`, ciascuno rappresentante un treno a tutti gli effetti e con `segments` lungo 1. Ciò rispecchia la procedura d'acquisto, dove se si verifica una situazione come nel caso 1 il sito non lascia scegliere le classi per i due regionali indipendentemente l'uno dall'altro.

Se volete quindi sapere il numero effettivo di treni che compongono la soluzione, gestendo anche questi casi particolari, basta sommare la lunghezza di tutti i `segments` nella risposta.

<br/><br/>
## Dettaglio prezzi - Customized

Restituisce una risposta analoga a [/standardoffers](#dettaglio-prezzi---standard), con tutte le possibili offerte acquistabili.

**GET:** https://www.lefrecce.it/msite/api/solutions/[IDSOLUTION]/customizedoffers

### Risposta

Come [/standardoffers](#dettaglio-prezzi---standard), senza però il campo `saleable` in `offerlist` e senza `subservicelist`, i sottoservizi sono elencati alla pari dei servizi principali.

<br/><br/>
## Login area personale

Richiesta per loggarsi nel sito. Le richieste successive a questa verranno effettuate come utente loggato.

**POST:** https://www.lefrecce.it/msite/api/users/login

**Content-Type:** `application/x-www-form-urlencoded`

**POST data:**

        j_username: [USERNAME]
        j_password: [PASSWORD]

### Risposta

Nessun dato, la risposta semplicemente setta i cookie per tenere attiva la sessione loggata.
Se le credenziali sono errate il server reindirizza, attraverso un redirect 302 (moved temporarily) all'url https://www.lefrecce.it/msite/authenticationExpired, che a sua volta ritorna un errore 401 (unauthorized)

<br/><br/>
## Logout

Per sloggarsi basta un post senza alcun parametro al seguente indirizzo.

**POST:** https://www.lefrecce.it/msite/ibm_security_logout

**POST data:**

    Content-Type: application/x-www-form-urlencoded

<br/><br/>
## Dettagli account

Restituisce i dettagli associati all'account con cui si è loggati. Occorre prima effettuare la chiamata di login.

**GET:** https://www.lefrecce.it/msite/api/users/profile

### Risposta

Oggetto con i seguenti campi:

    name: nome utente
    surname: cognome utente
    email: email utente
    cfcode: codice personale cartafreccia
    nextcftype: il prossimo livello di cartafreccia che verrà raggiunto (Argento, Oro o Platino)
    cftype: tipo di circuito utilizzato dalla cartafreccia (ex. Cartasi)
    points: saldo punti cartafreccia
    mobile: numero di telefono utente
    birthdate: data di nascita in formato dd/mm/yyyy

<br/><br/>
## Elenco acquisti

Restituisce i viaggi acquistati in un determinato lasso di tempo dal profilo con cui si è loggati. Occorre prima effettuare la chiamata di login.

**GET:** https://www.lefrecce.it/msite/api/users/purchases?finalized=true&datefrom=[DATAINIZIO]&dateto=[DATAFINE]&searchbydeparture=[SEARCH]

    [DATAINIZIO]/[DATAFINE]: la data iniziale/finale del lasso di tempo in formato dd/mm/yyyy
    [SEARCH]: booleano, se omesso vale true di default. Se true cerca gli acquisti in base alla data del viaggio, se false cerca in base alla data di acquisto

### Risposta

Array di oggetti, tanti quanti i viaggi trovati dell'intervallo specificato, con i seguenti campi:

    idsales: stringa con l'id dell'acquisto (NON è l'id soluzione)
    traveldescription: stringa formattata come: "<stazione partenza> (<orario>) - <stazione arrivo> (<orario>)
    purchasedate: data e ora di acquisto in formato ISO date
    departureDatetime: data e ora di partenza del primo treno del viaggio in formato ISO date
    departuredate: come sopra, ma senza l'ora (se l'acquisto è un abbonamento solo questo campo dei due ha valore)
    arrivalDatetime: data e ora di arrivo dell'ultimo treno del viaggio in formato ISO date
    type: stringa con il tipo di acquisto (biglietto/abbonamento/...)
    status: stringa con lo stato dell'acquisto. Di solito vale "acquistato", probabilmente per distinguere i viaggi prenotati da quelli già pagati
    channel: il mezzo con cui si è comprato il biglietto, ad esempio "Internet B2C" se comprato attraverso trenitalia.com desktop, "Mobile" se comprato attraverso il sito mobile ecc.
    showmore: booleano, indica se sono disponibili i dettagli dell'acquisto (vedi sotto)
    pnr: il pnr dell'acquisto, se esiste
    tsid: acronimo di travel sale id, è necessario per il download del biglietto (vedi sotto). Spesso vale 1


<br/><br/>
## Dettaglio acquisto

Restituisce i dettagli di un singolo acquisto, se questo ha "showmore" settato a true nell'elenco acquisti. In caso contrario restituisce un errore

**GET:** https://www.lefrecce.it/msite/api/users/sales/[IDSALES]

    [IDSALES]: l'idsales restituito dall'elenco acquisti

### Risposta

Oggetto con i seguenti campi:

    idsales: stringa con l'idsales dell'acquisto
    pdfallowed: booleano, indica se è possibile scaricare il biglietto in pdf (vedi sotto)
    totalprice: prezzo totale dell'acquisto
    email: email dell'account che ha eseguito l'acquisto
    odlist: array di oggetti contenenti i vari viaggi associati all'acquisto(tipicamente ha lunghezza 1 per viaggi normali e 2 per a/r
    (
        origin: stringa con la stazione di partenza
        destination: stringa con la stazione d'arrivo
        deptime: stringa con data e ora di partenza in formato ISO date
        arrtime: come sopra, orario d'arrivo invece di partenza
        adultno: numero di adulti tra i passeggeri
        childno: numero di bambini tra i passeggeri
        direction: 'A' se un viaggio di andata, 'R' altrimenti
        price: prezzo del singolo viaggio
        tsid: travel sale id del singolo viaggio, serve per il download del biglietto (vedi sotto)
        availoperations: oggetto che indica le operazioni effettuabili sul biglietto (cambio, rimborso..). Ogni campo vale true o false, non sto a elencarli dato che i loro nomi si spiegano da sè :)
        leglist: array di oggetti contenenti i dati sui singoli treni che compongono il viaggio.
        (
            traveldata: oggetto con i seguenti campi:
                origin: stazione di partenza del treno
                destination: stazione di arrivo del treno
                departuretime: orario di partenza in formato unix timestamp in millisecondi
                arrivaltime: orario di arrivo, formato come sopra
                trainidentifier: codice del treno
            legprice: costo del pezzo di tratta percorsa su questo treno
            pnr: pnr del biglietto per questo treno
            passengerlist: array di oggetti contenenti i dati dei passeggeri di questo treno
            (
                cfcode: codice cartafreccia del passeggero
                name: nome
                surname: cognome
                service: classe di servizio
                offer: tipo di offerta usata per calcolare il prezzo (ordinaria, cartafreccia young/senior, convenzioni per studenti...
                price: prezzo della tratta sul singolo treno per singola persona (eh, array annidati...)
                points: punti cartafreccia garantiti da questa tratta
            )
        )
    )

**Nota**: treni **consecutivi** con le stesse classi di servizio vengono raggruppati nello stesso oggetto `leglist`. Ad esempio una soluzione composta da un regionale, un regionale veloce ed un frecciarossa, con i due regionali aventi le stesse classi acquistabili, avrà `leglist` lunga 2 e i due treni regionali vengono descritti da un unico oggetto, mentre una soluzione analoga riordinata in regionale->frecciarossa->regionale veloce avrà 3 oggetti, ciascuno con un treno, in `leglist`. Ciò rispecchia la procedura d'acquisto, dove se si verifica una situazione come nel caso 1 il sito non lascia scegliere le classi per i due regionali indipendentemente l'uno dall'altro.

<br/><br/>
## Download del biglietto in pdf

Per scaricare il biglietto è necessario seguire questa procedura: una volta ottenuto l'idsales dall'elenco acquisti effettuare la richiesta di dettaglio. Una volta completata il file pdf sarà disponibile per breve tempo all'url

**GET:** https://www.lefrecce.it/msite/api/users/sales/[IDSALES]/travel?lang=it&tsid=[TSID]

Il `TSID` identifica il biglietto che volete scaricare tra i vari associati all'acquisto. Se è un acquisto semplice e il biglietto è unico `TSID` vale 1. 

Normalmente il sito mobile non fa scaricare i biglietti degli abbonamenti poichè essi hanno sempre il campo showmore settato a false, di conseguenza la richiesta di dettaglio fallisce. Nonostante ciò ho scoperto che il backend prima di dare errore carica comunque all'url qui sopra il pdf, quindi potete benissimo scaricare il biglietto ignorando il campo showmore. (Come abbia fatto io a capirlo ma non chi ha lavorato al sito ufficiale rimane un mistero)
**Aggiornamento (30/11/2018):** Sembrano avere risolto questo problema (che l'abbiano notato leggendo qui?), ora gli abbonamenti hanno 'showmore:true' e la richiesta di dettaglio funziona correttamente

Se lavorate con librerie http a basso livello (tipo quelle per il C++) il nome del file che state scaricando si può estrarre dall'attributo 'Content-Disposition' negli header della risposta

<br/><br/>
## Elenco stazioni

Ho aggiunto nei file della repo un dump delle stazioni compatibile con il sistema lefrecce completo di coordinate gps. Non posso grarantirne la completezza, in quanto l'ho ricavato prendendo un dump delle coordinate da Viaggiatreno, che però ha molti nomi delle stazioni leggermente diversi da quelli che usa lefrecce.it (e quindi incompatibili), quindi ho dovuto fare un merge tra l'elenco stazioni di quest'ultimo (che già avevo) e quello di Viaggiatreno. Essendo 4000 stazioni la "conversione" dei nomi l'ha fatta uno script Python con un po' di fuzzy logic per matchare le stringhe simili, se invece non trovava stazioni compatibli le toglieva dall'elenco, tant'è che il file con le coordinate ha un migliaio di stazioni in meno.

L'elenco ufficiale senza coordinate è comunque scaricabile qui: https://www.trenitalia.com/content/dam/tcom/config/stationList.json