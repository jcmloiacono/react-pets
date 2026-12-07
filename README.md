# React Pets

[English](#english) | [Italiano](#italiano)

## English

A small React application presenting pet-care content. The current version renders a sample article and an introduction to the Doguito pet blog using separate components and CSS stylesheets.

### Technology and structure

- React 18 and Create React App.
- `src/pages/Home.jsx` — sample pet-care article.
- `src/pages/Sobre.jsx` — introductory information about the blog.
- `src/assets/css/` — shared and component styles.
- `db.json` — example categories and posts; the current components do not load this file.

### Run locally

Install dependencies and start the development server:

~~~sh
npm ci
npm start
~~~

Open `http://localhost:3000/`. Use `npm run build` to create a production build.

### Current state

This repository contains an early version with static content. React Router, Axios and JSON Server are listed as dependencies, but the current components do not implement routing or load the sample data. The default test in `src/App.test.js` still expects the original Create React App text and needs updating. Build and tests were not run during this documentation review.

## Italiano

Una piccola applicazione React dedicata ai contenuti sulla cura degli animali. La versione attuale mostra un articolo di esempio e una presentazione del blog Doguito, usando componenti separati e fogli di stile CSS.

### Tecnologie e struttura

- React 18 e Create React App.
- `src/pages/Home.jsx` — articolo di esempio sulla cura degli animali.
- `src/pages/Sobre.jsx` — presentazione del blog.
- `src/assets/css/` — stili condivisi e per i componenti.
- `db.json` — categorie e articoli di esempio; i componenti attuali non leggono questo file.

### Avvio locale

Installa le dipendenze e avvia il server di sviluppo:

~~~sh
npm ci
npm start
~~~

Apri `http://localhost:3000/`. Per creare una build di produzione usa `npm run build`.

### Stato attuale

Il repository contiene una versione iniziale con contenuti statici. React Router, Axios e JSON Server sono presenti tra le dipendenze, ma i componenti attuali non implementano il routing e non caricano i dati di esempio. Il test predefinito in `src/App.test.js` cerca ancora il testo originale di Create React App e deve essere aggiornato. Build e test non sono stati eseguiti durante questa revisione della documentazione.
