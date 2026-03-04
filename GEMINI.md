# Contexte du projet — Simulation des Systèmes Embarqués

Cours de 3ème année ingénierie. Le projet est une application web statique (HTML/CSS/JS) servant de compte rendu interactif des notes de cours.

## Entrée principale

Ouvrir `compte_rendu/index.html` dans un navigateur. Aucune dépendance externe, pas de build requis.

## Structure

```
compte_rendu/
├── index.html                    # Shell de l'application
├── styles.css                    # Thème sombre, glassmorphism
├── content.css                   # Styles des sections de contenu
├── section-intro.html
├── section-definitions.html      # Section principale, contenu complet
├── section-classifications.html
├── section-contexte.html
├── section-temps.html
├── section-distribuee.html
├── section-modelisation.html
├── section-representativite.html
├── section-outils.html
└── section-matlab.html
```

## Conventions

- Chaque section de cours = un fichier HTML dédié (`section-*.html`)
- Navigation gérée par `index.html` via la barre latérale
- Préférences utilisateur stockées en `localStorage` (position, mode résumé/détaillé)
- Pas de framework JS, pas de bundler — HTML/CSS/JS natifs uniquement

## Statut des sections

| Section | Statut |
|---|---|
| Introduction | En cours |
| Définitions | Complété |
| Classifications | Complété |
| Contexte | À compléter |
| Représentation du temps | Complété |
| Simulation distribuée | À compléter |
| Modélisation | À compléter |
| Représentativité | À compléter |
| Outils | À compléter |
| MATLAB/Simulink | À compléter |

## Domaines couverts

- Cycle en V, avionique classique vs. IMA
- Protocoles embarqués : ARINC 429, AFDX, CAN, MIL-STD 1553
- Normes : OSI, POSIX, standards temps-réel
- Formalisme DEVS, Bond Graphs, automates
- HLA et simulation distribuée
- Outils : MATLAB/Simulink
