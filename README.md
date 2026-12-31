# 🕒 Foglio Ore di Lavoro (PWA)

Una semplice e veloce **Progressive Web App (PWA)** per registrare i turni, calcolare automaticamente le ore lavorate giornaliere e tenere sotto controllo il totale mensile direttamente dal telefono o dal computer.

Funziona completamente **offline** e salva i dati in locale nella memoria del browser (`localStorage`), senza bisogno di server, registrazioni o database esterni.

## ✨ Funzionalità principali

* **Calcolo automatico:** inserisci ora di inizio, ora di fine ed eventuale pausa in minuti (gestisce correttamente anche i turni notturni a cavallo della mezzanotte).
* **Riepilogo mensile in tempo reale:** visualizza subito **Totale Mese**, **Giorni Lavorati** e **Media / Giorno**.
* **Esportazione in CSV:** scarica il riepilogo del mese in formato `.csv` (pronto per essere aperto con Google Sheets o Excel).
* **Installabile su mobile (PWA):** aggiungila alla schermata Home di Android o iPhone e usala a schermo intero come un'app nativa.
* **Privacy totale:** nessun dato lascia il tuo dispositivo.

## 📱 Come usarla e installarla

Apri l'app dal link di GitHub Pages:
`https://tuo-username.github.io/work_hours/`

* **Su Android (Chrome):** tocca il menu (`⋮`) in alto a destra e seleziona **Installa app** o **Aggiungi a schermata Home**.
* **Su iPhone (Safari):** tocca l'icona **Condividi** e seleziona **Aggiungi alla schermata Home**.

## 📂 Struttura del progetto

```text
foglio-ore/
├── index.html      # Interfaccia, logica di calcolo e gestione localStorage
├── manifest.json   # Configurazione PWA (nome, colori, icona)
├── sw.js           # Service Worker per il supporto offline
├── icon.svg        # Icona vettoriale dell'app
└── README.md       # Documentazione del progetto
