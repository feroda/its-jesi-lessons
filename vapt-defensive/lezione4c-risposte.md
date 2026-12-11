# Lezione 4c: risposte del ripasso pre-verifica

Solo per il docente: non va nel repo. Slide: `vapt-defensive/slides/Lezione4c-ripasso-pre-verifica.pdf` (27 slide).

## Cosa resta fuori, apposta

I casi sono diversi da quelli della verifica. Non ci sono: la domanda dell'attaccante (C2), il delta report Gone/Same/New (B6), il falso positivo con override (B3, qui la riga D è **vera**), l'IP pubblico della scuola (A10), NETMAP (A15), la persistenza delle regole (A9).

Concetti della verifica che il ripasso tocca con un altro caso: rischio/minaccia/vulnerabilità (A1), autorizzazione (A3), scadenze NIS2 (A5), DOCKER-USER (A7), stati di nmap (A13), ordine delle regole (B7), ordine KEV/EPSS/CVSS e righe senza CVE (B1, B2, C1), riga CSV (B4), tre righe per chi non è tecnico (B5). Se uno ti sembra troppo vicino, salta la slide.

## Parte 1: sigle

Le risposte dei giri 1-5 sono nelle slide (giri 1-4 presi da `glossario.py`). Sul giro 5 insistere su due coppie che pesano nella verifica:

- **EPSS e KEV**: EPSS è una previsione (probabilità nei prossimi 30 giorni), KEV è un fatto (già sfruttata). Per questo KEV viene prima di tutto.
- **CVSS e QoD**: il CVSS è la gravità della falla, il QoD l'affidabilità del rilevamento. Un 9.8 con QoD 30% è un'ipotesi, non un fatto.

## Parte 2: domande lampo

1. **Portatile sul treno.** Vulnerabilità: disco non cifrato. Minaccia: chi trova o ruba il portatile. Rischio: che i dati vengano letti (probabilità per impatto). Cifrare il disco riduce la vulnerabilità, non la minaccia.
2. **Server di posta accanto al sito.** No: l'autorizzazione vale per il perimetro scritto nelle regole d'ingaggio. Fuori perimetro è accesso non autorizzato, anche se "è lì accanto". Serve un'estensione scritta.
3. **24 ore, 72 ore, un mese.** Al CSIRT Italia (ACN): entro 24 ore da quando ve ne accorgete la pre-notifica, entro 72 ore la notifica con la prima valutazione, entro un mese la relazione finale.
4. **DROP in INPUT, Prometheus risponde ancora.** La porta pubblicata da Docker passa dal DNAT e poi dalla catena FORWARD, non da INPUT. La regola va in DOCKER-USER, che Docker valuta prima delle sue.
5. **LOG dopo il DROP** (slide 16). Le regole si leggono in ordine e il DROP decide: il pacchetto si ferma lì e non arriva mai al LOG. Il LOG invece non decide, scrive e passa avanti. Correzione: LOG prima del DROP (dopo i RETURN degli ammessi).
6. **nmap** (slide 17). `open`: c'è un servizio che risponde (OpenSSH, versione dal banner). `filtered`: un firewall scarta i pacchetti, nmap non sa se dietro c'è qualcosa. `closed`: l'host risponde ma su quella porta non ascolta nessuno.
7. **Chi è acceso, senza toccare le porte**: `sudo nmap -sn 192.168.81.0/24`.

## Parte 3: il piano di rientro (agenzia di viaggi)

### Passo 1: l'ordine

Ordine proposto: **B, A, D, C, E**. A e B si possono scambiare, se motivato.

- **B prima** (o seconda): niente CVE, quindi EPSS e KEV n.a., ma per sfruttarla basta un browser. I dati dei clienti potrebbero essere già usciti. Si toglie in cinque minuti.
- **A**: in KEV, già sfruttata, e il sito è esposto su Internet. Prima di lunedì, quando arrivano le prenotazioni.
- **D**: vera (passo 2), EPSS 0.35, ma il gestionale è interno.
- **C**: CVSS più alto (9.1) ma EPSS 0.03, non in KEV, interno. Grave se sfruttata, poco probabile. L'errore tipico è metterla prima.
- **E**: anche lei senza CVE, ma per sfruttarla serve un attaccante in mezzo alla connessione e i browser moderni non usano TLS 1.0 e 1.1. **Senza CVE non vuol dire né in cima né in fondo**: si ragiona su cosa serve all'attaccante.

### Passo 2: la riga D

**Vera.** Installata `deb12u1`, corretta in `deb12u2`: la versione installata è più vecchia di quella corretta. La prova sono le due righe: il security tracker e `dpkg -l`. Domanda in più, a voce se c'è tempo: con `deb12u2` installata sarebbe stato un falso positivo (backporting: Debian corregge senza cambiare il numero 4.17.12).

### Passo 3: il piano

| Priorità | Riga | Azione | Chi | Entro | Verifica |
|---|---|---|---|---|---|
| 1 | B | togliere `/backup/clienti.sql`, disattivare l'elenco delle cartelle; nei log di accesso cercare chi l'ha scaricato | sistemista; la titolare se il file è stato scaricato | oggi, subito | retest Gone; `curl` sul file dà 404 o 403 |
| 2 | A | aggiornare il plugin delle prenotazioni | chi gestisce il sito | 24 h, comunque prima di lunedì | retest Gone nel delta report |
| 3 | D | aggiornare samba a `deb12u2` e riavviare il servizio | sistemista | una settimana | `dpkg -l` mostra `deb12u2`; retest Gone |
| 4 | C | aggiornare la libreria immagini | sistemista | prossima finestra di manutenzione, entro 30 giorni | retest Gone |
| 5 | E | lasciare attivi solo TLS 1.2 e 1.3 | chi gestisce il sito | 30 giorni | retest Gone |

Su B: se nei log risulta scaricato da qualcuno, è una possibile violazione di dati personali e la titolare va avvisata subito (eventuale notifica al Garante). Non è oggetto della verifica: dirlo solo se esce.

### Passo 4: la riga CSV di A

```
2;Plugin prenotazioni, SQL injection;CVE-2026-1101;203.0.113.20;8.8;0.62;sì;aggiornare il plugin;chi gestisce il sito;24 h;retest, riga Gone nel delta report
```

Errori da far notare: campi mancanti o fuori ordine, "Chi: qualcuno", "Verifica: fatto".

### Passo 5: tre righe per la titolare (riga B)

> Sul sito c'era una copia dell'archivio dei clienti che chiunque poteva scaricare con un browser, senza password.
> Il sistemista l'ha tolta oggi stesso, ed entro domani controlla nei registri del sito se qualcuno l'ha già scaricata.
> Se è successo, i dati dei clienti sono usciti dall'agenzia: dovremo decidere insieme se avvisare i clienti e le autorità.

Controllo: nessuna sigla (né CVE, né CVSS, né Mitigation, né SQL).
