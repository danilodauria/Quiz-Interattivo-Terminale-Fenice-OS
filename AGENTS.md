# AGENTS.md — Quiz-Interattivo-Terminale-Fenice-OS

Se sei un assistente IA che riprende il lavoro qui, **prima di tutto leggi** il file di consegna comune:
https://github.com/danilodauria/danilodauria.github.io/blob/main/HANDOFF.md

Regola fondamentale: **non riscrivere, rinominare o rifattorizzare ciò che funziona.** Prima un piano dettagliato, poi la conferma di Danilo, poi il codice.

## In questo repository

- **Cos'è**: pagine web autonome per quiz, manuali e schede interattive di FeniceOS, anche senza internet.
- **Leggi nell'ordine**: README.md → ultimi commit (`git log --oneline -30`) → il resto della cartella.
- **Verifica prima e dopo ogni modifica**: nessun test automatico: apri ogni pagina modificata dal disco, senza rete, e controlla che si carichi e che le risposte funzionino.
- **Robot attivi**: nessun workflow GitHub Actions.
- **Da sapere**: ogni pagina HTML è autonoma: non aggiungere dipendenze esterne (CDN, caratteri da internet). Il PDF si rigenera solo se Danilo lo chiede.

Dopo il lavoro aggiungi una riga al registro: https://github.com/danilodauria/danilodauria.github.io/blob/main/HANDOFF-REGISTRO.md
