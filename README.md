# Simulation des Systèmes Embarqués

Notes de cours organisées sous forme de compte rendu interactif — 3ème année ingénierie.

## Contenu

Le dossier [`compte_rendu/`](compte_rendu/) contient une application web statique (HTML/CSS/JS) qui présente les notes de cours sous forme de documentation interactive navigable.

### Sections couvertes

| Section | Statut | Thématique |
|---|---|---|
| Introduction | En cours | Présentation générale du domaine |
| Définitions | Complété | Système, modèle, simulation, cycle en V, M&S, jumeau numérique |
| Classifications | Complété | Simulation opérationnelle, simulation scientifique, SIL/PIL/HIL |
| Contexte | À compléter | Domaines d'application (avionique, automobile, médical) |
| Représentation du temps | Complété | Temps absolu, temps logique, temps événementiel |
| Simulation distribuée | À compléter | HLA, fédérations, interopérabilité |
| Modélisation | À compléter | Formalisme DEVS, automates, Bond Graphs |
| Représentativité | À compléter | Validation, vérification, fidélité de simulation |
| Outils | À compléter | Panorama des outils de simulation |
| MATLAB/Simulink | À compléter | Prise en main et mise en pratique |

### Thèmes abordés dans les définitions

- **Cycle en V** : processus de développement et rôle de la simulation à chaque étape
- **Avionique classique vs. IMA** : architectures spécifiques et modulaires intégrées
- **Protocoles embarqués** : ARINC 429, AFDX, CAN, MIL-STD 1553
- **Normes** : modèle OSI, POSIX, standards temps-réel
- **Applications industrielles** : drones, ABS, stimulateurs cardiaques, simulateurs de vol

## Utilisation

Ouvrir [`compte_rendu/index.html`](compte_rendu/index.html) dans un navigateur. L'interface propose :

- Navigation par sections via la barre latérale
- Bascule entre **mode résumé** (compact) et **mode détaillé**
- Mémorisation de la position et des préférences (localStorage)

Aucune dépendance externe — fonctionne entièrement hors-ligne.

## Structure du projet

```
Simulation des systems embarqués/
└── compte_rendu/
    ├── index.html                    # Point d'entrée — shell de l'application
    ├── styles.css                    # Styles globaux (thème sombre, glassmorphism)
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
