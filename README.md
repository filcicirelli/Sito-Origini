# Origini Vino & Cucina — Sito web

Sito vetrina statico per il ristorante **Origini Vino & Cucina** di Altamura (BA).

## Struttura

```
/
├── index.html              Home — hero, intro, cantina, piatti manifesto, recensioni
├── il-ristorante.html      Identità, team, valori, orari
├── menu.html               Menu completo con indice rapido alle categorie
├── galleria.html           Mosaico di immagini di piatti e ambiente
├── contatti.html           Form prenotazione, info, mappa Google
├── assets/
│   ├── css/style.css       Foglio di stile (palette verde bosco + bordeaux vino)
│   ├── js/main.js          Interazioni (header, menu mobile, reveal, form)
│   └── img/                Logo + foto piatti e ambiente
├── Immagini/               Cartella di lavoro per foto originali / di scorta
├── sitemap.xml
├── robots.txt
├── vercel.json             Config Vercel (clean URLs, caching, security headers)
└── README.md
```

## Palette colori

- **Verde bosco** `#3D4F3C` (dal logo) — colore primario per testo e navigazione
- **Verde bosco scuro** `#2A372A` — header su sfondi olive, footer
- **Bordeaux vino** `#8C2E3F` (dalla bottiglia del logo) — accent, CTA, dettagli
- **Bordeaux scuro** `#6B1F2C` — hover dei CTA
- **Crema avorio** `#FAF5EA` — sfondo principale
- **Sabbia** `#F0E8D8` — sfondo sezioni alternate

## Font

- **Cormorant Garamond** — titoli (eleganza editoriale)
- **Inter** — testi e UI (leggibilità)

Entrambi via Google Fonts.

## Dati ristorante

- Indirizzo: Via IV Novembre, 30 · 70022 Altamura (BA)
- Telefono: +39 080 645 7928
- Cellulare: +39 328 158 6128
- Email: originicv@gmail.com
- Facebook: Origini vino & cucina | Altamura
- Titolare: Marco Cipriani — Chef: Salvatore Simeone
- Coperti: 45
- Chiuso: domenica sera e lunedì
- Ferie: 15-28 febbraio · 20 agosto - 5 settembre

## Deploy

Pronto per Vercel: drag-and-drop della cartella o push su repository collegato.
Il file `vercel.json` configura clean URLs (es. `/menu` invece di `/menu.html`),
caching aggressivo sugli asset e header di sicurezza base.

## Foto

Le foto in `assets/img/` provengono da due fonti:

- **`pro-*.jpg`** — foto professionali dal reportage di Giacomo Scalera ("Il Pellegrino del Gusto" su ditestaedigola.com, novembre 2025). Alta qualità, usate per hero, subhero, split principali e galleria.
- **`piatto-*.jpg` / `interno.jpg` / `la-sala.jpg`** — foto da Tripadvisor, qualità variabile. Usate come fill della galleria e per alcuni split secondari.

Verifica che si possano usare con licenza (proprietà del ristorante = OK come dichiarato dal cliente).

## Da completare prima del go-live

- [ ] **Verificare URL Facebook** — al momento il link punta a `https://www.facebook.com/originivinoecucina` (best guess). Sostituire con l'URL reale della pagina Facebook del ristorante. Cercare e replace_all `originivinoecucina` nel codice se l'handle è diverso.
- [ ] Sostituire dominio `originivinoecucina.it` se diverso (canonical, OG, sitemap)
- [ ] Verificare i prezzi del menu (sono indicativi, basati su pubblicazioni Accademia e blog Pellegrino del Gusto)
- [ ] Verificare disponibilità tartufo / prezzi tartufo (al momento prezzi suggeriti basati su standard di mercato)
- [ ] Aggiungere P.IVA in footer
- [ ] Aggiungere link Instagram se presente
- [ ] Creare `og.jpg` (1200×630) dedicato per condivisioni social (al momento usa `pro-sala.jpg`)
- [ ] Cookie banner se si aggiungono Google Analytics / Meta Pixel
