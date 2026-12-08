# Ripasso di dinamica: app per iPad

Questa cartella contiene un'app web: un piano di ripasso in due giorni su piano inclinato, corpi a contatto e corpi legati da una fune.
Si pubblica gratis su **GitHub Pages** e poi si installa sull'iPad come un'app vera e propria, con l'icona nella schermata Home. Dopo la prima apertura funziona anche senza internet.

## Cosa c'è nella cartella

| File | A cosa serve |
|---|---|
| `index.html` | L'app vera e propria |
| `manifest.webmanifest` | Nome, colori e icone dell'app |
| `sw.js` | Salva l'app sull'iPad per usarla offline |
| `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | Le icone |
| `LEGGIMI.md` | Queste istruzioni |

---

## Parte 1 · Pubblicarla su GitHub (circa 10 minuti, da computer o da iPad)

1. **Crea un account** su <https://github.com> (gratis): *Sign up*, poi segui i passaggi e conferma l'email.
2. **Crea un repository**: in alto a destra premi **+** → **New repository**.
   - *Repository name*: ad esempio `ripasso-fisica`
   - Lascia **Public**: con l'account gratuito GitHub Pages funziona solo con i repository pubblici.
   - Premi **Create repository**.
3. **Carica i file**: nella pagina del repository premi il link **uploading an existing file**, oppure *Add file* → *Upload files*.
   - Prima estrai lo zip e trascina **i file** che c'erano dentro, non la cartella: `index.html` deve trovarsi nella cartella principale del repository.
   - In basso premi **Commit changes**.
4. **Attiva GitHub Pages**: *Settings* (la rotellina in alto) → nel menu a sinistra **Pages**.
   - In *Build and deployment* → *Source* scegli **Deploy from a branch**.
   - In *Branch* scegli **main** e la cartella **/ (root)**, poi premi **Save**.
5. Aspetta 1 o 2 minuti e ricarica la pagina: in alto comparirà l'indirizzo dell'app, del tipo
   `https://TUONOME.github.io/ripasso-fisica/`

> Se l'indirizzo dà l'errore 404, aspetta ancora un minuto. Controlla anche che `index.html` sia nella cartella principale e non dentro una sottocartella.

## Parte 2 · Installarla sull'iPad

1. Apri l'indirizzo con **Safari**: deve essere proprio Safari.
2. Premi il pulsante **Condividi** (il quadrato con la freccia verso l'alto).
3. Scegli **Aggiungi alla schermata Home**, controlla il nome «Ripasso» e premi **Aggiungi**.
4. Ora sulla schermata Home c'è l'icona blu con il piano inclinato: l'app si apre a tutto schermo, senza la barra di Safari.
5. Aprila una volta con internet attivo: da quel momento funziona anche offline.

## Cose utili da sapere

- **Spunte**: gli esercizi segnati come fatti restano salvati sull'iPad, solo in quell'app. Il pulsante *Azzera spunte* le cancella tutte.
- **Modificare l'app**: su GitHub apri `index.html` e premi la matita, oppure carica una nuova versione del file con *Upload files*. Dopo un paio di minuti riapri l'app con internet attivo e vedrai la versione aggiornata.
- **Privacy**: un repository pubblico può essere visto da chiunque abbia il link. L'app non contiene dati personali.
- Senza GitHub, puoi anche aprire `index.html` direttamente da un computer (doppio clic). In quel caso però non si installa sull'iPad e non funziona offline.
