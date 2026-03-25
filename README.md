# Chalet de Peyranère — Site Web

Site officiel du Chalet de Peyranère, centre de vacances dans la Vallée d'Aspe, Pyrénées.

## Stack

- HTML5 sémantique
- CSS vanilla (custom properties / design tokens)
- JavaScript vanilla (ES6+)
- Aucune dépendance framework — léger, rapide, maintenable

## Structure

```
peyranere-website/
├── index.html              # Page d'accueil
├── pages/
│   ├── hebergement.html    # Hébergement & tarifs
│   ├── sejours.html        # Types de séjours
│   ├── activites.html      # Activités
│   └── contact.html        # Contact & réservation
├── css/
│   ├── tokens.css          # Design tokens (couleurs, typo, espacements)
│   ├── reset.css           # CSS reset
│   ├── base.css            # Styles de base & typographie
│   ├── layout.css          # Grilles & mise en page
│   ├── components.css      # Composants réutilisables
│   └── style.css           # Import de tous les modules CSS
├── js/
│   ├── main.js             # Script principal
│   └── nav.js              # Navigation mobile
├── images/
│   └── icons/              # SVG icons
└── fonts/                  # Polices locales (si applicable)
```

## Design System

Direction créative : **B+C — Passage & Atelier Nature**

- Ancrage territorial fort (col du Somport, frontière franco-espagnole, Chemin de Compostelle)
- Esthétique naturaliste / botanique (isard, fougères, parchemin)
- Palette : forêt profonde + vert mousse + sable + parchemin

## Démarrage local

```bash
# Ouvrir directement dans le navigateur
open index.html

# Ou lancer un serveur local (recommandé)
npx serve .
# ou
python3 -m http.server 8000
```

## Déploiement

Le site est statique — compatible avec :
- GitHub Pages
- Netlify (glisser-déposer le dossier)
- Vercel

## Segments cibles

| Segment | Part CA | Statut |
|---|---|---|
| Classes scolaires FR | 35% | Non lucratif |
| Colonies de vacances | 20% | Non lucratif |
| Groupes sociaux / CE | 15% | Non lucratif |
| Classes scolaires ES | 10% | Non lucratif |
| Séminaires PME | 8% | Commercial 20% |
| Familles premium | 7% | Commercial 20% |
| Retraites bien-être | 5% | Commercial 20% |
