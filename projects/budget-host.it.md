# Budget per host di affitti brevi

[English](budget-host.md) | Italiano | [Tutti i progetti](../README.it.md)

Conti e imposta di soggiorno per chi affitta appartamenti ai turisti. Il nome
del prodotto è ancora da scegliere.

## Descrizione

Chi affitta uno o due appartamenti fa sempre le stesse domande nei gruppi di
host: quanta imposta di soggiorno devo versare, e entro quando; cosa paga Airbnb
al posto mio e cosa no; quanto guadagno davvero, tolte pulizie e bollette. Quasi
tutti tengono le risposte su un quaderno o a memoria.

Il prodotto tiene i conti chiari e l'imposta di soggiorno sempre in vista, con
in cima alla pagina quanto c'è da versare adesso. Nasce da uno strumento già in
uso per un appartamento di famiglia a Firenze, dove più di un anno di conti
torna al centesimo con le dichiarazioni mensili al Comune. Il passo successivo è
offrirlo ad altri host, in abbonamento.

## Funzionalità

Già funzionanti nello strumento di partenza:

- Entrate e spese, con i tipi di spesa pronti e chi ha pagato ciascuna.
- Prenotazioni con il numero di ospiti che pagano l'imposta e di quelli esenti.
- Imposta di soggiorno mese per mese: quanto deve l'host, quanto riscuote e
  versa da sola la piattaforma, quanto è stato versato e la differenza.
- Riepilogo dell'anno e del mese: incassi, spese, guadagno, incassi per canale.

Previste per la prima versione:

- Iscrizione senza aiuto, con uno o più appartamenti, anche in città diverse.
- Prenotazioni lette dal link del calendario di Airbnb e Booking; l'host
  aggiunge solo il numero di ospiti.
- Scadenze e promemoria via email: dichiarazione mensile, versamento
  dell'imposta, schedina degli ospiti entro un giorno dall'arrivo, dichiarazione
  annuale.
- Più persone sugli stessi conti: il titolare dell'abbonamento invita chi lo
  aiuta, per esempio un co-host o la commercialista.
- Tutti i dati scaricabili in qualsiasi momento.

## Note tecniche

- Le regole dell'imposta di soggiorno appartengono a ogni appartamento e sono
  dati, non codice: il prodotto funziona in qualunque Comune fin dall'inizio,
  con Firenze già compilata.
- Non si chiedono password della banca o delle piattaforme: le prenotazioni
  arrivano solo dal link del calendario che le piattaforme danno a ogni host.
- Chi gestisce il servizio non ha accesso ai dati degli host; se serve aiuto,
  è l'host a invitarlo come qualunque altro aiutante.
- Prima del lancio i calcoli verranno provati sui dati veri dello strumento di
  partenza.
- Non è un channel manager e non dà consigli fiscali: calcola e ricorda, le
  scelte restano dell'host e del suo commercialista.
- Scritto per chi non è pratico di computer: parole semplici, una cosa per
  schermata, prima di tutto il telefono.

## Tecnologie

| Area | Strumenti |
| --- | --- |
| Strumento di partenza | Fogli Google con una pagina web in Apps Script |
| Prodotto previsto | Next.js, TypeScript, Supabase, Tailwind CSS, abbonamenti con carta, fatturazione elettronica |

## Stato

Lo strumento di partenza è in uso con dati veri. Il prodotto per gli altri host
è in fase di progetto: requisiti e decisioni di prodotto sono scritti.
