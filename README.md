# Catalogue Finder

**[🇫🇷 Français](#-français) · [🇬🇧 English](#-english)**

---

## 🇫🇷 Français

Recherche rapide dans le catalogue articles (exports XML) et copie vers Excel, en un seul fichier HTML hors ligne.

### Source des données

Conçu pour les exports XML **« Liste des articles »** et **« Liste détaillée des articles »** de **FTBE**, le logiciel de gestion (ERP) pour les métiers de bouche édité par MDB Multimédia. Ces rapports n'ont pas de structure par produit (une suite de textes à plat) : l'outil contient un lecteur dédié à ce format. D'autres formats de catalogue ne sont pas pris en charge pour l'instant.

*Projet indépendant, sans lien avec MDB Multimédia.*

### Fonctionnalités

- **Catalogue** : recherche approximative (tolère les fautes, les accents, cherche aussi par code), résultats triés par pertinence, filtres par catégorie, prix et origine (fabriqué / acheté), fiche détaillée de chaque produit.
- **Liste** : on colle une liste de noms approximatifs (un par ligne, ou une colonne Excel) et chaque ligne est associée au produit le plus probable, avec un indicateur de confiance (sûr / à vérifier / introuvable) et un menu pour choisir une autre correspondance.
- **Copie vers Excel** : un clic copie la ligne, chaque info tombe dans sa propre cellule. Colonnes et ordre configurables, enregistrés sous forme de modèles.
- **Hors ligne et local** : aucune installation, aucun serveur. Les données restent dans le navigateur de l'ordinateur.
- **Interface en français ou en anglais** (drapeaux en haut à droite). Les données du catalogue restent en français.

### Utilisation

1. Ouvrir `catalogue.html` (double-clic, avec Chrome ou Edge de préférence).
2. Glisser dans la page les deux exports FTBE :
   - `Liste des articles.xml` (obligatoire)
   - `Liste détaillée des articles.xml` (recommandé : code exact, unité, fabriqué/acheté…)
3. Le catalogue est mémorisé pour les ouvertures suivantes. Pour le mettre à jour, cliquer sur **Charger les fichiers** avec les nouveaux exports.

Raccourcis : `/` pour rechercher, `↑` `↓` pour naviguer, `Entrée` pour copier.

### Confidentialité

Les exports XML contiennent des données internes (prix, références) : ils ne sont **pas versionnés** (voir `.gitignore`).

### À venir

- Remplissage automatique d'un fichier Excel : lire un `.xlsx`, reconnaître les noms de produits et compléter les colonnes manquantes.
- Lecteurs pour d'autres formats (CSV, Excel, XML structuré) avec association des colonnes.

---

## 🇬🇧 English

Fast search in the product catalogue (XML exports) with copy to Excel, in a single offline HTML file.

### Data source

Built for the **"Liste des articles"** and **"Liste détaillée des articles"** XML exports of **FTBE**, the ERP for the food trade (caterers, restaurants, bakeries) published by MDB Multimédia. These reports have no per-product structure (a flat sequence of text items): the tool includes a parser dedicated to this format. Other catalogue formats are not supported yet.

*Independent project, not affiliated with MDB Multimédia.*

### Features

- **Catalogue**: fuzzy search (typo- and accent-tolerant, also by product code), results ranked by relevance, filters by category, price and origin (made / purchased), detailed product sheet.
- **List**: paste a list of approximate product names (one per line, or an Excel column) and each line is matched to the most likely product, with a confidence indicator (sure / to check / not found) and a dropdown to pick another match.
- **Copy to Excel**: one click copies the row, each field lands in its own cell. Columns and their order are configurable and saved as presets.
- **Offline and local**: no install, no server. Data stays in the computer's browser.
- **French or English interface** (flags at the top right). Catalogue data stays in French.

### Usage

1. Open `catalogue.html` (double-click, preferably with Chrome or Edge).
2. Drop the two FTBE exports onto the page:
   - `Liste des articles.xml` (required)
   - `Liste détaillée des articles.xml` (recommended: exact code, unit, made/purchased…)
3. The catalogue is remembered for next time. To update it, click **Charger les fichiers** with the new exports.

Shortcuts: `/` to search, `↑` `↓` to navigate, `Enter` to copy.

### Privacy

The XML exports contain internal data (prices, references): they are **not tracked** (see `.gitignore`).

### Roadmap

- Automatic Excel filling: read an `.xlsx`, recognise product names and fill in the missing columns.
- Parsers for other formats (CSV, Excel, structured XML) with column mapping.

> The catalogue data (product names, categories) is in French.
