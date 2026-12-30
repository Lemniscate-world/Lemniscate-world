# DESIGN.md — lambda-Section portfolio

> Contexte design (R72 / R108 / R109). Source de vérité du portfolio public.
> Direction 2026-12-30 : **Architectural Ledger** (monochrome strict, éditorial, dense mais respirant).
> Tokens et rendu implémentés dans `kuro-rules/scripts/generate_portfolio.py`.

## Principes
- **Noir & blanc uniquement** : aucune couleur décorative ; contraste fort, gris neutres pour la hiérarchie.
- **Éditorial + architectural** : grand titre serif, labels mono capitales, panneaux noirs inversés, tuiles structurées.
- **Deux langues** : FR / EN via bouton persistant (localStorage), 100 % des contenus publics traduits (R72b).
- **Langage clair** : chaque projet expliqué en 1–3 phrases simples (R72b), sans jargon interne.
- **Rigueur** : statut Actif vérifié (R85-A), bloc « Projets actifs en ce moment » généré depuis Epingle.
- **Accessibilité** : contraste AA, focus visibles, `prefers-reduced-motion`, responsive mobile/desktop.

## Tokens
| Token | Valeur | Usage |
|---|---|---|
| `--bg` | `#ffffff` | Fond principal |
| `--ink` | `#0a0a0a` | Texte, traits forts, panneaux inversés |
| `--muted` | `#525252` | Descriptions, labels secondaires |
| `--subtle` | `#737373` | Placeholders, détails tertiaires |
| `--line` | `#e5e5e5` | Bordures fines |
| `--line-2` | `#c4c4c4` | Bordures d’inputs / badges |
| `--surface` | `#fafafa` | Fonds secondaires (CI, en-têtes) |
| `--panel` | `#0a0a0a` | Panneau « Registre vivant » |
| `--radius` | `6px` | Conteneurs, cartes, boutons, tuiles |
| `--shadow` | `0 1px 3px rgba(0,0,0,.04), 0 1px 2px rgba(0,0,0,.02)` | Élévation douce |
| serif | `"Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif` | Titres, chiffres clés |
| mono | `ui-monospace, "SFMono-Regular", "Cascadia Mono", Consolas, Menlo, monospace` | Labels, méta, badges, nav |
| sans | système (`-apple-system`, `Segoe UI`, sans-serif) | Corps de texte |

## Structure de la page d’accueil
1. **Topbar sticky** blanche : marque λ, navigation Projets / Sections / Blog / GitHub, switch FR/EN en pilule.
2. **Hero split** : titre serif géant + 2 boutons (noir plein / contour) + **panneau noir « Registre vivant »** (74 projets, 6 actifs vérifiés, 15 sections, mis à jour chaque jour).
3. **Bande de statistiques** : 7 compteurs (Actifs, En validation, Prototypes, Recherche, Nouveaux, Archivés, Autres).
4. **Projets actifs en ce moment** : bento 12 colonnes, 1re carte noire en vedette (8 cols) + carte 4 cols, puis 4 cartes 3 cols ; inversion noir au survol.
5. **Architecture du studio** : grille de 15 tuiles S-1…S-15 / S-LABO / S-TIERS, cliquables vers les sections, avec nombre de projets et avancement moyen.
6. **État des vérifications** : `<details>` replié par défaut, monochrome.
7. **Registre complet** : titre de section, filtre de recherche, quickstarts (NeuralDBG, LifeTrack), tableaux projets par section dans des cartes arrondies.
8. **Pied de page** minimal avec liens.

## Pages sections / mondes
- `/sections/` : hero split + panneau noir (15 sections, 74 projets, 6 actifs) + grille de cartes monde (survol noir inversé).
- `/sections/s-*/` : hero split + panneau noir (avancement moyen, nombre de projets, 70%+), thème et accroche, tableau des projets, fil d’Ariane.

## Règles dures
- Aucun dégradé décoratif, glassmorphism, néon, couleur hors noir/blanc/gris.
- Transitions 180 ms `cubic-bezier(0.2, 0, 0, 1)` ; respect `prefers-reduced-motion`.
- Focus clavier toujours visible (`outline` 2 px).
- Toute évolution visuelle passe par `scripts/generate_portfolio.py` puis vérification screenshot FR + EN (R85-B / R72b).
