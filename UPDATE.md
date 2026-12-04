# Aggiornamento automatico – Milano My Events

Questo file descrive come aggiornare la pagina https://sydro82.github.io/MilanoMyEvents/ .
La pagina è generata da `build.py` a partire da `template.html`, `data/meta.json` e un file JSON per fonte in `data/sources/`.

## Procedura

1. `git pull` prima di tutto (la pagina può essere stata modificata da altre conversazioni).
2. Per ogni **fonte automatica** qui sotto: leggi la fonte, costruisci la lista degli eventi da oggi in poi
   e **sostituisci** il file della fonte. Se una fonte non si legge (errore, sito bloccato, struttura cambiata,
   browser non raggiungibile) **non toccare il suo file** e segnalalo nel riepilogo.
   Controllo di buon senso: se una fonte che prima aveva molti eventi ora ne restituisce 0 o pochissimi, non sostituire il file e segnalalo.
3. Le **fonti manuali** (`osteria-del-jazz`, `parteciprato-newsletter`, `teatro-carcano`, `manuali-vari`, `proposte`) non si rileggono: si lasciano come sono.
4. Proposte dal modulo (sezione sotto).
5. Aggiorna in `data/meta.json` lo `status` delle fonti automatiche (`"OK · N"` con N eventi, oppure `"Errore · <motivo breve>"` con `cls: "ko"`).
6. `python3 build.py --check`, poi `python3 build.py`.
7. Commit (autore `sydro82 <sydro82@users.noreply.github.com>`) e push su `main`. Messaggio tipo `Aggiornamento automatico GG/MM`.
8. Dopo 1–2 minuti verifica che la pagina online si carichi e mostri il numero di eventi atteso.
9. Riepilogo per Marco: per ogni fonte eventi nuovi / rimossi / errori, proposte pubblicate, proposte in attesa di approvazione.

## Formato di un evento

```json
{"title": "…", "start": "2026-12-05", "end": "2026-12-05", "time": "21:00", "end_time": "23:30",
 "venue": "Nome locale, indirizzo", "price": "7€", "url": "https://…", "note": "", "cat": "Concerto"}
```

- `start`/`end` in formato AAAA-MM-GG; `end` = `start` per eventi di un giorno. Eventi su più giorni (mostre, repliche): `start` = primo giorno, `end` = ultimo.
- `time`/`end_time` in HH:MM, vuoti se non indicati.
- `cat` (tipo): Concerto, Musica, Ballo, Cinema, Incontro, Corso, Teatro, Stand-up, Mostra, Mercatino, Festival, Serata, Laboratorio, Natale, Ritrovo, Socialità, Benessere, Planetario.
- `group`, `kids`, `free` **non vanno messi**: li calcola `build.py` (Cinema→Cinema, Corso→Corsi, Teatro/Stand-up→Teatro, Better Together→Better; bambini e gratis con parole chiave).
  Mettili solo per forzare un valore diverso dalla regola.
- Titoli: in italiano come sulla fonte, accorciati a ~70 caratteri se troppo lunghi (tieni il soggetto, togli frasi promozionali).
- Prezzo massimo: `build.py` scarta gli eventi con prezzo minimo indicato ≥ 40 € (PRICE_MAX); non serve filtrarli a mano.
- Niente doppioni: se un evento (stesso titolo/luogo e stesse date) è già presente in un'altra fonte, non aggiungerlo di nuovo.
- Non inventare nulla: prezzi, orari e luoghi solo se la fonte li riporta.

## Fonti automatiche

Se WebFetch non è disponibile o non è autorizzato in questa esecuzione, leggi le stesse pagine con il **browser integrato** (`navigate` + `get_page_text`) prima di dichiarare la fonte in errore.

| File | Fonte | Come leggerla |
|---|---|---|
| `corte-dei-miracoli` | https://www.latigredicarta.it/corte_dei_miracoli/calendario/ | WebFetch. venue `Corte dei Miracoli, via Mortara 4`. cat: Concerto per jam/concerti, Cinema per proiezioni/cineforum, Incontro per letture/incontri. |
| `biko` | https://www.bikoclub.net/ | WebFetch. venue `Biko`. Prezzi "prevendita" come `12€ prev.`; link DICE come url. note `Tessera Arci obbligatoria`. Corsi di tango: cat Corso; milonghe: Ballo. |
| `nidaba` | https://nidaba.it/concerti/concerti/ | WebFetch. venue `Nidaba Theatre`, cat Concerto. Prezzo solo se indicato. |
| `better-together-sito` | https://www.bettertogetherspace.it/ (sezione ritrovi) | WebFetch. Un evento per ritrovo: title `Ritrovo Better Together`, time `09:00`, end_time = chiusura, venue con indirizzo e metro, cat Ritrovo, price `5€ primo mese / 12€ singolo / 40€ mese`, url `https://www.bettertogetherspace.it/#ritrovi`, note `Coworking 9–19, circoli di dialogo 11 e 16, pasti conviviali.` (+ ` Tessera dello spazio richiesta.` dove indicato). |
| `better-together-instagram` | https://www.instagram.com/better.together.space/ | **Browser integrato** (serve il Mac acceso). Apri il profilo, apri il post più recente che elenca "le seguenti attività spontanee" della settimana e leggi la didascalia. Un evento per attività: title `BT · <attività>`, cat Socialità/Benessere/Cinema/Incontro, price `Incluso nella quota`, url del post, note `Attività della settimana dal post Instagram del GG/MM`. Tieni anche le attività delle settimane precedenti se non ancora passate. Se il browser non risponde, salta la fonte. |
| `nati-per-vivere-a-milano` | https://www.instagram.com/natipervivereamilano/ | **Browser integrato** (serve il Mac acceso). Apri il profilo e leggi le didascalie degli ultimi ~12 post. Un evento per ogni appuntamento a Milano o provincia con data futura esplicita: title come nel post, date/orari/luogo/prezzo solo se scritti (mai inventati), url del post, note `Dal post Instagram del GG/MM`, cat secondo il contenuto (Concerto, Teatro, Cinema, Corso, Incontro, Festa…). Ignora post senza data o fuori provincia. Se il browser non risponde, salta la fonte e lascia i dati esistenti. |
| `dice` | https://dice.fm/browse/milano-5d68e89f7f285e094f60b00e | **Browser integrato** (WebFetch e shell sono bloccati). Apri la pagina, poi in-page `fetch` della pagina principale e delle sottocategorie (`/music/gig`, `/music/dj`, `/music/party`, `/culture/art`, `/culture/film`, `/culture/comedy`, `/culture/theatre`, `/culture/talks`, `/culture/workshop`, `/culture/social`, `/culture/wellbeing`, sempre `?lng=it`) e leggi `props.pageProps.events` dal `__NEXT_DATA__`. Tieni solo: prezzo (`price.amount_from` o `price.amount`, in centesimi) < 4000; indirizzo venue con CAP 200xx–201xx (Milano e provincia); fine evento ≥ oggi e inizio entro ~60 giorni. Escludi venue BIKO (già fonte propria). Orari in Europe/Rome da `dates.event_start_date`/`event_end_date`. url `https://dice.fm/event/<id>`; price `Gratis` / `11,50 €` / `Da 7 €` (se amount_from); note `Biglietti su DICE` (+ ` · sold out` se status sold-out). cat: gig→Concerto (group Concerti), dj→DJ set, party→Party, art→Mostra, film→Cinema, comedy→Stand-up, theatre→Teatro, talks→Incontro, workshop→Corso, social→Socialità, wellbeing→Benessere; spettacoli per bambini (es. "3/7 anni") → kids `per`. Se il browser non risponde, salta la fonte e lascia i dati esistenti. |
| `milanoguida` | https://www.milanoguida.com/calendario/ | **Browser integrato** (calendario caricato via JavaScript). Attendi le schede `a.ec`, clicca "Carica altre visite guidate" finché copri 30 giorni da oggi. Per scheda: `.ec-top` ("5 Dic 11:00", durata `.ec-d`, prezzo `€NN` oppure "Sold out"), luogo `.ec-cb`, titolo `.ec-tt`, url = href. Tieni solo luogo `Milano`, non sold out, da oggi a oggi+30. venue `Milano`, price `NN €`, end_time = inizio + durata, cat Visita, note `Visita guidata Milanoguida · durata <d> · prenotazione online`; titoli con "bambini" → kids `per`. Poi **accorpa**: stessa visita in ≥3 giorni diversi → un solo evento con start = prima data, end = ultima, time vuoto, price `da <minimo>`, note `Visita guidata Milanoguida, più date: 5/12, 6/12, … · orari e posti sul link` (finisce nel box In corso); stessa visita più volte nello stesso giorno → un evento con il primo orario e `· orari: 11:00, 15:00` nella note. |
| `libri-corti` | https://www.eventbrite.it/o/121390550061 | **Browser integrato** (Eventbrite blocca WebFetch). Apri la pagina organizzatore, raccogli i link `/e/` della scheda *Prossimo*, apri ciascun evento e leggi il JSON-LD (`script[type="application/ld+json"]` con `startDate`): name, startDate/endDate (Europe/Rome), location (nome + via, città), offers.lowPrice (0 → `Gratuito`). url = link evento senza parametri, note `Prenotazione su Eventbrite`, cat Incontro (bookclub). |
| `regione-lombardia` | https://experience.regione.lombardia.it/it/esplora-eventi?day=all | **Browser integrato** (WebFetch bloccato). In-page `fetch` di `/it/esplora-eventi?day=all&tag_id=&start_date=&end_date=&type=false&event-page=N&per-page=9` (N=1..8), card con link "Scopri di più"; poi `fetch` di ogni pagina evento per orari/luogo/note. Tieni solo eventi a Milano di tipo culturale/tempo libero aperti al pubblico (mostre, concerti, rassegne). Escludi convegni istituzionali, eventi in streaming, fuori Milano, e Nativitas (già da Milano da Scrocco). Prezzo solo se indicato. |
| `materia-talk`, `lafil`, `nohma`, `istituto-svizzero`, `centro-culturale-milano`, `alveare`, `compagnia-carnevale`, `instituto-cervantes`, `fondazione-perini` | Organizzatori Eventbrite: /o/72964137573, /o/47245085683, /o/66305017763, /o/17477006626, /o/31055758153, /o/17358545160, /o/110497569241, /o/18026064313, /o/29492052301 | **Browser integrato**. Dalla pagina eventbrite.it già aperta: XMLHttpRequest su `/o/<id>` per i link `/e/`, poi XMLHttpRequest su ogni `/e/...` e JSON-LD (startDate, endDate, location, offers lowPrice/availability). Tieni: Milano e provincia, non SoldOut, da oggi a +60 gg. Escludi: attività per scuole (Cervantes), percorsi/corsi a pacchetto pluri-mese, eventi già presenti in altre fonti (DICE, Eventbrite libri). Free → `Gratuito`; kids `per` per fasce d'età bambini; cat secondo il contenuto. |
| `eventbrite-libri` | https://www.eventbrite.it/d/italy--milano/presentazione-libro/ | **Browser integrato**. Dalla pagina di ricerca leggi gli eventi dal JSON-LD (`itemListElement`, pagine `?page=1..4` via XMLHttpRequest), poi apri ogni evento (navigazione, i link .com non si leggono via XHR) e prendi dal JSON-LD orari, luogo, `offers` (lowPrice/highPrice, availability). Tieni solo: eventi davvero sui libri (presentazioni, bookclub, gruppi di lettura, letture, book swap), CAP 200xx–201xx, non `SoldOut`, da oggi a +60 giorni. Escludi seminari/corsi per autori e self-publishing, networking, concerti, corsi non letterari, tour "Colonna Vilasi". price `Gratuito` se 0, altrimenti `N €` o `Da N €`; note `Prenotazione su Eventbrite`; cat `Presentazione libro` o `Bookclub`; letture per bambini → kids `per`. Non duplicare eventi già presenti (es. Libri Corti). |
| `milano-da-scrocco` | https://www.milanodascrocco.com/eventi.php | **Browser integrato**: apri la pagina e nella pagina esegui `await fetch('/dmxConnect/api/frontend/lista_eventi_by_date.php?vardate=<OGGI>T00%3A00%3A00&startdate=<G>-<MonthName>-<AAAA>&enddate=<OGGI+2 mesi>%2000%3A00%3A00.000').then(r=>r.json())`; prendi gli eventi unici di `repeatDatew[].query[]` (evento_name, start_date, end_date, ora_inizio/minuti_inizio, ora_fine/minuti_fine; ore 0 = non indicato). url `https://www.milanodascrocco.com/evento.php?nome=<evento_slug>`, venue `Milano`, price `Gratis / low cost`. cat: Mostra / Mercatino / Festival / Serata / Teatro / Laboratorio / Natale / Incontro. |
| `teatri-possibili` | https://www.teatripossibili.it/eventi/elenco/ | WebFetch. Spettacoli → Teatro, seminari/open day → Corso, club del cinema → Cinema, club del libro → Incontro. |
| `triennale` | https://triennale.org/program/mostre , /program/performance , /program/public-program | **Browser integrato** (le pagine si caricano via JavaScript). In ogni pagina scorri fino in fondo e leggi le schede `a[href*="/eventi/"]` (tipo, titolo, data/ora, "Gratuito"). venue `Triennale Milano, viale Alemagna 6`, url `https://triennale.org/eventi/<slug>`. Mostre "Fino al …": start = oggi, end = data indicata; salta la collezione permanente e Costantino Nivola (già in Milano da Scrocco). Tipi: MOSTRA→Mostra, SPETTACOLO→Teatro, CONCERTO/PERFORMANCE/LISTENING SESSION→Musica, CLUBBING→Ballo, INCONTRO/PRESENTAZIONE→Incontro, LABORATORIO→Laboratorio. "SLAM" → note `Rassegna SLAM`; "Sold out" → note. |
| `biblioteche-milano` | https://milano.biblioteche.it/events | **Browser integrato** (il sito fa un controllo anti-bot). Dalla pagina, con `fetch('/events?start=N')` (N = 0, 25, 50…) e DOMParser leggi gli `article[typeof="Event"]`: titolo `h4`, biblioteca `.library`, date da `p.when time[datetime]` (prima = start, seconda = end), orari "dalle HH:MM alle HH:MM", categorie `p.categories a`. venue `Biblioteca <nome>`, url assoluto del link `h4 a`, note `Biblioteche di Milano · <categorie>`. cat: MOSTRE→Mostra, SPETTACOLI (film/cineclub)→Cinema altrimenti Teatro/Concerto, CORSI - LABORATORI→Corso, GIOCHI→Socialità, letture/gruppi di lettura/incontri→Incontro, volontariato (es. orto condiviso)→Volontariato. Categoria "Bambini - Ragazzi" → `"kids": "per"`. price `Gratuito` solo se la pagina dell'evento dice gratuito/ingresso libero. |
| `volontari-per-milano` | https://volontariato.comune.milano.it/eventi/volontari-per-milano (`?page=0..N`) | **Browser integrato** o WebFetch. Schede `ul.box_badge > li`: titolo, riga descrizione (episodico/continuativo, giorni), area, data (`Dal GG/MM/AAAA` o `GG/MM/AAAA`), "Concluso". Salta le concluse e la scheda informativa "Fare volontariato a Milano". **Episodiche con data** → evento normale (cat Volontariato, data = giorno indicato). **Continuative** → start = data "Dal", end = fine indicata nel testo (es. "fino a dicembre 2026") oppure, se non indicata, oggi + 90 giorni con note `… · senza data di fine indicata`. venue `Milano`, note `Volontariato continuativo (<area>) · <giorni/requisiti>`. |
| `bam` | https://bam.milano.it/programma/ | WebFetch o browser. Eventi gratuiti della Biblioteca degli Alberi; d'inverno spesso "Nessun evento disponibile" → file vuoto `[]`. venue `BAM – Biblioteca degli Alberi, via De Castillia`, price `Gratuito`. |
| `planetario` | https://booking.lofficina.eu/Sito/Default.aspx?partner=PLAN | WebFetch. title `Planetario · <titolo>`, venue `Civico Planetario Ulrico Hoepli, corso Venezia 57`, cat Planetario, url = link Acquisto.aspx dell'evento, note `Prenotazione online su LOfficina`. |

MilanoToday è stata rimossa dalle fonti (bloccata, 403): non aggiungerla.

## Proposte dal modulo

Foglio: https://docs.google.com/spreadsheets/d/1Gw3QjCE6FR8nz6wYtKMdDQSMe1hSIp24vqcM71I_NL0 (scheda "Risposte del modulo 1").
Colonne: A data, B link, C prezzo/gratis, D info aggiuntive, E nome, F **Approvato** (sì/no, la compila Marco), G **Pubblicato** (la compila Claude).

- Righe con F = `sì` e G vuota: apri il link, ricava l'evento (usa C e D per completare), aggiungilo a `data/sources/proposte.json`, poi scrivi in G la data `GG/MM/AAAA`.
  Se il link è una **fonte** (sito/profilo con tanti eventi) e non un singolo evento, non aggiungerla: scrivi in G `fonte – da valutare` e segnalala a Marco.
- Righe con F vuota: non pubblicarle, elencale nel riepilogo come "in attesa di approvazione".
- Righe con F = `no`: ignorale.
