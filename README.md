# Portfolio di Sara Cecchini

Sito personale in HTML, Sass e Bootstrap 5.3, senza JavaScript.
Online su https://saracecchini.github.io/

## Pagine

- `index.html`: home
- `ecodream.html`: caso studio
- `cv.html`: curriculum
- `contatti.html`: form dimostrativo, non invia dati
- `grazie.html`: conferma del form

## Stili

Gli stili si modificano in `scss/`, mai in `css/main.css`, che viene generato.

    npm install
    npm run watch

- `_tokens.scss`: colori, font e misure
- `_base.scss`: font e regole generali
- `_layout.scss`: struttura con CSS Grid, menu sticky
- `_tipografia.scss`: titoli, testi, link
- `_componenti.scss`: card, pulsanti, form

## Risorse

- Bootstrap 5.3.8, licenza MIT
- Geist e Geist Mono, licenza SIL Open Font License
