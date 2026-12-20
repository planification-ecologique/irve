# Carte IRVE

Application web pour explorer les infrastructures de recharge pour véhicules électriques (IRVE) en France : carte, trajets, analyse des données et tarifs par opérateur.

Site publié : [https://carto-irve.web.app](https://carto-irve.web.app)

Le site n’est pas destiné à l’indexation : `index.html` envoie `noindex, nofollow`, et `public/robots.txt` (`User-agent: *` / `Disallow: /`) est servi à la racine du build.

## Stack

- [Vite](https://vite.dev/) + React + TypeScript
- [MapLibre GL JS](https://maplibre.org/) pour la cartographie
- Fond de carte CARTO (`basemaps.cartocdn.com`), avec repli raster Plan IGN v2 (Géoplateforme, `data.geopf.fr`) si les tuiles CARTO sont bloquées (CORS)
- Données live [QualiCharge](https://map.qualicharge.beta.gouv.fr/)

## Pages

Navigation dans l’application :

| Page | Chemin | Rôle |
| --- | --- | --- |
| Carte | `/` | Stations, filtres, panneau détail |
| Trajets | `/trajets` | Itinéraire et couverture IRVE le long de la route |
| Analyse | `/analyse` | Synthèse (puissance, opérateurs, connecteurs, contacts, anomalies) |
| Tarifs | `/tarifs` | Grilles tarifaires par opérateur |

### Carte

- Clustering au zoom ; couleur selon la puissance max. de la station
- Par défaut, stations live QualiCharge dont la puissance max. est ≥ 50 kW
- Filtres : recherche, opérateur, puissance min., disponibilité, prix max. (€/kWh)
- Toggle **Ajouter les bornes lentes (&lt; 50 kW)** : couche statique [transport.data.gouv.fr](https://transport.data.gouv.fr/datasets/beta-base-nationale-des-points-de-recharge-pour-vehicules-electriques-en-france-irve) en complément du live QualiCharge. Le filtre **&lt; 50 kW** n’affiche que cette couche statique
- Les stations CHAdeMO sans Combo CCS sont masquées sur la carte rapide
- Panneau détail au clic : adresse (via l’API station), connecteurs, tarif, contact, itinéraire vers la station
- Thème clair / sombre
- Formulaire de signalement (donnée fausse, bug, suggestion)

La station listée dans `station-exclusions.json` est exclue des données affichées.

### Trajets

Géocodage via l’API Base Adresse Nationale (`api-adresse.data.gouv.fr`), itinéraire routier via le service OSRM (`router.project-osrm.org`). L’analyse indique la couverture IRVE dans un corridor autour du tracé, les arrêts de recharge selon l’autonomie saisie, et un prix moyen lorsque des tarifs sont connus. Les trajets sont conservés le temps de la session (`sessionStorage`).

### Analyse

Indicateurs et graphiques sur les stations live, avec option d’ajouter les bornes lentes. Les contacts opérateur s’appuient sur `public/data/station-contacts.json`.

### Tarifs

Fiches éditoriales par opérateur dans `src/data/operatorTariffs.ts`, jointes aux stations sur `nom_operateur`. Si QualiCharge fournit un tarif borne par borne, il est prioritaire à l’affichage. Ces grilles sont datées et à revérifier avant toute décision.

## Démarrage

Node.js 22 (version utilisée en CI).

```bash
npm install
npm run dev
```

Ouvrir [http://localhost:5173](http://localhost:5173).

En dev, Vite proxy `/api/irve` vers QualiCharge. Le formulaire de signalement appelle `/api/feedback` : cette route n’existe qu’après déploiement Firebase (Cloud Function), pas sous `npm run dev`.

```bash
npm run lint
npm run test
```

## Build

```bash
npm run build
npm run preview
```

`npm run build` régénère `public/data/stations.json` depuis QualiCharge (`scripts/fetch-stations.mjs`), en appliquant `station-exclusions.json`.

`npm run build:full` enchaîne aussi `fetch:contacts` (voir ci-dessous). `npm run deploy` utilise `npm run build`, pas `build:full`.

Les données IRVE sont chargées à la volée via `/api/irve/points/` (proxy Cloud Function → [map.qualicharge.beta.gouv.fr](https://map.qualicharge.beta.gouv.fr/)). Rafraîchissement automatique toutes les 2 minutes.

Le détail d’une station (`/api/irve/stations/{id}/`) fournit l’adresse postale précise.

Si l’API est indisponible, repli sur `/data/stations.json` (snapshot généré au build) avec un bandeau « Données non live ».

### Bornes lentes

Les bornes lentes (optionnel) viennent de `/data/slow-stations.json` (~43 Mo), **non versionné**. Génération locale :

```bash
npm run fetch:slow   # télécharge le CSV PAN (~111 Mo), filtre <50 kW, supprime le CSV temporaire
```

Sans ce fichier, le toggle « bornes lentes » affiche une erreur au chargement. Le CSV consolidé brut n’est jamais commité.

Le script corrige les coordonnées lat/lng inversées (hors-emprise France → permutation) et ignore les PDC avec `puissance_nominale` ≤ 0.

### Contacts opérateur

`public/data/station-contacts.json` est versionné. Pour le régénérer après un `npm run build` (qui réécrit `stations.json`) :

```bash
npm run fetch:contacts
```

Le script interroge `/api/irve/stations/{id}/` sur QualiCharge pour chaque station du snapshot, écrit `station-contacts.json` et reporte `telephone_operateur` dans `stations.json`. Sans le fichier contacts, la page Analyse invite à lancer `npm run fetch:contacts`.

## Déploiement Firebase

Projet : **carto-irve** (plan **Blaze** requis pour Cloud Functions)

```bash
npm run deploy
```

URL : [https://carto-irve.web.app](https://carto-irve.web.app)

Fonctions (`functions/`, région `europe-west1`) :

- `irveProxy` : `/api/irve/**` → QualiCharge
- `submitFeedback` : `POST /api/feedback` → table Grist `Commentaires`. Secret Firebase `GRIST_API_KEY` requis (`firebase functions:secrets:set GRIST_API_KEY`)

En local, le secret et le document Grist ne sont pas nécessaires pour la carte. Les paramètres non secrets par défaut sont dans `functions/index.js`.

## GitHub Pages

CI (`.github/workflows/ci.yml`) : lint, tests, build sur chaque PR. Sur push `main`, un job tente aussi de publier GitHub Pages.

URL prévue : [https://planification-ecologique.github.io/irve/](https://planification-ecologique.github.io/irve/)

**Activation une fois** : repo → Settings → Pages → Source **GitHub Actions**. Tant que Pages n’est pas activé, ce job de déploiement échoue (l’étape lint / tests / build, elle, peut réussir).

Sur GitHub Pages, pas de proxy `/api/irve` : repli sur `public/data/stations.json` (snapshot build). Les routes `/trajets`, `/analyse` et `/tarifs` s’appuient sur `404.html` (copie de `index.html` produite par la CI).
