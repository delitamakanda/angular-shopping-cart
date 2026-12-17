# Angular Shopping Cart
[![angular-shopping-cart CI](https://github.com/delitamakanda/angular-shopping-cart/actions/workflows/node.js.yml/badge.svg?branch=main)](https://github.com/delitamakanda/angular-shopping-cart/actions/workflows/node.js.yml)

An Angular 22 demo application that showcases a complete shopping experience with product discovery, cart management, and a lightweight admin area. The project demonstrates how to structure a modern Angular workspace with standalone components, Angular Material, and reusable domain services backed by a hosted REST API.

## Table of contents
- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Available scripts](#available-scripts)
- [Project structure](#project-structure)
- [Configuration](#configuration)
- [Déploiement](#déploiement)
- [Troubleshooting](#troubleshooting)

## Features
- **Product catalogue** with category filtering, detailed product pages, customer reviews, and rating widgets.
- **Shopping cart workflow** including quantity updates, confirmation prompts, and persistent state handled by dedicated cart services.
- **Authentication pages** (sign-up, login, password flows) that integrate with the remote API and guard protected routes.
- **Admin dashboard** placeholders for managing products and site content using Angular Material components.
- **Responsive layout** optimised for desktop and mobile thanks to Angular Material and modern CSS tooling.
- **Progressive Web App (PWA) ready** configuration through `@angular/service-worker` and `ngsw-config`.

## Tech stack
- [Angular](https://angular.dev/) 22 with standalone components and the Angular Router.
- [Angular Material](https://material.angular.io/) component library for UI.
- [RxJS](https://rxjs.dev/) for reactive data flow and asynchronous orchestration.
- Service worker integration for offline capabilities and caching.

## Getting started
1. **Prerequisites**
   - Node.js 22.22.x and npm 10.9.x (matching the versions defined in `package.json`).
2. **Install dependencies**
   ```bash
   npm install
   ```
3. **Run the development server**
   ```bash
   npm start
   ```
   Visit `http://localhost:4200/`. The application reloads automatically when you edit source files.
4. **Run unit tests**
   ```bash
   npm test
   ```
5. **Build for production**
   ```bash
   npm run build
   ```
   Compiled assets are emitted to the `dist/` directory.

## Available scripts
| Command | Description |
| --- | --- |
| `npm start` | Start the development server with live reload. |
| `npm run build` | Create an optimized production build. |
| `npm run watch` | Rebuild on file changes using the development configuration. |
| `npm test` | Execute unit tests with Karma and Jasmine. |
| `npm run extract-i18n` | Generate translation source files using Angular i18n tooling. |
| `npm run localize` | Produce builds for each configured locale. |

## Project structure
```
src/
├── app/                # Core application modules, pages, and shared components
│   ├── core/           # Services, feature modules, and domain interfaces
│   ├── pages/          # Route-driven feature areas (home, product, admin, auth, ...)
│   └── shared/         # Reusable UI components, directives, and pipes
├── assets/             # Static assets such as images and icons
├── environments/       # Environment-specific configuration
└── styles/             # Global SCSS styles and theming
```

## Configuration
- API endpoints are defined in `src/environments/environment*.ts`. Update `apiUrl` to point at your own backend service.
- Service worker behaviour can be tweaked in `ngsw-config.json` before running a production build.

## Déploiement
L'application est un SPA statique : un hébergeur de fichiers statiques relié à GitHub suffit (pas de serveur applicatif). La configuration du dépôt fonctionne avec **Cloudflare Pages** (recommandé) et **Netlify**.

Fichiers fournis :
- `public/_redirects` : fallback SPA (`/* /index.html 200`), sans masquer les fichiers existants.
- `public/_headers` : `Cache-Control: no-cache` pour `ngsw.json`, `ngsw-worker.js` et `index.html`, cache long `immutable` pour les fichiers hachés (`main-*.js`, `chunk-*.js`, `polyfills-*.js`, `styles-*.css`).
- `netlify.toml` : commande de build, dossier publié et Node 24 pour Netlify.

### Cloudflare Pages
1. Dans le tableau de bord Cloudflare : *Workers & Pages* → *Create* → *Pages* → *Connect to Git*, puis autoriser GitHub et choisir ce dépôt.
2. Branche de production : `main`.
3. Paramètres de build :
   - Framework preset : `None`
   - Build command : `npm run build`
   - Build output directory : `dist/angular-shopping-cart/browser`
   - Variable d'environnement `NODE_VERSION` = `24`
4. Lancer le déploiement : chaque push sur `main` redéploie le site.

### Netlify
1. *Add new site* → *Import an existing project* → GitHub, puis choisir ce dépôt.
2. Les paramètres sont lus depuis `netlify.toml` (build `npm run build`, publication `dist/angular-shopping-cart/browser`, Node 24) : rien à saisir.
3. Lancer le déploiement.

### Prévisualisation par pull request
Cloudflare Pages et Netlify créent automatiquement un déploiement d'aperçu (URL dédiée, commentée sur la PR) pour chaque pull request ou branche, sans configuration supplémentaire.

### Variables nécessaires
Aucune, hormis `NODE_VERSION=24` sur Cloudflare Pages. L'URL de l'API est définie dans le code. Aucun secret n'est requis.

### Points de vigilance
- L'API (`https://merchstoreapi.applikuapp.com/api`) doit autoriser en CORS l'origine du nouveau domaine : à vérifier côté backend.
- Le build par défaut n'est pas localisé : le fallback vise `/index.html`. Un déploiement `--localize` demanderait des redirections par locale.
- Le workflow Azure Static Web Apps existant n'est pas modifié.

## Troubleshooting
- **Angular CLI command not found**: ensure you run scripts with `npm run ...` so the local CLI binary is used.
- **Node or npm version mismatch**: use a version manager (e.g. `nvm`) to match the `engines` field in `package.json`.
- **CORS or API errors**: verify that the configured `apiUrl` is reachable and supports the required endpoints.

---

Looking for the original CLI-generated instructions? Check [`docs.md`](docs.md) for the previous README contents.
