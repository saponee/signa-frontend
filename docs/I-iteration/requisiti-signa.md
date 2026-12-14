# Requisiti: Signa

**Front-End Engineering · a.a. 2026/27 · consegna 3**

**Gruppo:** Franco Giancola, 308461 · Emanuele Gaetano Morales, 307085
**Repository GitHub:** [github.com/saponee/signa-frontend](https://github.com/saponee/signa-frontend)

---

## 01 · Come sono scritti i requisiti

I requisiti funzionali sono scritti come **storie utente**, nella forma *"Come ‹ruolo›, voglio ‹azione›, così ‹scopo›"*. Le abbiamo scelte al posto dei casi d'uso perché Signa è una piccola applicazione sociale: le azioni sono brevi, compiute da un solo attore, e si sviluppano una alla volta, inoltre non le abbiamo mai usate, abbiamo sempre utilizzato i casi d'uso. Ogni storia ha dei **criteri di accettazione**, cioè le condizioni che la rendono verificabile.

Ogni storia ha una **priorità** (metodo MoSCoW):

- **MUST**: caso d'uso fondamentale, presente nella consegna intermedia di gennaio. Insieme, le storie MUST toccano tutta l'architettura: identità, posizione e regola della zona, mappa, un'API esterna (Nominatim), un ciclo completo di creazione, modifica ed eliminazione con le immagini (i contenuti), la collezione con filtri e ordinamento e i percorsi (creazione e vista sulla mappa);
- **SHOULD**: previsto per la consegna finale;
- **COULD**: solo se avanza tempo.

Seguiamo uno sviluppo incrementale, quindi i mockup consegnati coprono le storie **MUST**.

I requisiti non funzionali (sezione 04) indicano per ciascuno, dove serve, **come si verifica**.

## 02 · Ruoli e regole di base

### Ruoli

- **Visitatore**: chi apre l'app senza aver scelto un'identità. Può consultare mappa, zone e percorsi, ma non scrivere nulla.
- **Utente**: chi ha scelto un'identità (sezione 03-A). Può creare zone, contenuti, commenti, voti, preferiti e percorsi, e modificare o eliminare solo ciò di cui è autore.
- **Viaggiatore in zona**: un utente la cui posizione cade dentro almeno una zona. Solo lui vede e crea i contenuti di quella zona.

### Regola della zona

L'utente è *dentro* una zona se la distanza tra la sua posizione e il centro della zona, calcolata con la formula dell'emisenoverso (*haversine*), è minore del raggio. Le zone possono sovrapporsi: in quel caso l'utente è dentro tutte. I *contenuti* di una zona si vedono solo da dentro; le *zone* (nome, categoria, posizione, numero di contenuti) si vedono da ovunque, così si sa dove andare.

### Viste principali e URL

Ogni vista ha un proprio indirizzo, quindi si può ricaricare, salvare tra i segnalibri e condividere.

| URL | Vista |
|---|---|
| `/` | mappa e zone |
| `/zones/:id` | zona e suoi contenuti |
| `/contents/:id` | contenuto con commenti |
| `/routes` | elenco dei percorsi |
| `/routes/:id` | percorso sulla mappa |
| `/favorites` | contenuti salvati |
| `/profile` | le mie zone, i miei contenuti, i miei percorsi |
| `/who-am-i` | scelta dell'identità |

I form di creazione e modifica hanno indirizzi propri (per esempio `/zones/new`, `/zones/:id/edit`).

## 03 · Requisiti funzionali

### A. Identità e posizione

**RF-01** · MUST · Come visitatore, voglio scegliere chi sono da una lista di utenti, così ciò che scrivo ha un autore.

- La scelta avviene da `/who-am-i`, senza password; l'utente scelto resta salvato nel browser e viene ripristinato al ricaricamento.
- L'utente attivo è sempre visibile nell'intestazione, da cui si può cambiare.
- Se un visitatore prova un'azione di scrittura (creare, commentare, votare, salvare), l'app lo manda prima a scegliere l'identità e poi lo riporta dov'era.

**RF-02** · COULD · Come utente, voglio accedere con e-mail e password (Supabase Auth), così le mie azioni sono legate a un'identità verificata dal server.

- Un form di accesso e uno di registrazione, niente di più (nessun recupero password, nessun ruolo).
- In produzione sostituisce la scelta di RF-01; in sviluppo con json-server resta RF-01.

**RF-03** · MUST · Come viaggiatore, voglio che l'app legga la mia posizione dal browser, così sa in quali zone mi trovo.

- La posizione si legge con la Geolocation API e si aggiorna mentre ci si sposta; sulla mappa compare un indicatore con il cerchio di precisione.
- Prima della richiesta del browser, l'app spiega in una riga perché le serve la posizione.
- Ogni stato ha un messaggio: in attesa del permesso, posizione trovata, permesso negato, posizione non disponibile, tempo scaduto.
- Con permesso negato l'app resta usabile in sola consultazione (mappa, zone, percorsi) e spiega come riattivare il permesso.

**RF-04** · MUST · Come viaggiatore, voglio sapere subito se sono dentro una zona, così posso aprirne i contenuti.

- Le zone in cui mi trovo sono evidenziate sulla mappa; un avviso "Sei in ‹zona›" porta ai contenuti.
- Lo stato dentro/fuori si aggiorna da solo quando la posizione cambia, senza ricaricare la pagina.
- Per le zone in cui non mi trovo è indicata la distanza dal bordo.

### B. Mappa e zone

**RF-05** · MUST · Come utente, voglio vedere le zone su una mappa, così scopro i luoghi in cui sono stati lasciati dei ricordi.

- La mappa usa le tessere di OpenStreetMap (Leaflet) ed è centrata sulla mia posizione, o su una vista predefinita se la posizione manca.
- Ogni zona è un cerchio (centro e raggio) con colore e icona della sua categoria.
- Un clic sulla zona mostra una scheda: nome, categoria, autore, numero di contenuti, distanza da me, collegamento a `/zones/:id`.

**RF-06** · MUST · Come utente, voglio cercare un indirizzo o un luogo, così sposto la mappa dove mi interessa.

- La ricerca usa Nominatim e parte all'invio del form, non a ogni tasto.
- Sono gestiti gli stati di caricamento, errore (con "Riprova") e nessun risultato.
- Scegliendo un risultato la mappa si sposta sul punto; lo stesso risultato si può usare come centro di una nuova zona (RF-07).

**RF-07** · MUST · Come utente, voglio creare una zona, così altri viaggiatori possono lasciarvi i loro ricordi.

- Campi: nome (obbligatorio, 3–60 caratteri), categoria (da una lista fissa: città, natura, cultura, cibo, panorama, altro), centro, raggio (da 50 a 1000 m).
- Il centro si sceglie con un clic sulla mappa, dalla mia posizione o da un risultato di ricerca (RF-06); il cerchio si vede in anteprima mentre si regola il raggio.
- Gli errori di validazione compaiono accanto al campo e il pulsante di invio resta disattivato finché il form non è valido.
- La zona salvata compare subito sulla mappa e resta dopo il ricaricamento.

**RF-08** · SHOULD · Come autore di una zona, voglio modificarla o eliminarla, così posso correggerla o ritirarla.

- Modifica ed eliminazione sono disponibili solo all'autore.
- Il raggio non può scendere sotto la distanza del contenuto più lontano già presente nella zona.
- Una zona che contiene contenuti di altri utenti non si può eliminare (i loro ricordi non sono miei); negli altri casi l'eliminazione chiede conferma, rimuove i miei contenuti della zona e toglie la zona dai percorsi.

**RF-09** · SHOULD · Come utente, voglio un elenco delle zone accanto alla mappa, così le trovo anche senza esplorare la mappa.

- L'elenco si filtra per categoria e per nome, e si ordina per distanza da me, per data di creazione o per numero di contenuti.
- Mappa ed elenco mostrano le stesse zone: un filtro applicato vale per entrambi.
- Se nessuna zona corrisponde ai filtri, un messaggio lo dice e propone di azzerarli.

### C. Contenuti

**RF-10** · MUST · Come viaggiatore in zona, voglio vedere i contenuti della zona in cui mi trovo, così scopro i ricordi lasciati lì.

- In `/zones/:id` i contenuti compaiono in un elenco e come segnaposto sulla mappa, nel punto in cui sono stati lasciati.
- Da fuori la zona la pagina mostra solo nome, categoria, numero di contenuti e distanza, con il messaggio "Avvicinati per sbloccare"; i contenuti non vengono richiesti al server.

**RF-11** · MUST · Come viaggiatore in zona, voglio aprire un contenuto, così lo vedo per intero.

- Il dettaglio mostra titolo, descrizione, foto (se è una foto), autore, data, numero di voti e commenti.
- Aprendo `/contents/:id` da fuori la zona si vede lo stato bloccato con la zona sulla mappa, non il contenuto.

**RF-12** · MUST · Come viaggiatore in zona, voglio lasciare una foto o una nota nel punto in cui sono, così il mio ricordo resta legato a quel luogo.

- Il pulsante "Lascia un ricordo" è attivo solo dentro una zona; se sono dentro più zone, scelgo in quale.
- Campi: tipo (foto o nota), titolo (obbligatorio, massimo 80 caratteri), descrizione (obbligatoria per la nota, massimo 500 caratteri), immagine (obbligatoria per la foto: JPEG, PNG o WebP, massimo 5 MB, con anteprima).
- Il punto è la mia posizione; si può spostare sulla mappa ma non fuori dalla zona. La data è assegnata in automatico.
- Durante il caricamento il form è bloccato e mostra l'avanzamento; in caso di errore i dati inseriti non si perdono.

**RF-13** · MUST · Come autore di un contenuto, voglio modificarlo o eliminarlo, così posso correggerlo o ritirarlo.

- Solo l'autore vede i comandi di modifica ed eliminazione.
- Si possono cambiare titolo, descrizione, immagine e punto (sempre dentro la zona); il tipo no.
- L'eliminazione chiede conferma e rimuove anche commenti, voti e preferiti del contenuto.

**RF-14** · SHOULD · Come autore, voglio ritrovare i miei ricordi da qualunque posto, così posso rivederli e gestirli anche da casa.

- In `/profile` vedo i miei contenuti raggruppati per zona, interi, anche da fuori la zona: la regola della zona vale per i ricordi degli altri, non per i propri.

### D. Collezione: filtri e ordinamento

**RF-15** · MUST · Come viaggiatore in zona, voglio filtrare i contenuti per tipo, così vedo solo le foto o solo le note.

- Filtro con tre valori: tutti, foto, note. Un contatore indica quanti contenuti sono mostrati sul totale.

**RF-16** · MUST · Come viaggiatore in zona, voglio ordinare i contenuti per data o per voti, così trovo i più recenti o i più utili.

- Ordinamenti: più recenti, meno recenti, più votati. Con voti uguali vale il più recente.
- Filtro e ordinamento si combinano e non richiedono nuove chiamate al server.

**RF-17** · SHOULD · Come utente, voglio che filtri e ordinamento restino nell'indirizzo, così ricaricando o condividendo la pagina li ritrovo.

- Filtri e ordinamento di RF-09, RF-15 e RF-16 sono scritti nella query string (per esempio `?type=photo&sort=votes`).

### E. Commenti, voti e preferiti

**RF-18** · SHOULD · Come viaggiatore in zona, voglio commentare un contenuto, così posso rispondere a chi l'ha lasciato.

- Testo da 1 a 300 caratteri. I commenti compaiono in ordine cronologico con autore e data.
- Il commento inviato compare subito sotto il contenuto e resta dopo il ricaricamento.

**RF-19** · SHOULD · Come autore di un commento, voglio modificarlo o eliminarlo.

- Comandi visibili solo all'autore; l'eliminazione chiede conferma; un commento modificato riporta la dicitura "modificato".

**RF-20** · MUST · Come viaggiatore in zona, voglio segnare un contenuto come utile, così aiuto gli altri a trovare i migliori.

- Un solo voto per utente e contenuto; un secondo clic lo toglie.
- Il contatore si aggiorna subito; se il server rifiuta, torna al valore precedente e compare un messaggio.

**RF-21** · SHOULD · Come utente, voglio salvare un contenuto tra i preferiti, così lo ritrovo dopo.

- Un pulsante aggiunge o toglie il preferito; lo stato è visibile su ogni contenuto.

**RF-22** · SHOULD · Come utente, voglio una pagina con i miei preferiti, così vedo dove si trovano i ricordi che ho salvato.

- `/favorites` elenca titolo, zona e distanza da me; un pulsante mostra la zona sulla mappa.
- Il contenuto intero si apre solo se sono nella sua zona (regola della zona).

### F. Percorsi

**RF-23** · MUST · Come utente, voglio creare un percorso con più zone in un ordine preciso, così preparo un itinerario.

- Campi: nome (obbligatorio, 3–60 caratteri), descrizione (facoltativa, massimo 300 caratteri), almeno due zone.
- Le zone si aggiungono dall'elenco o dalla mappa, si riordinano (anche da tastiera, con i pulsanti su e giù) e si tolgono.

**RF-24** · SHOULD · Come autore di un percorso, voglio modificarlo o eliminarlo.

- Stesse regole del form di creazione; l'eliminazione chiede conferma e non tocca le zone.

**RF-25** · MUST · Come viaggiatore, voglio vedere un percorso sulla mappa, così so quali zone visitare e in che ordine.

- In `/routes/:id` le zone sono numerate e unite da una linea nell'ordine del percorso; accanto, l'elenco con la distanza di ciascuna da me.
- La zona del percorso in cui mi trovo è evidenziata e i suoi contenuti si aprono; le altre restano bloccate.

**RF-26** · SHOULD · Come autore di un percorso, voglio condividerlo con un link, così altri possono seguirlo.

- Un pulsante copia l'indirizzo `/routes/:id` (o apre la condivisione del sistema sui telefoni che la offrono).
- Chi apre il link vede il percorso anche senza identità, in sola consultazione.

**RF-27** · SHOULD · Come utente, voglio un elenco dei percorsi, così ne scelgo uno da seguire.

- `/routes` si filtra (tutti, solo i miei) e si ordina per data o per numero di zone.

**RF-28** · COULD · Come viaggiatore, voglio che le zone già visitate di un percorso siano segnate, così vedo a che punto sono.

- Una zona risulta visitata quando ci sono entrato almeno una volta; il progresso (per esempio "2 di 5") è salvato per utente.

## 04 · Requisiti non funzionali

### A. Usabilità e accessibilità

**RNF-01 · Prima i telefoni.** L'app si usa soprattutto in giro, quindi l'interfaccia parte dallo schermo del telefono (da 360 px di larghezza) e si adatta fino al desktop. Gli elementi da toccare misurano almeno 44×44 px.
*Verifica:* prova con gli strumenti del browser a 360, 768 e 1280 px e su un telefono reale.

**RNF-02 · Accessibilità di base** (WCAG 2.1 livello AA). Contrasto del testo almeno 4,5:1; ogni campo ha un'etichetta; form, elenchi e filtri si usano da tastiera; ogni foto ha un testo alternativo (il titolo del contenuto); lo stato "bloccato" non è indicato solo dal colore ma anche da un'icona e da un testo.
*Verifica:* audit di accessibilità di Lighthouse ≥ 90 sulle viste principali, che copre i controlli automatici (contrasto, etichette, testi alternativi); prova manuale da tastiera per il resto.

**RNF-03 · Riscontro su ogni azione.** Ogni operazione asincrona mostra uno stato di caricamento; ogni errore ha un messaggio in italiano comprensibile e, dove ha senso, un pulsante "Riprova"; ogni eliminazione chiede conferma.
*Verifica:* prova con la rete rallentata e con il server spento (strumenti del browser).

**RNF-04 · Lingua e formati.** Interfaccia in italiano; date nel formato italiano; distanze in metri sotto il chilometro e in chilometri sopra.

### B. Prestazioni

**RNF-05 · Caricamento.** Su una rete mobile 4G il contenuto principale della prima schermata compare in meno di 3 secondi; i contenuti di una zona compaiono in meno di 2 secondi dall'apertura di `/zones/:id`.
*Verifica:* Lighthouse in modalità mobile (Largest Contentful Paint < 3 s); per la zona, misura con la limitazione di rete "Fast 4G" degli strumenti del browser.

**RNF-06 · Immagini leggere.** Prima del caricamento le foto vengono ridimensionate nel browser (lato lungo massimo 1600 px); negli elenchi si caricano solo quando entrano nello schermo.

**RNF-07 · Controllo della zona senza rete.** Il calcolo dentro/fuori si fa nel browser sulle zone già caricate, senza chiamate al server; gli spostamenti sotto i 10 m non provocano nuovi calcoli.

### C. Affidabilità

**RNF-08 · Persistenza.** Ogni creazione, modifica ed eliminazione è salvata sul server; dopo un ricaricamento la pagina mostra gli stessi dati. Un aggiornamento mostrato in anticipo (voti, preferiti) viene annullato se il server lo rifiuta.
*Verifica:* per ogni form: salva, ricarica, controlla; con il server spento, un voto dato torna al valore precedente.

**RNF-09 · Servizi esterni che non rispondono.** Se Nominatim non risponde, la ricerca mostra un errore ma il resto dell'app funziona; se le tessere della mappa non arrivano, gli elenchi di zone e contenuti restano utilizzabili.

### D. Sicurezza e privacy

**RNF-10 · Regole sui dati.** In produzione le tabelle di Supabase hanno la Row Level Security attiva: lettura per tutti, scrittura, modifica ed eliminazione solo per l'autore della riga. Le immagini stanno in un bucket di Supabase Storage con regole analoghe e un limite di 5 MB per file. Con la sola scelta "chi sono io" (RF-01) il server non può sapere chi scrive: in quel caso il controllo è solo nel client, e il report lo dice.
*Verifica:* solo con l'accesso di RF-02 attivo: un tentativo di modificare la riga di un altro utente con una chiamata diretta all'API REST deve essere rifiutato.

**RNF-11 · Chiavi.** Nel codice c'è solo la chiave pubblica di Supabase, letta da `.env.local` in sviluppo e dalle variabili d'ambiente del servizio di hosting in produzione; `.env.local` non è nel repository. Le API esterne usate non richiedono chiavi.

**RNF-12 · Posizione dell'utente.** La posizione dell'utente resta nel browser: non viene inviata al server né salvata. Si salvano solo le coordinate dei contenuti e il centro delle zone, che l'utente sceglie di pubblicare.

**RNF-13 · Validazione doppia.** I vincoli dei form (lunghezze, tipi ammessi, intervallo del raggio) sono ripetuti come vincoli del database (`CHECK`, `NOT NULL`, chiavi esterne), così valgono anche per chi chiama l'API direttamente.

**RNF-14 · Limite dichiarato.** La posizione arriva dal browser e si può falsificare: la regola della zona è applicata dal client e non è una garanzia. Il report lo spiega.

### E. Portabilità e rilascio

**RNF-15 · Avvio da un clone pulito.** Dopo `npm install`, i comandi `npm run server` (json-server su `db.json`) e `npm run dev` avviano l'app senza altre configurazioni. `db.json` contiene dati di esempio (almeno 5 utenti, 10 zone, 30 contenuti, 3 percorsi), con alcune zone vicine alla sede del corso per provarla dal vivo.
*Verifica:* clone in una cartella nuova, eliminazione di `node_modules`, avvio secondo il README.

**RNF-16 · Rilascio pubblico.** Il front end è pubblicato su Vercel (o Netlify) e i dati stanno su Supabase. L'app è servita in HTTPS, perché la Geolocation API funziona solo su HTTPS o su `localhost`. Chiunque abbia il link può usare l'app; aprendo direttamente un indirizzo interno (per esempio `/routes/3`) non si ottiene un errore 404.

**RNF-17 · Servizi OpenStreetMap usati correttamente.** La mappa riporta l'attribuzione "© OpenStreetMap contributors"; le richieste a Nominatim sono al massimo una al secondo, partono solo all'invio della ricerca (la sua policy non ammette l'autocompletamento) e i risultati già ottenuti vengono riusati nella stessa sessione.

### F. Manutenibilità, verificabilità e vincoli tecnologici

**RNF-18 · Un solo modulo per il server.** Tutte le chiamate al server stanno in `src/api.ts` (`getZones()`, `createContent(…)`, …); i componenti non usano mai `fetch` direttamente. Il passaggio da json-server a Supabase cambia solo quel modulo, scelto con una variabile d'ambiente. Le chiamate a Nominatim stanno in un modulo separato.

**RNF-19 · Tecnologie.** React 19 su Vite, TypeScript, componenti in file `.tsx`; React Router per la navigazione; Context per lo stato condiviso tra le viste (utente attivo, posizione e zone in cui ci si trova); Leaflet tramite react-leaflet per la mappa; una sola tecnologia di stile. Niente framework con rendering lato server, niente server o database propri.

**RNF-20 · Qualità del codice.** ESLint senza errori né avvisi; componenti piccoli con una sola responsabilità; ogni membro del gruppo sa spiegare ogni riga.

**RNF-21 · Posizione simulata in sviluppo.** Le funzioni legate alla zona (per esempio RF-04, RF-10, RF-12) devono potersi provare e mostrare senza trovarsi davvero nella zona. Nella build di sviluppo un clic sulla mappa imposta una posizione simulata, che sostituisce quella del browser finché un comando non torna alla posizione reale. Nella build di produzione la funzione non c'è.
*Verifica:* con `npm run dev`, la posizione simulata dentro una zona ne sblocca i contenuti; nella build di produzione (`npm run build`) il comando non compare.


## 05 · Mockup

I mockup coprono le storie **MUST** e sono disegnati per lo schermo di un telefono (390 × 844 px), come chiede RNF-01. Le schermate sono collegate tra loro e si possono provare come prototipo cliccabile aprendo [prototipo-signa.html](prototipo-signa.html) in un browser; [Signa · Mockup.pdf](<Signa · Mockup.pdf>) le raccoglie in versione statica. Nomi, zone e contenuti sono dati di esempio.

| Schermata | Storie |
|---|---|
| Mappa · dentro una zona | RF-03, RF-04, RF-05, RF-06 |
| Chi sono io | RF-01 |
| Mappa · permesso negato | RF-03 |
| Nuova zona | RF-06, RF-07 |
| Zona · dentro | RF-10, RF-15, RF-16 |
| Zona · fuori | RF-10 |
| Contenuto (con conferma di eliminazione) | RF-11, RF-13, RF-20 |
| Nuovo ricordo (lo stesso form serve per la modifica) | RF-12, RF-13 |
| Nuovo percorso | RF-23 |
| Percorso sulla mappa | RF-25 |
