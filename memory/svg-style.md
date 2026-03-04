# Référence de style SVG — Projet Simulation des Systèmes Embarqués

## Principe général
Style "feuille de papier moderne" : fond blanc, éléments clairs, accents orange.
**Palette exclusive : orange / noir / gris. Zéro bleu, vert, violet, rouge, cyan.**

---

## Palette de couleurs

### Fills (fonds de boîtes)

| Token | Hex | Usage |
|---|---|---|
| `box-key` | `#1c1917` | Éléments centraux / infrastructure (RTI, Simulation Bus, Master FMI, VISTAS Protocol) |
| `box-primary` | `#fff7ed` | Nœuds actifs / primaires / flux de données (orange-50) |
| `box-secondary` | `#f1f5f9` | Nœuds neutres / passifs / secondaires (slate-100) |
| `box-danger` | `#fff7ed` | Fautes, injections, pannes (même fill que primary, stroke différent) |

### Strokes (bordures)

| Token | Hex | Usage |
|---|---|---|
| `stroke-orange` | `#f97316` | Bordure principale, flèches de flux actif |
| `stroke-orange-dark` | `#ea580c` | Éléments danger / faute / injection (orange-600) |
| `stroke-dark` | `#374151` | Bordure neutre / secondaire (gray-700) |
| `stroke-medium` | `#6b7280` | Lignes neutres, flèches secondaires (gray-500) |
| `stroke-light` | `#d1d5db` | Séparateurs, Ethernet, fond (gray-300) |

### Textes

| Token | Hex | Usage |
|---|---|---|
| `text-light` | `#fff7ed` | Texte sur fond sombre (`box-key`) |
| `text-orange-dark` | `#7c2d12` | Texte sur fond orange clair (`box-primary`) |
| `text-dark` | `#111827` | Texte principal sur fond blanc |
| `text-medium` | `#6b7280` | Texte secondaire, annotations, sous-titres |
| `text-orange` | `#f97316` | Titres de section dans SVG, labels accentués |

---

## Règles de combinaison

### Infrastructure centrale (RTI, Bus, Master, Protocol)
```
fill="#1c1917" stroke="#f97316" stroke-width="2" ou "2.5"
→ texte fill="#fff7ed" (titre) + fill="#f97316" (sous-titre technique)
```

### Nœud actif / primaire (simulateurs principaux, FMU actifs, LAN A)
```
fill="#fff7ed" stroke="#f97316" stroke-width="1.5" ou "1.8"
→ texte titre: fill="#7c2d12" font-weight="bold"
→ texte sous-titre: fill="#6b7280"
```

### Nœud neutre / secondaire (simulateurs passifs, partenaires, LAN B)
```
fill="#f1f5f9" stroke="#374151" stroke-width="1.5"
→ texte titre: fill="#374151" font-weight="bold"
→ texte sous-titre: fill="#6b7280"
```

### Danger / Faute / Injection (Fault Injector, Failures Controller, Pollution Controller)
```
fill="#fff7ed" stroke="#ea580c" stroke-width="2"
→ texte titre: fill="#7c2d12" font-weight="bold"
→ texte sous-titre: fill="#ea580c"
```

### Flèches (markers)
```xml
<!-- Flèche principale (flux actif) -->
<marker ...><path d="M 0 0 L 10 5 L 0 10 z" fill="#f97316"/></marker>

<!-- Flèche secondaire / neutre -->
<marker ...><path d="M 0 0 L 10 5 L 0 10 z" fill="#6b7280"/></marker>
```

### Lignes
```
Flux actif:   stroke="#f97316" stroke-width="1.5" ou "1.8"
Flux neutre:  stroke="#6b7280" stroke-width="1.5"
Tirets:       stroke-dasharray="5,3" avec la couleur appropriée
Séparateur:   stroke="#d1d5db" stroke-dasharray="6,4"
```

### FOM / éléments secondaires avec bordure pointillée
```
fill="#fff7ed" stroke="#f97316" stroke-width="1.5" stroke-dasharray="4,3"
→ texte: fill="#f97316" font-weight="bold"
```

---

## Mappings sémantiques par type de diagramme

### Architecture distribuée (P2P vs Data-centrique)
- P2P nodes → **primary** (orange)
- DC nodes → **secondary** (gray)
- Bus/RTI central → **key** (dark+orange)
- P2P arrows → `#f97316` (nombreuses = chaos visuel intentionnel)
- DC arrows → `#6b7280` (propres, vers bus)
- Séparateur vertical → `#d1d5db` tirets

### Fédération HLA
- RTI → **key**
- Fédérés internes → **primary** (orange)
- Fédérés partenaires/externes → **secondary** (gray)
- FOM label → pointillé orange
- Légende : carré primary + carré secondary

### Architecture VISTAS (couches)
- Test Bench / Operator Station → **secondary**
- Failures Controller → **danger**
- Power Supply → **secondary**
- Simulation Monitor → **primary**
- Simulation Bus → **key** (stroke-width="2.5")
- Supplier Components → **primary**
- Airframer → **secondary**
- Pollution Controller → **danger**
- VISTAS Protocol → **key**
- Bus Observer / Virtual Av. Bus / Virtual Warning → **secondary**
- Ethernet strip → fill="#f1f5f9" stroke="#d1d5db"

### DMA / RDMA
- RAM (store central) → **primary**
- CPU → **secondary**
- GPU / VRAM → **secondary**
- NIC (interface réseau) → **danger** (ea580c)
- Liens DMA → orange tirets `#f97316`
- Liens réseau → `#ea580c`

### PRP (redondance parallèle)
- Talker → **secondary**
- LAN A (chemin principal) → **primary** orange
- LAN B (chemin redondant) → **secondary** gray
- Listener → **secondary**

### Injection de fautes
- Emetteur → **secondary**
- Fault Injector → **danger** (stroke="#ea580c" stroke-width="2")
- Récepteur → **secondary**
- Flèche normale → `#6b7280`
- Flèche perturbée → `#ea580c` tirets

### Co-simulation FMI
- Master (outil hôte central) → **key**
- Boîtes internes du Master → fill="#374151" stroke="#6b7280" texte="#fff7ed"
- FMU primaires (ex. mécanique, contrôleur) → **primary**
- FMU secondaires (ex. thermique) → **secondary**
- Flèches Master→FMU → `#f97316`
- Couplages FMU→FMU → `#f97316` tirets
- Axe temps → `#6b7280`
- Points de communication → `#f97316`

### Tableau comparatif SVG
- Ligne d'en-tête → fill="#1c1917" texte="#fff7ed"
- Lignes impaires → fill="#fff7ed"
- Lignes paires → fill="#fafaf9"
- Labels standards HLA/DIS/FMI → `#f97316` (name) + `#6b7280` (détails)
- Séparateurs verticaux → `#d1d5db`

---

## Styles CSS associés (`.proto-table` et tags)

```css
.proto-table thead tr { background: #1c1917; color: #fff7ed; }
.proto-table th { border-bottom: 2px solid #f97316; }
.proto-table tbody tr:nth-child(odd)  { background: #fafaf9; }
.proto-table tbody tr:nth-child(even) { background: #f5f5f4; }
.tag-ok   { background: #fff7ed; color: #9a3412; }
.tag-ko   { background: #fafaf9; color: #374151; }
.tag-warn { background: #ffedd5; color: #7c2d12; }
.tag-mid  { background: #fff7ed; color: #9a3412; }
```

---

## Anti-patterns (à ne jamais utiliser)
- `#3b82f6`, `#60a5fa`, `#172554`, `#1e293b` — bleus Tailwind
- `#4ade80`, `#14532d`, `#10b981` — verts
- `#818cf8`, `#a78bfa`, `#2e1065`, `#1e1b4b` — violets
- `#38bdf8` — cyan
- `#e879f9`, `#4a1942` — roses/magenta
- `#f87171`, `#450a0a` — rouges (remplacer par orange-dark `#ea580c`)
- Fonds sombres sur les nœuds (réservé à `box-key` = infrastructure centrale uniquement)
