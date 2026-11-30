# Lezione 4b: ripasso e simulazione, note del docente

Fuori dal repo: contiene le risposte. Le slide sono `vapt-defensive/slides/Lezione4b-ripasso-e-simulazione.pdf`.

## Prima della lezione

- Ogni squadra deve avere il proprio report Greenbone della lezione 4 (Full and fast con credenziali sul server della squadra). Se una squadra non l'ha finito, tenere pronto un export CSV del report di `lab01-server` fatto dal docente.
- Il server della squadra deve essere raggiungibile in SSH per leggere (`dpkg -l`, `apt changelog`): `ssh -J docente@192.168.6.241 ...` o gli accessi delle squadre.
- I PC dell'aula devono uscire su Internet per EPSS (`api.first.org`) e KEV (`cisa.gov`).
- Su `lab01-server` le vulnerabilità vere sono OpenSSH 1:9.2p1-2 (CVE-2024-6387 regreSSHion, Terrapin CVE-2023-48795), nginx 1.22.1-9, PostgreSQL 15.3 con postgres/postgres, vsftpd con anonimo (vedi `lab01-servizi-vulnerabili.md`). È probabile che il report le contenga: usarle come esempio di priorità.

## Ripasso: risposte attese

### Lezione 1: valutare la sicurezza
1. **Vulnerabilità** = la debolezza; **minaccia** = chi o cosa la può sfruttare; **rischio** = probabilità × impatto. Esempio della slide: Grafana con admin/admin raggiungibile da Internet.
2. Nel **PT** si sfruttano, entro regole precise. Nella VA si elencano, con voto e rimedio.
3. L'**autorizzazione scritta** di chi ha il potere di darla (art. 615-ter c.p., accesso abusivo) e le **regole d'ingaggio**: perimetro, orari, cosa è vietato, chi chiamare, cosa fare con i dati personali.
4. **White box** sa tutto (documenti e codice), grey box qualcosa (utente normale), black box niente (estraneo).

### Lezione 1: NIS2
1. **D.Lgs. 138/2024**, in vigore dal 16/10/2024 (recepisce la direttiva UE 2022/2555).
2. Art. 24 lettere **e)** (gestione delle vulnerabilità) e **f)** (verificare che le misure funzionino).
3. Art. 25, al CSIRT Italia: **24 h** pre-notifica (è doloso?), **72 h** notifica (gravità, impatto, indicatori), **un mese** relazione finale (causa, rimedi). Le 24 ore partono da quando ve ne accorgete.
4. **Agenzia per la Cybersicurezza Nazionale**: può imporre audit e scansioni di sicurezza (art. 35), fatti da organismi indipendenti a spese dell'azienda (art. 34).

### Lezioni 1 e 2: porte e firewall
1. Il traffico verso i container passa da **FORWARD**, non da INPUT, e Docker lo manda nella catena **DOCKER-USER**, che è quella riservata a noi.
2. Le regole si leggono in ordine e la prima che decide vince: se il DROP venisse prima, anche gli ammessi sarebbero scartati.
3. **No**: in IPv6 la connessione la riceve docker-proxy e non passa da DOCKER-USER. Correzione: pubblicare le porte su `0.0.0.0:` nel compose, e verificare con `ss -ltnp` (nessun `[::]`) e `curl -6`.
4. **No**, iptables lavora in memoria. Script `/usr/local/sbin/docker-user.sh` lanciato da una unit systemd `After=docker.service`, poi `reboot` e `iptables -L DOCKER-USER -n -v` per verificare.

### Lezione 2: chi sei, non da dove
1. A scuola tutti escono con lo **stesso IP pubblico**: autorizzare l'IP vuol dire autorizzare tutta la scuola. Il filtro per IP è il primo strato, non la soluzione.
2. **No**: `auth_enabled` riguarda i tenant (uno solo con false, più tenant con true e header `X-Scope-OrgID`). Loki non chiede mai una password: la chiede nginx davanti.
3. Un solo ingresso cifrato (TLS, 443) con password (`auth_basic`); le porte dei servizi non si pubblicano più.
4. **È acceso?** (`docker compose ps`), **cosa risponde?** (status nei log di Alloy), **chi risponde?** (Loki o nginx: il 404 di Loki indicava il percorso sbagliato in `proxy_pass`).

### Lezione 3: inventario e nmap
1. Non si protegge ciò che non si sa di avere; NIS2 art. 24 lettera i) (asset). La scansione serve a trovare quello che nell'inventario non c'è.
2. `-sn` chi è acceso, senza porte; `-sV` la versione dei servizi; `-p-` tutte le 65535 porte.
3. **closed**: l'host c'è ma nessuno ascolta; **filtered**: nessuna risposta, un firewall scarta.
4. Nel log del kernel, quindi nel journal; Alloy lo legge e lo manda a Loki; in Grafana si cerca per esempio `|= "BLOCCATO 3100"`.

### Lezione 3a: il laboratorio
1. Le **VLAN** (port group lab-01 601, lab-02 602, ...) su un vSwitch senza uplink, e un router per copia.
2. Con un **alias per squadra**: il router traduce 192.168.81.x (squadra 1) o 82.x (squadra 2) in 192.168.8.x con **NETMAP**; Greenbone ha una rotta per ogni alias verso il router giusto.
3. **hostname**, **machine-id**, **chiavi host SSH** (più l'indirizzo IP).
4. A raggiungere le VM interne **passando dal router** (192.168.6.241): è il `-J` scritto una volta sola nel `~/.ssh/config`.

### Lezione 4: Greenbone
1. Entra in SSH e legge i **pacchetti installati**: QoD 97% (package) invece di 80% o 30% (banner), quindi molti meno falsi positivi da backporting.
2. Il filtro di partenza nasconde le righe sotto il **70%** di QoD: è una riga da banner poco affidabile.
3. **CVSS** quanto è grave se viene sfruttata; **EPSS** probabilità che venga sfruttata nei prossimi 30 giorni; **KEV** già sfruttata davvero in attacchi reali.
4. Quando il **retest** la dà come **Gone** nel delta report. Senza nuova scansione è solo sperato.

## Simulazione: cosa aspettarsi

- Ordine atteso delle priorità: prima ciò che è in KEV, poi EPSS alto, poi CVSS alto; a parità, l'host più esposto.
- Errore tipico da far notare: ordinare solo per CVSS.
- Errore tipico: dichiarare falso positivo senza confrontare versione corretta (security tracker) e versione installata (`dpkg -l`, `dpkg --compare-versions`).
- PostgreSQL con postgres/postgres e vsftpd anonimo hanno CVSS non altissimi ma sono sfruttabili subito: buona domanda per la squadra "attaccante" alle presentazioni.
- Le 3 righe per il responsabile: devono dire cosa, entro quando e cosa succede se non si fa, senza sigle.
