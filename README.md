# 📚 Bibliobooks

Bibliobooks è l'applicazione per tutti gli amanti della lettura, indecisi o insicuri su che libro comprare. Permette di scorrere un catalogo di libri e, scegliendo il piano mensile (che prevede un numero di libri e, in base a quello, il costo), di ricevere a casa un numero di libri "segreti", scelti in base ai propri gusti, da restituire alla fine del mese. Se un libro piace, si può pagarne il prezzo pieno e tenerlo.

## Il progetto in breve

- Un utente, per registrarsi, inserisce i suoi dati personali.
- Nella home sono presenti i libri da visualizzare.
- Un utente loggato può scorrere il catalogo di libri e selezionare quelli che ha già letto.
- Il profilo di un libro contiene titolo, autore, genere e trama.
- Si crea una lista di libri letti in cui è possibile lasciare una recensione.
- Un utente loggato inserisce i suoi generi preferiti ed eventualmente gli autori.
- Un utente sceglie il piano che più lo rispecchia (2 libri al mese, 3 libri al mese ecc.).
- L'utente riceve a casa i libri a "sorpresa", scelti in base alle sue preferenze.
- Entro la scadenza (30 giorni dalla consegna) deve restituirli oppure può pagare il prezzo pieno del libro e tenerlo.
- Se i libri vengono restituiti danneggiati arriverà una multa da pagare in base al tipo di danno.
- Se i libri non vengono restituiti in tempo arriveranno delle multe da pagare ogni tot di tempo.
- Un utente non loggato può scrollare il catalogo di libri.
- A ogni ordine l'utente paga una cauzione, che gli viene restituita dopo il rientro dei libri e i controlli sul loro stato.
- Se il pagamento dell'abbonamento non va a buon fine, il servizio viene sospeso fino al pagamento successivo.

### Attori

- **Visitatore**: Utente non loggato: può registrarsi, fare login e scorrere il catalogo.
- **Utente**: Utente registrato e loggato: gestisce profilo, preferenze, libri letti, recensioni e piano.
- **Utente abbonato**: Specializzazione di Utente (vedi definizione sotto): riceve i libri, li restituisce o li acquista, paga multe e cauzione, può disdire.
- **Admin**: Gestisce catalogo, spedizioni, scadenze, restituzioni, danni e smarrimenti.
- **Sistema**: Attore automatico: seleziona i libri a sorpresa, calcola le multe, rileva i ritardi, sospende e riattiva il servizio, invia notifiche, anonimizza gli account.

## Funzionalità e criteri pesati

### Elenco delle funzionalità

- **F1 – Registrazione e login utente** (Visitatore / Utente)
- **F2 – Scelta e modifica del piano di ricezione dei libri** (Utente)
- **F3 – Selezione e invio mensile dei libri a sorpresa, consegna e restituzione** (Admin / Sistema)
- **F4 – Scorrere il catalogo e vedere il profilo di un libro** (Visitatore / Utente)
- **F5 – Calcolo della scadenza di restituzione** (Admin)
- **F6 – Multe: segnalazione di danno/perdita (admin) e calcolo automatico (algoritmo)** (Admin / Sistema)
- **F7 – Pagamento e restituzione della cauzione, acquisto del libro** (Utente abbonato / Sistema)
- **F8 – Sospensione del servizio in caso di pagamento fallito** (Sistema)
- **F9 – Inserire generi e autori preferiti** (Utente)
- **F10 – Inserire / modificare / eliminare libri** (Admin)
- **F11 – Lista dei libri già letti e recensioni (per l'algoritmo dell'app)** (Utente)
- **F12 – Disdetta dell'abbonamento e cancellazione dei dati (GDPR)** (Utente abbonato / Utente)

### I 3 criteri e i pesi

Ogni funzionalità è valutata da **1 (basso) a 5 (alto)** su tre criteri. Il punteggio finale è la media pesata.

- **V – Valore per l'utente** (peso 40%): Quanto la funzionalità serve all'utente e rende utile l'app.
- **B – Importanza per il modello di business** (peso 35%): Quanto è indispensabile perché il servizio funzioni e regga economicamente.
- **S – Semplicità di sviluppo** (peso 25%): Quanto è facile da realizzare (5 = molto semplice, 1 = molto complessa).

**Punteggio = 0,40·V + 0,35·B + 0,25·S**

### Tabella di valutazione

- **F1 Registrazione e login**: V 5, B 5, S 4, punteggio **4,75**, priorità 1
- **F2 Scelta del piano**: V 5, B 5, S 3, punteggio **4,50**, priorità 2
- **F3 Selezione e invio mensile dei libri**: V 5, B 5, S 2, punteggio **4,25**, priorità 3
- **F7 Cauzione, pagamenti, acquisto**: V 3, B 5, S 3, punteggio **3,70**, priorità 4
- **F4 Catalogo e profilo libro**: V 4, B 3, S 4, punteggio **3,65**, priorità 5
- **F5 Calcolo scadenza libri**: V 3, B 4, S 4, punteggio **3,60**, priorità 6
- **F6 Multe**: V 3, B 5, S 2, punteggio **3,45**, priorità 7
- **F8 Sospensione per pagamento fallito**: V 3, B 4, S 3, punteggio **3,35**, priorità 8
- **F9 Preferenze (generi e autori)**: V 3, B 3, S 4, punteggio **3,25**, priorità 9
- **F10 Gestione libri (admin)**: V 2, B 4, S 4, punteggio **3,20**, priorità 10
- **F11 Libri letti e recensioni**: V 3, B 3, S 3, punteggio **3,00**, priorità 11
- **F12 Disdetta e cancellazione dati**: V 2, B 3, S 3, punteggio **2,60**, priorità 12

**MVP consigliato:** F1, F10, F4, F2, F3, F5, F7, F6. Poi F8, F9, F11, F12.

## Casi d'uso

Casi d'uso elencati per attore, con le relazioni di inclusione e di estensione tra casi d'uso.

### Utente, catalogo e recensioni

- **Visitatore**: Registrarsi; Effettuare login; Visualizzare catalogo.
- **Utente**: Visualizzare catalogo; Modificare dati personali; Gestire preferenze; Segnare libro come letto; Consultare lista libri letti; Lasciare recensione; Visualizzare proprie recensioni; Modificare recensione.
- **Admin**: Inserire libro; Modificare libro; Eliminare libro.

Relazioni tra casi d'uso:

- **Visualizzare catalogo** include *Visualizzare dettagli libro*.
- **Gestire preferenze** include *Inserire generi preferiti*.
- **Gestire preferenze** include *Inserire autori preferiti*.

### Abbonamento, spedizione e multe

- **Utente**: Scegliere piano; Modificare piano.
- **Utente abbonato**: Ricevere libri a sorpresa; Restituire libri; Acquistare libro ricevuto; Visualizzare multe; Pagare multa.
- **Admin**: Gestire invio mensile; Calcolare data di scadenza; Registrare restituzione; Segnalare libro danneggiato; Segnalare libro perso.
- **Sistema**: Rilevare ritardo restituzione; Calcolare multa.

Relazioni tra casi d'uso:

- **Utente abbonato** è una specializzazione di **Utente**.
- **Scegliere piano** include *Visualizzare piani disponibili*.
- **Modificare piano** include *Visualizzare piano attivo*.
- **Ricevere libri a sorpresa** include *Gestire invio mensile*.
- **Gestire invio mensile** include *Calcolare data di scadenza*.
- **Restituire libri** include *Registrare restituzione*.
- **Acquistare libro ricevuto** estende *Restituire libri*.
- **Segnalare libro danneggiato** estende *Registrare restituzione*.
- **Segnalare libro danneggiato** include *Calcolare multa*.
- **Segnalare libro perso** include *Calcolare multa*.
- **Rilevare ritardo restituzione** include *Calcolare multa*.

### Cauzione, pagamenti, sospensione, disdetta e cancellazione dei dati

Questo gruppo rappresenta ciò che i requisiti prevedono ma i due gruppi precedenti non mostravano: cauzione, pagamento dell'abbonamento, sospensione, notifiche, disdetta, cancellazione dei dati e selezione dei libri a sorpresa. Il primo pagamento avviene durante la scelta del piano, quindi è svolto da un Utente non ancora abbonato.

- **Utente**: Scegliere piano; Pagare abbonamento mensile; Richiedere cancellazione dati.
- **Utente abbonato**: Pagare cauzione; Disdire abbonamento; Ricevere notifiche.
- **Admin**: Registrare restituzione; Gestire invio mensile.
- **Sistema**: Selezionare libri a sorpresa; Sospendere servizio; Riattivare servizio; Anonimizzare account.

Relazioni tra casi d'uso:

- **Scegliere piano** include *Pagare abbonamento mensile*.
- **Richiedere cancellazione dati** include *Anonimizzare account*.
- **Utente abbonato** è una specializzazione di **Utente**.
- **Registrare restituzione** include *Controllare stato dei libri*.
- **Registrare restituzione** include *Restituire cauzione*.
- **Trattenere multe dalla cauzione** estende *Restituire cauzione*.
- **Gestire invio mensile** include *Selezionare libri a sorpresa*.
- **Sospendere servizio** include *Inviare notifica*.
- **Calcolare multa** include *Inviare notifica*.

## User stories

### Utente e account
- **US1 – Registrazione utente.** Come utente non registrato, voglio poter inserire i miei dati personali per registrarmi, così da poter accedere a tutte le funzionalità dell'applicazione.
- **US2 – Login utente.** Come utente registrato, voglio poter effettuare il login, così da poter accedere al mio account e alle mie funzionalità personalizzate.
- **US19 – Modifica dei propri dati personali.** Come utente loggato, voglio poter modificare i miei dati personali, così da mantenere sempre aggiornate le mie informazioni.
- **US38 – Cancellazione dei dati personali.** Come utente, voglio poter chiedere la cancellazione dei miei dati personali, così da esercitare il mio diritto alla cancellazione; i dati contabili restano solo in forma anonima.

### Catalogo, libri letti e recensioni
- **US3 – Visualizzazione catalogo.** Come utente, anche non autenticato, voglio poter scorrere il catalogo dei libri disponibili, così da poter vedere quali libri sono presenti nell'applicazione.
- **US4 – Visualizzazione dettagli libro.** Come utente, voglio poter visualizzare le informazioni di un libro, così da poter conoscere titolo, autore, genere e trama prima di decidere se leggerlo.
- **US5 – Segnalazione libro già letto.** Come utente loggato, voglio poter selezionare un libro come già letto, così da poterlo aggiungere alla mia lista dei libri letti ed evitare di riceverlo nuovamente.
- **US6 – Creazione lista libri letti.** Come utente loggato, voglio avere una lista dei libri che ho già letto, così da poterla consultare e aggiornare in qualsiasi momento.
- **US7 – Recensione di un libro letto.** Come utente loggato, voglio poter lasciare una breve recensione su un libro già letto, così da poter contribuire all'algoritmo dell'app e condividere la mia opinione.
- **US8 – Visualizzazione e modifica delle proprie recensioni.** Come utente loggato, voglio poter visualizzare le recensioni che ho lasciato, così da poterle consultare e, se necessario, modificarle.

### Preferenze
- **US9 – Inserimento generi preferiti.** Come utente loggato, voglio poter inserire e modificare i miei generi preferiti, così da ricevere libri più adatti ai miei gusti.
- **US10 – Inserimento autori preferiti.** Come utente loggato, voglio poter inserire e modificare i miei autori preferiti, così da ricevere suggerimenti e libri più in linea con le mie preferenze.
- **US29 – Gestione delle preferenze.** Come utente loggato, voglio poter gestire le mie preferenze di generi e autori, così da migliorare la selezione dei libri che ricevo.

### Abbonamento e libri a sorpresa
- **US11 – Scelta del piano di abbonamento.** Come utente loggato, voglio poter scegliere il piano di abbonamento che più mi rispecchia, così da ricevere a casa il numero di libri desiderato ogni mese.
- **US12 – Visualizzazione dei piani disponibili.** Come utente loggato, voglio poter visualizzare i piani disponibili, così da poter confrontare le opzioni e scegliere quello più adatto a me.
- **US13 – Modifica del piano di abbonamento.** Come utente loggato, voglio poter modificare il mio piano di abbonamento, così da poter adattare il servizio alle mie esigenze nel tempo.
- **US14 – Visualizzazione del piano attivo.** Come utente loggato, voglio poter visualizzare il mio piano attivo, così da sapere sempre quali sono le condizioni del mio abbonamento.
- **US15 – Ricezione dei libri a sorpresa.** Come utente abbonato, voglio ricevere a casa i libri a "sorpresa" ogni mese, così da scoprire nuove letture scelte in base alle mie preferenze.
- **US16 – Restituzione dei libri.** Come utente abbonato, voglio poter restituire i libri entro la scadenza, così da poter ricevere nuovi libri il mese successivo.
- **US17 – Acquisto dei libri ricevuti.** Come utente abbonato, voglio poter pagare il prezzo pieno di un libro ricevuto e tenerlo, così da poterlo aggiungere alla mia collezione personale.
- **US37 – Disdetta dell'abbonamento.** Come utente abbonato, voglio poter disdire il mio abbonamento, così da non ricevere nuovi ordini né nuovi addebiti, restituendo comunque i libri già ricevuti.

### Multe, cauzione e pagamenti
- **US18 – Visualizzazione delle multe.** Come utente abbonato, voglio poter visualizzare le multe a mio carico, così da essere informato di eventuali costi aggiuntivi.
- **US30 – Pagamento delle multe.** Come utente abbonato, voglio poter pagare le multe a mio carico, così da regolarizzare la mia posizione e continuare a usare il servizio.
- **US31 – Pagamento della cauzione.** Come utente abbonato, voglio poter pagare una cauzione a ogni ordine, così da poter ricevere i libri.
- **US32 – Restituzione della cauzione.** Come utente abbonato, voglio che la cauzione mi venga restituita dopo il rientro dei libri e i controlli sul loro stato, così da recuperare la somma versata, al netto di eventuali multe.
- **US33 – Notifica della multa.** Come utente abbonato, voglio ricevere una notifica con motivazione e importo di ogni multa applicata, così da capire perché mi viene addebitata.
- **US35 – Avviso di sospensione.** Come utente abbonato, voglio essere avvisato se il pagamento fallisce e il servizio viene sospeso, così da poter regolarizzare il pagamento.

### Amministratore
- **US20 – Inserimento di un nuovo libro.** Come amministratore, voglio poter inserire nuovi libri nel catalogo, così da ampliare l'offerta disponibile agli utenti.
- **US21 – Modifica dei dati di un libro.** Come amministratore, voglio poter modificare i dati di un libro, così da mantenere corrette e aggiornate le informazioni del catalogo.
- **US22 – Eliminazione di un libro.** Come amministratore, voglio poter eliminare un libro dal catalogo, così da rimuovere titoli non più disponibili o non più adatti.
- **US23 – Segnalazione di un libro danneggiato.** Come amministratore, voglio poter segnalare un libro come danneggiato, così da poter applicare la multa prevista in base al tipo di danno.
- **US24 – Segnalazione di un libro perso/non restituito.** Come amministratore, voglio poter segnalare un libro come perso o non restituito, così da poter applicare le multe previste.
- **US25 – Calcolo della data di scadenza.** Come amministratore, voglio poter calcolare e registrare la data di scadenza della restituzione dei libri, così da poter gestire correttamente i tempi di restituzione.
- **US26 – Gestione dell'invio mensile dei libri.** Come amministratore, voglio poter gestire l'invio mensile dei libri agli utenti, così da garantire la consegna dei libri a tutti gli abbonati.
- **US27 – Registrazione della restituzione.** Come amministratore, voglio poter registrare la restituzione dei libri, così da tenere traccia di quali libri sono stati restituiti e in che condizioni.

### Sistema
- **US28 – Calcolo delle multe.** Come sistema, voglio calcolare automaticamente eventuali multe per danni, perdite o mancate restituzioni, così da applicare i costi previsti in modo corretto e trasparente.
- **US34 – Sospensione per pagamento fallito.** Come sistema, voglio sospendere il servizio quando il pagamento dell'abbonamento non va a buon fine, così da riattivarlo solo al pagamento successivo.
- **US36 – Selezione dei libri a sorpresa.** Come sistema, voglio selezionare i libri di ogni ordine in base a generi e autori preferiti, libri già letti, recensioni e copie disponibili, senza riproporre libri già letti o già ricevuti, così da rendere le sorprese adatte ai gusti dell'utente.

## Requisiti

### Requisiti funzionali
*Descrivono i servizi, o funzioni, offerti dal sistema (normalmente attivati da input dell'utente).*

**Gestione dell'utente**
- Il sistema deve permettere a un utente di registrarsi inserendo i propri dati personali.
- Il sistema deve permettere a un utente registrato di effettuare il login.
- Il sistema deve permettere all'utente di modificare i propri dati personali.
- Il sistema deve permettere all'utente di inserire e modificare i propri generi preferiti.
- Il sistema deve permettere all'utente di inserire e modificare i propri autori preferiti.

**Catalogo dei libri**
- Il sistema deve permettere a un utente, anche non autenticato, di visualizzare il catalogo dei libri disponibili.
- Il sistema deve permettere all'utente di visualizzare le informazioni di un libro.
- Il sistema deve mostrare, per ogni libro, titolo, autore, genere e trama.
- Il sistema deve permettere a un utente loggato di selezionare un libro come già letto.
- Il sistema deve creare e aggiornare la lista dei libri già letti dell'utente.

**Recensioni**
- Il sistema deve permettere a un utente loggato di lasciare una recensione su un libro già letto.
- Il sistema deve permettere all'utente di visualizzare e modificare le proprie recensioni.
- Il sistema deve associare ogni recensione al relativo utente e libro, ammettendo una sola recensione per libro.

**Abbonamento**
- Il sistema deve permettere all'utente di visualizzare i piani disponibili.
- Il sistema deve permettere all'utente di selezionare un piano di abbonamento.
- Il sistema deve permettere all'utente di modificare il proprio piano, conservando lo storico dei piani sottoscritti.
- Il sistema deve permettere all'utente di visualizzare il proprio piano attivo.
- Il sistema deve consentire un solo abbonamento attivo o sospeso per utente.
- Il sistema deve permettere all'utente abbonato di disdire l'abbonamento.

**Gestione dei libri da parte dell'admin**
- Il sistema deve permettere all'amministratore di inserire nuovi libri.
- Il sistema deve permettere all'amministratore di modificare i dati di un libro.
- Il sistema deve permettere all'amministratore di eliminare un libro dal catalogo (disattivandolo, senza perdere lo storico degli ordini).
- Il sistema deve permettere all'amministratore di segnalare un libro come danneggiato.
- Il sistema deve permettere all'amministratore di segnalare un libro come perso/non restituito.
- Il sistema deve calcolare e registrare la data di scadenza della restituzione (data di consegna più 30 giorni).

**Selezione, spedizione e restituzione**
- Il sistema deve selezionare i libri a sorpresa in base a generi e autori preferiti, libri già letti, recensioni e copie disponibili.
- Il sistema non deve proporre libri già letti dall'utente né già ricevuti in ordini precedenti.
- Il sistema deve permettere di gestire l'invio mensile dei libri agli utenti.
- Il sistema non deve generare un nuovo ordine finché l'utente ha un ordine non chiuso.
- Il sistema deve permettere all'amministratore di registrare la restituzione dei libri.
- Il sistema deve calcolare eventuali multe.
- Il sistema deve permettere all'utente abbonato di visualizzare le multe a proprio carico.
- Il sistema deve permettere all'utente abbonato di acquistare a prezzo pieno un libro ricevuto, che in tal caso non va restituito.
- Il sistema deve permettere a un utente sospeso o disdetto di restituire i libri e pagare le multe residue.

**Multe**
- Il sistema deve calcolare automaticamente le multe per ritardo, danneggiamento e perdita.
- Il sistema deve calcolare la multa di ritardo a intervalli di tempo regolari (frequenza configurabile) a partire dalla data di scadenza.
- Il sistema deve calcolare l'importo delle multe in base al libro coinvolto (ad esempio il suo prezzo) e al tipo di danno segnalato dall'amministratore.
- Il sistema deve considerare perso un libro non restituito dopo 30 giorni dalla data di scadenza e applicare la multa prevista per la perdita.
- Il sistema deve fare in modo che il totale delle multe per una singola copia non superi il prezzo del libro.
- Il sistema deve notificare all'utente la multa applicata, con motivazione e importo.
- Il sistema deve permettere all'utente di pagare le multe a proprio carico, anche in parte.

**Cauzione**
- Il sistema deve richiedere il pagamento di una cauzione a ogni ordine.
- Il sistema deve restituire la cauzione all'utente dopo la restituzione dei libri e il completamento dei controlli sul loro stato.
- Il sistema deve poter trattenere dalla cauzione l'importo delle multe dovute, restituendo solo l'eventuale differenza.
- Il sistema deve comunicare chiaramente all'utente importo, condizioni e tempi di restituzione della cauzione.

**Pagamenti e sospensione del servizio**
- Il sistema deve sospendere il servizio se il pagamento dell'abbonamento non va a buon fine, fino al successivo pagamento riuscito.
- Il sistema deve informare l'utente del pagamento fallito e dello stato di sospensione.
- Il sistema deve registrare, per ogni pagamento, il tipo, l'esito e, per l'abbonamento, il mese a cui si riferisce.

### Requisiti non funzionali
*Descrivono vincoli sui servizi offerti dal sistema e sullo stesso processo di sviluppo.*

**Sicurezza**
- Le password degli utenti devono essere memorizzate in forma crittograficamente sicura.
- Il sistema deve impedire agli utenti non autorizzati di accedere ai dati personali degli altri utenti.
- Le funzionalità di amministrazione devono essere accessibili soltanto agli utenti con ruolo amministratore.

**Prestazioni**
- Il login deve essere completato in meno di 1 secondo in condizioni normali.
- Il catalogo dei libri deve essere visualizzato entro un tempo massimo definito, ad esempio 2 secondi.

**Usabilità**
- Il sistema deve essere utilizzabile sia da computer sia da dispositivi mobili.
- L'interfaccia deve permettere all'utente di navigare facilmente tra catalogo, libri letti, preferenze e abbonamento.

**Disponibilità e affidabilità**
- Il sistema deve garantire la disponibilità del servizio per la maggior parte del tempo.
- I dati relativi a utenti, abbonamenti, libri e recensioni devono essere salvati senza perdita di informazioni.

### Requisiti di dominio
*Funzionali e non funzionali, riflettono caratteristiche generali del dominio applicativo.*

- Il sistema deve rispettare la normativa vigente in materia di protezione dei dati personali, compresi i principi del GDPR (Regolamento UE 2016/679).
- Il sistema deve raccogliere e trattare i dati personali solo per finalità determinate e legittime, fornendo agli utenti le informazioni previste dalla normativa.
- Il sistema deve permettere agli utenti di esercitare i diritti previsti dalla normativa sulla protezione dei dati personali, come accesso, rettifica e, nei casi previsti, cancellazione dei propri dati.
- La cancellazione dei dati di un utente deve avvenire per anonimizzazione, conservando in forma non riconducibile alla persona i dati contabili (ordini, pagamenti, multe) che devono essere mantenuti per obblighi di legge.
- Il sistema deve adottare misure adeguate per garantire la sicurezza dei dati personali.
- Se l'applicazione utilizza pagamenti online, il sistema deve rispettare la normativa applicabile ai servizi di pagamento e alla tutela dei consumatori.
- Il sistema deve fornire all'utente le informazioni relative al contratto di abbonamento, comprese condizioni, prezzo, durata, modalità di rinnovo e recesso, secondo la normativa applicabile ai contratti con i consumatori.
- Le eventuali multe, i costi di danneggiamento, di mancata restituzione e di acquisto dei libri devono essere comunicati all'utente in modo chiaro e rispettare la normativa applicabile ai rapporti con i consumatori.
- Se il servizio prevede la raccolta di dati per profilare gli utenti o personalizzare le raccomandazioni, tale trattamento deve rispettare la normativa sulla protezione dei dati personali e gli eventuali obblighi informativi applicabili.
- Se vengono utilizzati cookie o tecnologie di tracciamento, il sistema deve rispettare la normativa applicabile, nel rispetto dell'art. 122 del D.Lgs. 196/2003.

## Regole di business e algoritmo di selezione

I valori numerici sono **parametri di esempio**: stanno nelle tabelle `configurazione`, `piano` e `tipo_danno`, quindi si cambiano senza modificare il codice.

### Regole di business

- **R1 – Scadenza**: `data_scadenza = data_consegna + giorni_prestito` (30 giorni). "Fine del mese" è quindi inteso come 30 giorni dalla consegna. La calcola l'admin quando registra la consegna.
- **R2 – Nuovo ordine**: Si genera ogni mese per gli abbonamenti attivi, **solo se l'utente non ha ordini non chiusi**. Un ordine è chiuso quando ogni copia è restituita, acquistata o persa.
- **R3 – Multa di ritardo**: Per ogni intervallo completo di `giorni_intervallo_ritardo` (7) dopo la scadenza: `prezzo × percentuale_multa_ritardo` (5%).
- **R4 – Perdita**: Dopo `giorni_per_perdita` (30) dalla scadenza la copia diventa "persa". La multa di perdita è `prezzo − multe già emesse per quella copia`, così il totale per copia è il prezzo pieno e non si paga due volte.
- **R5 – Danno**: `prezzo × percentuale_prezzo` del tipo di danno scelto dall'admin, entro il tetto del prezzo (totale multe per copia ≤ prezzo).
- **R6 – Acquisto**: L'utente paga il prezzo pieno e la copia passa a "venduta": nessuna multa e nessuna restituzione.
- **R7 – Cauzione**: Versata a ogni ordine (importo definito dal piano). Dopo restituzione e controlli il sistema trattiene le multe dovute e restituisce solo la differenza.
- **R8 – Sospensione**: Se il pagamento dell'abbonamento ha esito `FALLITO`: abbonamento `SOSPESO`, notifica all'utente, nessun nuovo ordine. Restituzioni e pagamento delle multe restano possibili. Al primo pagamento `RIUSCITO` torna `ATTIVO`.
- **R9 – Cambio piano**: L'abbonamento corrente passa a `CONCLUSO` (con `data_fine`) e se ne crea uno nuovo con il nuovo piano: resta lo storico. Vale per i prossimi ordini.
- **R10 – Disdetta**: L'abbonamento passa a `ANNULLATO`: niente nuovi ordini né addebiti. Restituzioni e multe residue restano dovute.
- **R11 – Cancellazione dati**: Possibile solo senza obblighi residui. Si anonimizza l'account (procedura `anonimizza_utente`) e si eliminano preferenze, letti, recensioni e notifiche. Ordini, pagamenti e multe restano in forma non riconducibile alla persona.

### Algoritmo di selezione dei libri a sorpresa (versione 1, a regole)

Per ogni abbonamento attivo senza ordini non chiusi, il sistema sceglie `num_libri` titoli (numero definito dal piano):

- **Candidati:** libri attivi con almeno una copia `DISPONIBILE`, **esclusi** quelli già nella lista dei letti dell'utente e quelli già ricevuti in ordini precedenti.
- **Punteggio di ciascun candidato:**
  - +3 se il genere è tra i preferiti;
  - +3 se l'autore è tra i preferiti;
  - +1 se il genere coincide con quello di libri letti dall'utente e valutati 4 o 5;
  - + voto medio del libro diviso 5 (un valore da 0 a 1), utile soprattutto a chi non ha ancora dati;
  - + un valore casuale tra 0 e 1, per mantenere l'effetto sorpresa.
- **Scelta:** i primi `num_libri` per punteggio, con al massimo 2 libri dello stesso autore.
- **Copie insufficienti:** si spediscono i titoli disponibili e si avvisa l'admin, che può sostituirli.
- **Registrazione:** per ogni titolo si assegna una copia (`IN_PRESTITO`) e si crea la riga in `ordine_copia` con esito `IN_CORSO`.

La versione successiva potrà sostituire il punteggio con un modello di raccomandazione basato su AI (vedi [SWOT](#analisi-swot-del-progetto)).

## Diagramma delle classi

Scelte di modellazione, mantenute **identiche nel DB**:

- **Abbonato** è una specializzazione di **Utente** ed è uno stato *derivato* (vedi la definizione nella [README](#il-progetto-in-breve)): nel database è la vista `v_abbonati`, non una tabella.
- **Admin** è una specializzazione di Utente, distinta dall'attributo `ruolo`. In Utente restano solo le operazioni comuni (login, modifica dati).
- **Sistema** raccoglie le operazioni automatiche (selezione, multe, sospensione, notifiche, anonimizzazione).
- Un libro è un titolo di catalogo; la **Copia** è l'esemplare fisico che viene spedito, danneggiato, perso o venduto. Un libro può non avere ancora copie.
- Un utente ha al massimo un abbonamento attivo o sospeso, ma può avere molti abbonamenti nel tempo (storico).
- L'indirizzo è appiattito negli attributi `via`, `citta`, `cap`, `provincia`, come nella tabella `utente`.

Diagramma completo (classi, attributi, associazioni): [`documenti/diagramma_classi.mmd`](documenti/diagramma_classi.mmd).

## Modello E.R., modello logico e database MySQL

- Modello E.R.: [`documenti/modello_er.mmd`](documenti/modello_er.mmd)
- Modello logico: [`documenti/modello_logico.md`](documenti/modello_logico.md)
- Script MySQL (tabelle, dati di base, viste, procedura di anonimizzazione): [`documenti/bibliobooks.sql`](documenti/bibliobooks.sql)

Coerenza con le classi: Admin è `utente.ruolo = 'ADMIN'`; **Abbonato** non ha una tabella, è la vista `v_abbonati`; l'associazione "ha letto" è `libro_letto` e una recensione richiede che il libro sia tra i letti; Ordine–Copia è `ordine_copia`; il cambio piano crea una nuova riga in `abbonamento` (stati `CONCLUSO` e `ANNULLATO`); parametri di multe e prestito stanno in `configurazione` e `tipo_danno`.

Lo script è stato eseguito e provato su **MySQL 8.0** (servono almeno la 8.0.16 per i `CHECK` e la 8.0.13 per i valori predefiniti con espressione). Con XAMPP o MariaDB provalo prima. Le istruzioni `DELIMITER` della procedura finale funzionano da riga di comando e da MySQL Workbench; in phpMyAdmin si imposta il delimitatore nell'apposito campo.

## Analisi SWOT del progetto

📎 Presentazione: [Analisi_SWOT.pptx.pdf](https://github.com/user-attachments/files/33053974/Analisi_SWOT.pptx.pdf)

### Punti di forza (S)
- La formula "sorpresa, leggi, restituisci o tieni" risolve l'indecisione e si spiega in una frase.
- Il modello combina scoperta, prestito e acquisto in un'unica app, con un catalogo consultabile anche senza account.
- Il profilo (generi, autori, letti, recensioni) permette una selezione personalizzata.
- Chi legge poco spende meno che comprando ogni libro, e può comunque tenere quelli che ama.

### Punti di debolezza (W)
- Servizio fisico con costi alti: spedizione di andata e ritorno, magazzino, usura delle copie.
- Dipende da un catalogo ampio. All'inizio, con poche copie, la sorpresa rischia di ripetersi o di non corrispondere ai gusti.
- L'algoritmo di selezione ha bisogno di dati (recensioni, libri letti) che un nuovo utente non ha ancora.
- App poco sviluppata, con pochi elementi di coinvolgimento oltre al servizio principale.
- Complessità operativa: gestione di copie, multe, cauzioni, sospensioni.

### Opportunità (O)
- AI per la selezione e per i suggerimenti, che può diventare il vero elemento distintivo.
- Gamification (sfide di lettura, classifica dei lettori) per fidelizzare.
- Modalità "scelgo io" per chi vuole decidere i libri.
- Collaborazioni con autori, case editrici e librerie convenzionate.
- Regalo di compleanno e fedeltà come leva di retention.
- Abbonamenti regalo, che permettono di raggiungere un pubblico nuovo.
- Libri digitali come estensione futura.

### Minacce (T)
- Biblioteche e prestito digitale (come MLOL in Italia): gratuiti, anche se meno personalizzati e con attese.
- Servizi di abbonamento a libri a sorpresa o a book box, e librerie online con usato e sconti.
- Utenti che non restituiscono o danneggiano i libri. Cauzione e multe attenuano il rischio, ma non lo eliminano.
- Aumento dei costi di spedizione.
- Normative su dati personali, pagamenti e diritti del consumatore, da rispettare fin dall'inizio.
- Abbandono dell'abbonamento dopo pochi mesi, se le sorprese deludono.

### Strategie incrociate
- **Forza + opportunità:** usare l'AI sul profilo di lettura per rendere le sorprese davvero azzeccate, e dare agli utenti una ragione per lasciare recensioni.
- **Debolezza + opportunità:** le collaborazioni con case editrici o autori possono ridurre i costi di approvvigionamento e ampliare il catalogo.
- **Forza + minaccia:** contro le biblioteche, puntare su ciò che non offrono: personalizzazione, consegna a casa, nessuna attesa.
- **Debolezza + minaccia:** cauzione, multe e controlli sullo stato delle copie proteggono dai costi di perdite e danni. Conviene calcolare quanto deve valere la cauzione perché il modello regga.

## Analisi SWOT parziale di un competitor: MLOL

**Competitor scelto:** MLOL (MediaLibraryOnLine), la rete italiana di biblioteche con prestito digitale, già citata tra le minacce del progetto.

### Punti di forza (S)

- Servizio gratuito per gli iscritti alle biblioteche aderenti.
- Rete ampia e credibilità istituzionale.
- Nessun rischio di danni o ritardi fisici (prestito digitale).
- Nessuna logistica: niente spedizioni né magazzino.

### Punti di debolezza (W)

- Accesso legato all'iscrizione a una biblioteca aderente.
- Numero limitato di licenze: spesso code di attesa per i titoli più richiesti.
- Poca personalizzazione: non c'è selezione "a sorpresa" basata sul profilo.
- Nessun libro fisico a casa e nessuna possibilità di acquisto o di tenere il libro.

### Opportunità (O)

- Crescita della lettura digitale.
- Possibili funzioni di raccomandazione e coinvolgimento.
- Collaborazioni con editori e scuole.

### Minacce (T)

- Altre piattaforme digitali a pagamento, con catalogo immediato e senza code.
- Budget pubblici limitati per l'acquisto di licenze.
- Servizi personalizzati come Bibliobooks, che offrono un'esperienza più su misura.

**Cosa ne ricaviamo per Bibliobooks**

- **Differenziarsi** su ciò che MLOL non offre: libro fisico, sorpresa personalizzata, nessuna attesa, possibilità di tenere il libro.
- **Non competere sul prezzo**: MLOL è gratuito per gli iscritti. Bibliobooks deve vincere su esperienza e personalizzazione.
- **Valutare** in futuro i libri digitali, dove MLOL è già forte.

## Pitch

### Pitch breve (circa 60-90 secondi)

> **Il problema.** Chi ama leggere conosce la sensazione: davanti a uno scaffale, o a un catalogo online con migliaia di titoli, non sai cosa scegliere. Comprare un libro sbagliato costa, e le biblioteche hanno attese e scelta limitata.
>
> **La soluzione.** **Bibliobooks**: scegli un piano mensile, dici cosa ti piace, e ricevi a casa libri a sorpresa selezionati per te.
>
> **Come funziona.** Ti registri, indichi generi e autori preferiti e i libri che hai già letto. Scegli il piano, per esempio due o tre libri al mese. Ricevi i libri a casa, li leggi e, entro 30 giorni, li restituisci. Se uno ti è piaciuto davvero, lo paghi a prezzo pieno e lo tieni.
>
> **Perché è affidabile.** Una cauzione per ordine, restituita dopo i controlli, e multe chiare per ritardi, danni e smarrimenti proteggono il servizio e i libri.
>
> **Perché noi.** La selezione tiene conto dei tuoi gusti, dei libri che hai già letto e dei voti che dai: più recensisci, più le sorprese diventano azzeccate. Rispetto alle biblioteche: nessuna attesa e consegna a casa. Rispetto alle librerie: paghi solo i libri che vuoi davvero tenere.
>
> **Come guadagniamo.** Abbonamento mensile, vendita dei libri che gli utenti scelgono di tenere, e in futuro collaborazioni con autori, editori e librerie convenzionate.
>
> **Dove vogliamo arrivare.** Selezione basata su AI, regalo di compleanno e di fedeltà, classifica dei lettori, brevi video di presentazione dei libri, libri digitali.
>
> **Bibliobooks: smetti di cercare, inizia a leggere.**

## Work Breakdown Structure

- **1 Gestione del progetto**
  - 1.1 Pianificazione e assegnazione dei compiti
  - 1.2 Realizzazione di WBS e Gantt
  - 1.3 Verifiche di avanzamento (fine progettazione, fine sviluppo)
- **2 Analisi**
  - 2.1 Elenco funzionalità con 3 criteri pesati
  - 2.2 Requisiti funzionali, non funzionali e di dominio
  - 2.3 Regole di business e algoritmo di selezione
  - 2.4 User stories
  - 2.5 SWOT del progetto
  - 2.6 SWOT di un competitor
- **3 Progettazione**
  - 3.1 Casi d'uso e diagrammi (yUML)
  - 3.2 Diagramma delle classi
  - 3.3 Modello E.R.
  - 3.4 Modello logico
  - 3.5 Mockup dell'interfaccia
  - 3.6 Esportazione LaTeX e PDF dei diagrammi
- **4 Database**
  - 4.1 Script di creazione MySQL
  - 4.2 Dati di base e dati di prova
  - 4.3 Viste e procedura di anonimizzazione
  - 4.4 Verifica di coerenza con classi e casi d'uso
- **5 Sviluppo**
  - 5.1 Registrazione, login, profilo
  - 5.2 Catalogo e dettaglio libro
  - 5.3 Pannello admin: gestione libri
  - 5.4 Preferenze, libri letti, recensioni
  - 5.5 Piani e abbonamenti
  - 5.6 Selezione dei libri, ordini, spedizioni e scadenze
  - 5.7 Restituzioni, multe, cauzione
  - 5.8 Pagamenti, sospensione, disdetta, cancellazione dati
- **6 Test e qualità**
  - 6.1 Test funzionali
  - 6.2 Test di sicurezza e rispetto GDPR
  - 6.3 Correzione dei difetti
- **7 Documentazione e consegna**
  - 7.1 Pitch e presentazione
  - 7.2 README finale con link ai documenti
  - 7.3 Consegna

## Diagramma di Gantt

Il piano dura **circa 10 settimane** (49 giorni lavorativi sul percorso critico), dal 14/12/2026 al **23/02/2027**. Le durate sono in giorni lavorativi: sabati, domeniche e i giorni 25/12, 1/1 e 6/1 sono esclusi. Per adattarlo alla tua scadenza modifica data iniziale e durate. Codice Mermaid in [`documenti/gantt.mmd`](documenti/gantt.mmd), che GitHub mostra come diagramma.

## Vision

- Il giorno del compleanno viene regalato un libro.
- Ogni anno che rimani abbonato viene fatto il regalo fedeltà.
- Contenuti speciali in collaborazione con gli autori.
- Sconti nelle librerie convenzionate.
- Disponibilità di libri digitali.
- Classifica dei lettori.
- Brevi video introduttivi per i libri.
- Modalità "scelgo io", abbonamenti regalo e selezione basata su AI.

## Documenti

- [Diagramma delle classi](documenti/diagramma_classi.mmd)
- [Modello E.R.](documenti/modello_er.mmd)
- [Modello logico](documenti/modello_logico.md)
- [Script MySQL](documenti/bibliobooks.sql)
- [Diagramma di Gantt](documenti/gantt.mmd)
- [Analisi SWOT (PDF)](https://github.com/user-attachments/files/33053974/Analisi_SWOT.pptx.pdf)
