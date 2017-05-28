
Qualche dato sulle api usate dal sito mobile di Trenitalia per cercare i viaggi. Tutte le risposte dell'api sono in formato json, i campi di cui non sono riuscito a capire l'utilizzo sono stati omessi.

## Ricerca soluzioni di viaggio
L'url per cercare soluzioni di viaggio è:

**GET:** https://www.lefrecce.it/msite/api/solutions?origin=[STAZIONEPARTENZA]&destination=[STAZIONEARRIVO]&arflag=[AR]&adate=[DATA]&atime=[ORA]&adultno=[ADULTI]&childno=[BAMBINI]&direction=[DIREZIONE]&frecce=[FRECCE]&onlyRegional=[REGIONALI]&rdate=[DATARITORNO]&rtime=[ORARITORNO]&codeList=[CODICE CARTAFRECCIA]

I formati dei parametri sono i seguenti:

    [STAZIONEPARTENZA]: Il nome della stazione di partenza, come restituito dall'autocompletamento stazione (vedi sotto)
    [STAZIONEARRIVO]: Il nome della stazione di arrivo
    [AR]: Può valere 'A' oppure 'R', la prima se si stanno cerando viaggi di sola andata, la seconda per viaggi a/r
    [DATA]: Data in formato dd/mm/yyyy
    [ORA]: L'ora di partenza in formato hh
    [ADULTI]/[BAMBINI]: Rispettivamente il numero di adulti o bambini per cui cercare il viaggio
    [DIRECTION]: Può valere solo 'A' se [AR] è 'A', altrimenti vale 'A' oppure 'R' a seconda se si stanno cercando le soluzioni di andata o di ritorno in un viaggio a/r
    [FRECCE]/[REGIONALI]: Booleani, 'true' per cercare solo soluzioni con alta velocità / treni regionali, 'false' altrimenti. Settarli entrambe a true non ha effetto. (Sì, ci ho provato :P)
    [DATARITORNO]/[ORARITORNO]: Questi campi sono omessi se [AR] è 'A', altrimenti sono il duale di [DATA] e [ORA] per il viaggio di ritorno
    [CODICE CARTAFRECCIA]: Campo opzionale. Se fornito verranno mostrati i prezzi al netto di eventuali promozioni attive per quella specifica cartafreccia. Il codice deve essere valido.

Query d'esempio: https://www.lefrecce.it/msite/api/solutions?origin=MILANO%20CENTRALE&destination=ROMA%20TERMINI&arflag=A&adate=28/05/2017&atime=17&adultno=1&childno=0&direction=A&frecce=false&onlyRegional=false

### Risposta

Array di oggetti con i seguenti campi:

    idsolution: identificatore univoco della soluzione di viaggio
    origin: stazione di partenza
    destination: stazione di arrivo
    direction: 'A' se un viaggio di andata, 'R' altrimenti
    departuretime: ora di partenza, formato timestamp unix in millisecondi
    arrivaltime: ora di arrivo, formato come sopra
    minprice: prezzo più economico disponibile per la soluzione. Vale 0 se la soluzione non è acquistabile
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
    

## Autocompletamento stazione

Questa query restituisce le prime cinque stazioni che iniziano con le lettere passate come parametro

**GET:** https://www.lefrecce.it/msite/api/users/geolocations/locations?name=[INIZIALE]

    [INIZIALE]: stringa con i caratteri iniziali della stazione

### Risposta

Array di oggetti con i seguenti campi:

    name: stringa contenente il nome completo della stazione. E' quello che va usato per lanciare la query sovrastante
    id: l'id stazione (inutile al momento)
    geographicCoordinates: è stato aggiunto di recente, in teoria dovrebbe contenere le coordinate, in realtà è sempre null. (?)

**Work in progress..**