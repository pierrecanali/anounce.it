# anounce.it

Sito musicale personale. Pagina singola, statica, grafica minimale su fondo scuro.

## Tecnologia
- HTML5 + CSS puro in un unico file (`index.html`), nessun framework, nessuna dipendenza esterna, nessun JavaScript.
- Font di sistema (sans + monospace), nessun caricamento da Google Fonts.
- Responsive (breakpoint 700px) e rispettoso di `prefers-reduced-motion`.

## Sezioni
Hero · Ultima uscita (copertina, link alle piattaforme, tracklist) · Live · Bio · Contatti.

## Da personalizzare
Tutti i testi, la copertina, le date live, l'email e i link `href="#"` sono segnaposto.

## Pubblicazione
Il sito è servito da Cloudflare Workers (Worker `anounce-it`, configurazione in `wrangler.jsonc`), collegato a questo repo: ogni push su `main` viene pubblicato automaticamente su https://anounce.it.
