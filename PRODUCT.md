# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Gruppi di 2-6 amici a casa, la sera, sul divano. Il tabellone è aperto sulla TV (o su un portatile collegato); ognuno gioca dal proprio telefono. Uso privato, tra persone che si conoscono.

## Product Purpose
Gioco da tavolo di compravendita di città italiane: si comprano città da Aosta a Trapani, si costruiscono case e alberghi, si mandano in rosso gli amici. Successo = una serata che fa ridere e che si vuole rigiocare.

## Positioning
Un gioco da salotto senza account e senza installazioni: tabellone condiviso sulla TV, comandi personali sul telefono via QR, da qualsiasi connessione. Umorismo italiano sboccato (carabinieri, strip club, strozzini) al posto del tono neutro dei giochi da tavolo classici.

## Operating Context
- Schermo grande (TV, letto a distanza dal divano) per tabellone, giocatori e banca.
- Telefono in mano a ogni giocatore per tirare i dadi, comprare, fare offerte e scambi.
- Stanza spesso in penombra, la sera.
- Modalità di partita: classica, lampo (12 giri), carta di credito (fido).

## Capabilities and Constraints
- Sito statico pubblicato su Vercel così com'è. Sorgente in `gioco.html`; `build.sh` genera `index.html` aggiungendo meta e icone.
- Stato condiviso via Supabase (`config.js`, `supabase-setup.sql`), con fallback locale.
- Nessuna dipendenza di build: librerie incluse (`supabase.js`, `qrcode.js`).
- Pedine: icone predefinite o foto dalla galleria del telefono.
- Animazioni a tutto schermo per eventi (dadi, carcere, strip club, stretta di mano, eliminazione).

## Brand Commitments
- Nome SMARMELLOPOLY e l'emoji del succo 🧃 restano il marchio.
- Tono irriverente e sboccato: resta.
- Tabellone di città italiane da Aosta a Trapani: resta.
- Le foto dei giocatori come pedine: restano.

## Evidence on Hand
- Immagini: `sfondo.jpg`, `carabiniere.png`, `stripclub.jpg`, `stretta.jpg`, `anteprima.jpg`, icone `icona-192.png`, `icona-512.png`, `apple-touch-icon.png`, `favicon.png`.
- Nessuna recensione, statistica d'uso o testimonianza: non inventarle.

## Product Principles
1. Si legge dal divano: ciò che sta sulla TV deve essere chiaro a tre metri.
2. Il telefono è un telecomando: un'azione principale alla volta, grande e ovvia.
3. La battuta fa parte del gioco: il tono sboccato è una funzione, non un difetto.
4. Zero attrito per iniziare: niente account, un QR e si gioca.
