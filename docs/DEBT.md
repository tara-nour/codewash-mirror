# Registre de dette technique

> Document vivant. Chaque PR de refactoring référence un item (DEBT-xx).
> Statuts : Open / In progress / Done / Accepted.
> **Version 1 (incomplète).**  Les métriques de base, la matrice de risques et le plan d'attaque seront ajoutés dans les PR suivantes.

## Carte du code

La cartographie exigée par le sujet — modules, graphe de dépendances, où vit l'état, où se
font les I/O — vit dans son propre document : **[`docs/CODEBASE-MAP.md`](CODEBASE-MAP.md)**.

Ce qu'elle établit, et qui oriente le reste du registre :

- `App.jsx` est le point de passage obligé : 1492 lignes, 31 états, 16 imports internes, 27 accès au stockage
- Les règles du jeu ne sont pas isolables en l'état : 23 `Math.random` dans `gameUtils`, une horloge dans `achievementUtils`
- Le stockage n'a aucune abstraction : 9 clés `localStorage`, 2 schémas de nommage, une clé héritée migrée à la volée
- Deux fichiers morts entretiennent la confusion sur ce qui fait autorité
- Aucune dépendance circulaire, et la couche `constants/` est purement déclarative : la base est saine

## Registre

| ID | Localisation | Smell / problème | Impact | Risque | Effort | Priorité | Statut |
|---|---|---|---|---|---|---|---|
| DEBT-01 | `.github/workflows/`, réglages du repo org | Gate de CI non applicable sur l'org | Moyen | Moyen | S | P2 | Accepted |

## Détails

### DEBT-01 : Quality gate contourné (CI bloquée sur l'org)

- **Contexte** : la facturation GitHub Actions de l'org `EpitechBachelorPromo2028` est bloquée pour toute la durée du projet. Les profs ont demandé un miroir (`tara-nour/codewash-mirror`) pour exécuter la CI.
- **Ce qui est contourné** : le check requis `Lint, test and build` ne peut pas être exigé sur l'org (il n'y tourne jamais, il bloquerait tous les merges). Rien n'empêche techniquement de merger une PR avec une CI rouge.
- **Mitigation** :
  - Ruleset sur le miroir : check `Lint, test and build` requis, force-push et suppression bloqués, admin en bypass.
  - Ruleset sur l'org : PR obligatoire + 1 review, sans check requis.
  - Case obligatoire dans le template de PR : lien du run CI vert sur le miroir, vérifié par le reviewer avant approbation.
- **Décision** : ADR `docs/adr/0001-ci-mirror.md`.
- **Condition de sortie** : facturation de l'org réglée, alors on supprime le miroir et on exige le check sur l'org.
- **Statut** : Accepted (dette assumée, tracée conformément au sujet : « if you ever have to bypass a gate, that is debt »).

| ID | Localisation | Smell / problème | Impact | Risque | Effort | Priorité | Statut |
|---|---|---|---|---|---|---|---|
| DEBT-02 | `.github/workflows/build-exe.yml` | Release créée à chaque push sur `main` (tags `v2`, `v3` parasites) | Moyen | Moyen | S | P2 | Open |
| DEBT-03 | `package.json` / CI | Node 20 en fin de vie (CI), écart avec Node 22 en local | Moyen | Moyen | S | P2 | Open |
| DEBT-04 | `package-lock.json` | 31 vulnérabilités npm (1 low, 9 moderate, 20 high, 1 critical), voir `docs/metrics/` | Élevé | Élevé | M | P1 | Open |
| DEBT-05 | dépendances | Paquets dépréciés : `inflight`, `rimraf@2`, `glob@7` et `@10`, `boolean` | Faible | Faible | S | P3 | Open |
| DEBT-06 | `.gitignore` initial | Ignorait `package-lock.json` (corrigé par `fix(gitignore)`) | Moyen | Faible | S | P3 | Done |
| DEBT-07 | racine du repo | 374 fichiers macOS AppleDouble suivis (retirés par `chore: untrack...`) | Faible | Faible | S | P3 | Done |
| DEBT-08 | workflow Git | Commits poussés directement sur `main` du miroir, org désynchronisée | Moyen | Moyen | S | P2 | Done |

## Performance et thèmes

Items relevés en préparation des missions *Improve performance* et *Themes*. Les chiffres
viennent de `main` au commit `7cf67d4` (poids mesurés avec `du`, dimensions des images avec `sips`).

| ID | Localisation | Smell / problème | Impact | Risque | Effort | Priorité | Statut |
|---|---|---|---|---|---|---|---|
| [DEBT-09](https://github.com/EpitechBachelorPromo2028/B-ING-300-MPL-3-1-codewash-4/issues/9) | `public/assets/sounds/`, `src/utils/soundManager.js` | Audio non compressé : 121 `.wav`, 201 Mo sur 241 Mo d'assets, dont 190 Mo pour 6 musiques de fond | Élevé | Faible | S | P1 | Open |
| [DEBT-10](https://github.com/EpitechBachelorPromo2028/B-ING-300-MPL-3-1-codewash-4/issues/10) | `src/main.jsx`, `src/App.jsx` | Aucun chargement progressif : un seul bundle JS, aucun `React.lazy`, aucun préchargement ni écran de chargement | Élevé | Moyen | M | P1 | Open |
| [DEBT-11](https://github.com/EpitechBachelorPromo2028/B-ING-300-MPL-3-1-codewash-4/issues/11) | `scripts/metrics/` | Aucune métrique de performance : pas de temps de démarrage, de FPS ni de poids du bundle mesurés | Moyen | Faible | S | P1 | Open |
| [DEBT-12](https://github.com/EpitechBachelorPromo2028/B-ING-300-MPL-3-1-codewash-4/issues/12) | `src/constants/gameData.jsx:175` | Thèmes incomplets : `kpop`, `pokemon` et `spy` ont `mobs: {}`, 4 assets référencés n'existent pas | Élevé | Faible | M | P1 | Open |
| [DEBT-13](https://github.com/EpitechBachelorPromo2028/B-ING-300-MPL-3-1-codewash-4/issues/13) | `src/components/skills/SkillCard.jsx:169`, `:178` | Les mobs Minecraft sont prioritaires sur ceux du thème : un thème complet afficherait quand même les mobs Minecraft | Élevé | Moyen | S | P1 | Open |
| [DEBT-14](https://github.com/EpitechBachelorPromo2028/B-ING-300-MPL-3-1-codewash-4/issues/14) | `src/constants/gameData.jsx:175`, `:214` | Config des thèmes dupliquée entre `THEME_CONFIG` et `THEMES_LIST` | Moyen | Moyen | S | P2 | Open |
| [DEBT-15](https://github.com/EpitechBachelorPromo2028/B-ING-300-MPL-3-1-codewash-4/issues/15) | `src/constants/gameData.jsx`, `src/utils/soundManager.js` | Minecraft codé en dur hors du système de thèmes : textes des compétences, 154 chemins d'assets, paliers de badges, sons et musique | Élevé | Moyen | L | P1 | Open |
| [DEBT-16](https://github.com/EpitechBachelorPromo2028/B-ING-300-MPL-3-1-codewash-4/issues/16) | `src/constants/gameData.jsx:4`, `SkillCard.jsx:228`, `:338`, `:374`, `:409`, `:417` | Erreur silencieuse : les 10 chemins de `BASE_ASSETS.audio` pointent vers des fichiers absents, les sons du jeu de mémoire ne jouent jamais | Moyen | Faible | S | P2 | Open |
| [DEBT-17](https://github.com/EpitechBachelorPromo2028/B-ING-300-MPL-3-1-codewash-4/issues/17) | `public/assets/themes/` | Tailles d'images hétérogènes : fonds de 1024×559 à 1024×666, logos de 828×301 à 2000×438 | Moyen | Faible | S | P2 | Open |
| [DEBT-18](https://github.com/EpitechBachelorPromo2028/B-ING-300-MPL-3-1-codewash-4/issues/18) | `src/constants/gameData.jsx:185`, `:194` | Contenu incohérent et marques déposées : `pokemon` a des compétences fantasy, `kpop` des compétences sci-fi ; `fantasy.png` et `Scifi.png` inutilisés | Moyen | Moyen | S | P2 | Open |

### DEBT-09 : audio non compressé

- **Constat** : les 6 musiques de `public/assets/sounds/bgm/` sont des `.wav` de 12 à 50 Mo (190 Mo au total). Les sons d'interface, de mobs et de l'axolotl sont aussi en `.wav`.
- **Impact** : poids du `dist/` (242 Mo) et de l'exécutable Windows, temps avant que la musique démarre, mémoire utilisée.
- **Plan** : convertir en `.ogg` ou `.mp3`, mettre à jour les chemins, mesurer avant/après (DEBT-11). Garder une commande reproductible de conversion dans `scripts/`.

### DEBT-10 : aucun chargement progressif

- **Constat** : `main.jsx` monte directement `App.jsx` (1492 lignes) qui importe tous les mini-jeux. Le build produit un seul fichier JS de 363 Ko. Aucun asset n'est préchargé, les images arrivent au fil de l'affichage.
- **Impact** : le démarrage paraît lent et rien n'indique à l'utilisateur que le jeu charge, ce que le sujet demande explicitement.
- **Plan** : manifeste des assets à précharger (partagé avec le système de thèmes, voir DEBT-14), écran de chargement avec pourcentage, `React.lazy` par mini-jeu.

### DEBT-11 : aucune métrique de performance

- **Constat** : `scripts/metrics/baseline.sh` mesure la couverture, la complexité, la duplication et la taille des fichiers, mais rien sur l'exécution.
- **Plan** : ajouter avant tout changement le poids du bundle et des assets, le temps jusqu'au premier affichage et jusqu'au jeu jouable, et les FPS pendant les animations. Ces chiffres servent de preuve avant/après pour DEBT-09 et DEBT-10.

### DEBT-12 : thèmes incomplets

- **Constat** : seul `minecraft` définit ses mobs. Les fichiers `kpop_memorycard.jpg`, `pokemon_memorycard.jpg`, `spy_logo.png` et `spy_memorycard.jpg` sont référencés mais absents de `public/assets/themes/`. Le thème `spy` utilise `minecraft.png` comme fond alors que `spy.png` existe.
- **Impact** : changer de thème ne change que le fond et le logo. Le dos des cartes de mémoire et le logo du thème `spy` sont cassés (`SafeImage` masque l'erreur).

### DEBT-13 : mobs du thème ignorés

- **Constat** : `SkillCard.jsx` cherche d'abord dans `HOSTILE_MOBS`, `BOSS_MOBS` et `MINIBOSS_MOBS` (Minecraft), et seulement ensuite dans `themeData.assets.mobs`.
- **Impact** : remplir les mobs d'un thème ne suffit pas, il faut corriger l'ordre de résolution. À couvrir par un test de caractérisation avant de modifier.

### DEBT-14 : config des thèmes dupliquée

- **Constat** : l'identifiant, le nom et l'image de chaque thème sont écrits à la fois dans `THEME_CONFIG` et dans `THEMES_LIST`.
- **Impact** : ajouter un thème demande de modifier deux structures sans que rien ne vérifie leur cohérence. Le sujet demande une procédure accessible à des non-développeurs.
- **Plan** : une seule source par thème (un dossier par thème avec un manifeste), dont la liste des thèmes est dérivée.

### DEBT-15 : Minecraft codé en dur

- **Constat** : `SKILL_DATA` (`gameData.jsx:411` à `:416`) contient des noms et descriptions Minecraft (« Enchanting Table », « Crafting Table », « Redstone »). `gameData.jsx` contient 154 chemins vers `assets/mobs` ou `assets/items`. `BADGE_TIERS` reprend les matériaux Minecraft. `soundManager.js` ne connaît pas le thème actif : musique et sons sont les mêmes partout.
- **Impact** : c'est l'essentiel du travail de la mission *Themes* (« games should change… music and sounds should change too »).
- **Plan** : traiter par étapes, un jeu à la fois, chacune couverte par des tests.

### DEBT-16 : sons du jeu de mémoire absents

- **Constat** : `BASE_ASSETS.audio` pointe vers `assets/sounds/match_success.wav`, `mismatch.wav`, `bgm_1.wav`, etc., qui n'existent pas. Les fichiers réels sont dans `assets/sounds/ui/` et `assets/sounds/bgm/`. L'échec de `new Audio(...).play()` n'est pas signalé.
- **Impact** : bug existant, invisible. À geler par un test avant de corriger, puis à rattacher au système de thèmes.

### DEBT-17 : tailles d'images hétérogènes

- **Constat** : les fonds ont des ratios différents (1024×559, 1024×572, 1024×666) et les logos aussi (rapport largeur/hauteur de 2,75 à 4,6).
- **Impact** : déplacements et déformations au changement de thème, explicitement cités par le sujet.
- **Plan** : fixer des dimensions de référence par type d'asset, les documenter dans le guide d'ajout de thème, et les vérifier par un test.

### DEBT-18 : contenu incohérent et marques

- **Constat** : le thème `pokemon` définit des compétences fantasy (« Spellcasting », « Lich King ») et `kpop` des compétences sci-fi (« Decryption », « Cyborg King »). Les fonds `fantasy.png` et `Scifi.png` existent mais ne sont utilisés nulle part. Minecraft, Pokémon et K-Pop Demon Hunters sont des marques.
- **Plan** : renommer vers des thèmes génériques (le sujet le suggère), décision à consigner dans un ADR.
