# Catalogue Finder

**[🇫🇷 Français](#-français) · [🇬🇧 English](#-english)**

---

## 🇫🇷 Français

Recherche rapide dans le catalogue articles (exports XML) et copie vers Excel, en un seul fichier HTML hors ligne.

### Fonctionnalités

- **Catalogue** : recherche approximative (tolère les fautes, les accents, cherche aussi par code), résultats triés par pertinence, filtres par catégorie, prix et origine (fabriqué / acheté), fiche détaillée de chaque produit.
- **Liste** : on colle une liste de noms approximatifs (un par ligne, ou une colonne Excel) et chaque ligne est associée au produit le plus probable, avec un indicateur de confiance (sûr / à vérifier / introuvable) et un menu pour choisir une autre correspondance.
- **Copie vers Excel** : un clic copie la ligne, chaque info tombe dans sa propre cellule. Colonnes et ordre configurables, enregistrés sous forme de modèles.
- **Hors ligne et local** : aucune installation, aucun serveur. Les données restent dans le navigateur de l'ordinateur.

### Utilisation

1. Ouvrir `catalogue.html` (double-clic, avec Chrome ou Edge de préférence).
2. Glisser dans la page les deux exports du logiciel :
   - `Liste des articles.xml` (obligatoire)
   - `Liste détaillée des articles.xml` (recommandé : code exact, unité, fabriqué/acheté…)
3. Le catalogue est mémorisé pour les ouvertures suivantes. Pour le mettre à jour, cliquer sur **Charger les fichiers** avec les nouveaux exports.

Raccourcis : `/` pour rechercher, `↑` `↓` pour naviguer, `Entrée` pour copier.

### Confidentialité

Les exports XML contiennent des données internes (prix, références) : ils ne sont **pas versionnés** (voir `.gitignore`).

### À venir

- Remplissage automatique d'un fichier Excel : lire un `.xlsx`, reconnaître les noms de produits et compléter les colonnes manquantes.
- Choix de la langue de l'interface (FR / EN).

---

## 🇬🇧 English

Fast search in the product catalogue (XML exports) with copy to Excel, in a single offline HTML file.

### Features

- **Catalogue**: fuzzy search (typo- and accent-tolerant, also by product code), results ranked by relevance, filters by category, price and origin (made / purchased), detailed product sheet.
- **List**: paste a list of approximate product names (one per line, or an Excel column) and each line is matched to the most likely product, with a confidence indicator (sure / to check / not found) and a dropdown to pick another match.
- **Copy to Excel**: one click copies the row, each field lands in its own cell. Columns and their order are configurable and saved as presets.
- **Offline and local**: no install, no server. Data stays in the computer's browser.

### Usage

1. Open `catalogue.html` (double-click, preferably with Chrome or Edge).
2. Drop the two exports from the management software onto the page:
   - `Liste des articles.xml` (required)
   - `Liste détaillée des articles.xml` (recommended: exact code, unit, made/purchased…)
3. The catalogue is remembered for next time. To update it, click **Charger les fichiers** with the new exports.

Shortcuts: `/` to search, `↑` `↓` to navigate, `Enter` to copy.

### Privacy

The XML exports contain internal data (prices, references): they are **not tracked** (see `.gitignore`).

### Roadmap

- Automatic Excel filling: read an `.xlsx`, recognise product names and fill in the missing columns.
- Interface language selector (FR / EN).

> The interface and the catalogue data are in French.
