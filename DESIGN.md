# Design: Smarmellopoly

Stile generale: **gioco da tavolo di compravendita, moderno e giovanile**. Il linguaggio del genere (caselle, contratti con la fascia colorata, pedine) senza il marchio di nessun gioco esistente: niente logo rosso a rettangolo, niente mascotte coi baffi, niente palette menta/crema del tabellone classico.

Applicato finora: schermata iniziale (`homeHTML()` in `gioco.html`, classi `.home`, `.track`, `.tile`, `.hdeed`, `.hbtn`). Le altre schermate usano ancora il vecchio stile e vanno rifatte una alla volta.

## Fondo

La foto `sfondo.jpg` resta lo sfondo di tutte le schermate fuori dal tabellone: `center 22% / cover`, fissa, con una velatura blu notte che scurisce verso il basso (`rgba(18,20,96,.38)` → `.8` → `.96`). Le caselle e i contratti stanno direttamente sulla foto, senza fasce di colore dietro; un'ombra morbida li stacca. Il testo sul fondo ha un'ombra leggera blu notte per restare leggibile sopra i volti.

## Colori (token `--h-*` in `:root`)

| Token | Valore | Ruolo |
|---|---|---|
| `--h-board` | `#1f23a6` | Piano di gioco: il fondo di ogni schermata |
| `--h-board2` | `#181b8a` | Binari della pista, zone incassate |
| `--h-paper` | `#fffaf0` | Cartoncino: caselle, contratti, carte |
| `--h-paper2` | `#ece4d3` | Righe e separatori sul cartoncino |
| `--h-ink` | `#14164a` | Testo sul cartoncino |
| `--h-ink2` | `#55587f` | Testo secondario sul cartoncino |
| `--h-on` / `--h-dim` | `#f1f2ff` / `#c3c7f7` | Testo sul blu |
| `--h-juice` | `#ffbe1a` | Solo l'azione principale e la pedina |
| `--h-go` / `--h-club` | `#22b46a` / `#d43f8d` | Caselle d'angolo |

I colori dei gruppi di città (`GROUPS[].c`) sono la palette d'accento: fasce delle caselle e intestazioni dei contratti.

## Tipografia

- Titoli: **Bricolage Grotesque** 800, larghezza 86, interlinea 0.88, max 6rem.
- Testo e interfaccia: **Figtree** 500–800.
- Cifre in euro sempre `tabular-nums`.

## Componenti

- **Titolo**: SMARMELLOPOLY🧃 è una parola unica, sempre su una riga, tutto bianco (`white-space:nowrap`, dimensione `min(5.5rem,10.2vw)`).
- **Casella** (`.tile`): cartoncino con in alto la sagoma della città presa dal tabellone (`skyline(s)`, nel colore del gruppo), nome in maiuscolo, prezzo in basso. Angoli 9px.
- **Contratto** (`.hdeed`): cartoncino 18px di raggio, intestazione piena col colore del gruppo, righe a tabella separate da tratteggio. Si inclina leggermente (−3°), altri contratti a ventaglio dietro.
- **Pulsante** (`.hbtn`): tasto pressabile, raggio 14px, bordo inferiore interno più scuro; il principale è giallo succo. Alla pressione scende di 2px e scala a 0.97.
- **Pedina** (`.htok`): cerchio giallo con bordo cartoncino e icona della pedina.

## Tabellone sulla TV

Applicato con `body.tvmode`: ridefinisce i vecchi token (`--felt`, `--cell`, `--accent`…) sui valori del nuovo mondo, quindi caselle, centro e finestre cambiano insieme.

- Fondo pagina: la foto con velatura blu notte più fitta (`.86` → `.97`).
- Caselle: cartoncino `--h-paper` con le sagome delle città. Centro: blu tavolo con la foto al 15% e la scritta SMARMELLOPOLY🧃 in filigrana, su una riga.
- Giocatori e Banca: tessere di cartoncino con una striscia sottile del colore del giocatore a sinistra; chi è di turno ha l'anello giallo succo.
- Pulsanti: tasti pressabili come in home; il principale giallo, "Nuova partita" rosso.

## Telefono

Applicato con `body.phonemode` (link `#g-<codice>`): stessa foto di sfondo con velatura blu notte.

- In alto la tessera del giocatore in cartoncino, con la striscia del suo colore a sinistra e i soldi grandi in Bricolage Grotesque.
- Ogni sezione è un pannello di cartoncino con il titolo in Bricolage Grotesque, minuscolo, al posto delle vecchie etichette maiuscole.
- Pulsanti sul cartoncino: cartoncino più scuro (`--h-paper2`); l'azione principale gialla, a tutta larghezza.
- Niente emoji come icone nei pulsanti.

## Movimento

Un solo momento per schermata. In home: la pedina salta casella per casella fino a una città e la casella si solleva. Ease `cubic-bezier(.23,1,.32,1)`. Con `prefers-reduced-motion` tutto è già fermo nella posizione finale.
