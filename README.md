# G-stars bet — starter app

Prototipo mobile-first con React + Vite e backend Node/Express.

## Requisiti
- Node.js (consigliata una versione LTS supportata)
- npm
- Chiave API-Football v3

## Avvio su Windows

1. Estrai la cartella `g-stars-bet`.
2. Apri la cartella in Esplora file.
3. Clicca sulla barra del percorso, scrivi `cmd` e premi Invio.
4. Esegui:

   ```bash
   npm install
   ```

5. Crea una copia di `.env.example` e chiamala `.env`.
   Puoi farlo da CMD con:

   ```bash
   copy .env.example .env
   ```

6. Apri `.env` con Blocco note e sostituisci `INCOLLA_LA_TUA_CHIAVE_QUI` con la tua API Key API-Football. Non condividere il file.
7. Avvia:

   ```bash
   npm run dev
   ```

8. Apri nel browser: http://localhost:5173

## Sicurezza
- La API Key viene letta esclusivamente dal backend tramite `process.env.API_FOOTBALL_KEY`.
- Non inserire mai la chiave in `client/`.
- Non caricare `.env` su GitHub e non inviarlo in chat.

## Dati e limiti attuali
- Live: legge `/fixtures?live=all`, poi filtra i cinque campionati (Premier League 39, La Liga 140, Serie A 135, Bundesliga 78, Ligue 1 61).
- Oggi: legge le partite della data corrente e filtra gli stessi campionati.
- Cache locale: 45 secondi per live e 5 minuti per la lista giornaliera per contenere il consumo API.
- Analisi: usa l'endpoint `/predictions` di API-Football quando disponibile. È una previsione del fornitore, non un modello IA proprietario.
- I mercati corner/cartellini/prossimo gol sono indicati come mercati pianificati: non vengono inventate percentuali.
- Per un'app pubblica serviranno autenticazione, database persistente, rate limiting, monitoraggio dei consumi e hosting HTTPS.

Documentazione ufficiale: https://www.api-football.com/documentation-v3
