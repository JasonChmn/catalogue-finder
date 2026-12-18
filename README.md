# Catalogue Finder

**[🇫🇷 Français](#-français) · [🇬🇧 English](#-english)**

---

## 🇫🇷 Français

Recherche rapide dans le catalogue articles (exports XML) et copie vers Excel, en un seul fichier HTML hors ligne.

### Source des données

Conçu pour l'export XML **« Liste des articles »** de **FTBE**, le logiciel de gestion (ERP) pour les métiers de bouche édité par MDB Multimédia. Ce rapport n'a pas de structure par produit (une suite de textes à plat) : l'outil contient un lecteur dédié à ce format. D'autres formats de catalogue ne sont pas pris en charge pour l'instant.

*Projet indépendant, sans lien avec MDB Multimédia.*

### Fonctionnalités

- **Catalogue** : recherche approximative (tolère les fautes, les accents, cherche aussi par code), résultats triés par pertinence, filtres par catégorie et prix, fiche détaillée de chaque produit.
- **Liste** : on colle une liste de noms approximatifs (un par ligne, ou une colonne Excel) et chaque ligne est associée au produit le plus probable, avec un indicateur de confiance (sûr / à vérifier / introuvable) et un menu pour choisir une autre correspondance. Une ligne qui nomme une prestation (« peinture duo de cube moulure vert », « pose stickers buffet moulure ») est chiffrée avec la grille coloris & stickage.
- **Compléter un Excel** : on dépose la grille tarifaire des coloris et un fichier Excel de matériel (tableaux Qté / Code FTBE / Article / PRIX). Chaque ligne est retrouvée dans le catalogue (objets) ou dans la grille (prestations : peinture, habillage, pose de stickers, rattachées à l'objet de la ligne au-dessus). L'outil complète les codes et prix manquants, sans jamais remplacer une valeur saisie, et produit le même fichier Excel complété (photos et mise en page intactes) : jaune = à vérifier, rose = la valeur saisie ne correspond pas au catalogue ou à la grille. Les photos du fichier sont affichées à côté de chaque tableau (clic pour agrandir).
- **Grille coloris & stickage** : consultation de la grille tarifaire (prix par technique, pose de stickers), avec filtre et accès à la fiche catalogue de chaque code.
- **Copie vers Excel** : un clic copie la ligne, chaque info tombe dans sa propre cellule. Colonnes et ordre configurables, enregistrés sous forme de modèles.
- **Hors ligne et local** : aucune installation, aucun serveur. Les données restent dans le navigateur de l'ordinateur.
- **Interface en français ou en anglais** (drapeaux en haut à droite). Les données du catalogue restent en français.

### Utilisation

1. Ouvrir `catalogue.html` (double-clic, avec Chrome ou Edge de préférence).
2. Glisser dans la page l'export FTBE **`Liste des articles.xml`** (format XML).
3. Le catalogue est mémorisé pour les ouvertures suivantes. Pour le mettre à jour, cliquer sur **Charger les fichiers** avec le nouvel export.

> ⚠️ Utiliser **uniquement « Liste des articles »**, et surtout pas « Liste détaillée des articles » : malgré son nom, ce n'est pas la même liste avec plus d'infos, mais un rapport de gestion (stock, coûts) sans descriptifs, photos ni catégories du catalogue, qui contient aussi des milliers d'articles non vendus.

Raccourcis : `/` pour rechercher, `↑` `↓` pour naviguer, `Entrée` pour copier.

### Confidentialité

Les exports XML contiennent des données internes (prix, références) : ils ne sont **pas versionnés** (voir `.gitignore`).

### À venir

- Découpage automatique des cellules Article sur plusieurs lignes (objet + prestations) dans l'onglet Compléter un Excel.
- Lecteurs pour d'autres formats (CSV, Excel, XML structuré) avec association des colonnes.

---

## 🇬🇧 English

Fast search in the product catalogue (XML exports) with copy to Excel, in a single offline HTML file.

### Data source

Built for the **"Liste des articles"** XML export of **FTBE**, the ERP for the food trade (caterers, restaurants, bakeries) published by MDB Multimédia. This report has no per-product structure (a flat sequence of text items): the tool includes a parser dedicated to this format. Other catalogue formats are not supported yet.

*Independent project, not affiliated with MDB Multimédia.*

### Features

- **Catalogue**: fuzzy search (typo- and accent-tolerant, also by product code), results ranked by relevance, filters by category and price, detailed product sheet.
- **List**: paste a list of approximate product names (one per line, or an Excel column) and each line is matched to the most likely product, with a confidence indicator (sure / to check / not found) and a dropdown to pick another match. A line naming a service ("peinture duo de cube moulure vert", "pose stickers buffet moulure") is priced from the colour & sticker grid.
- **Complete an Excel**: drop the colour price grid and an equipment Excel file (Qté / Code FTBE / Article / PRIX tables). Each row is matched in the catalogue (items) or in the grid (services: painting, covering, sticker fitting, attached to the item on the row above). Missing codes and prices are filled in, values already entered are never replaced, and the same Excel file is produced, completed (pictures and layout untouched): yellow = to check, pink = the value entered does not match the catalogue or the grid. The file's pictures are shown next to each table (click to enlarge).
- **Colour & sticker grid**: browse the colour price grid (price per technique, sticker fitting), with a filter and a link to the catalogue sheet of each code.
- **Copy to Excel**: one click copies the row, each field lands in its own cell. Columns and their order are configurable and saved as presets.
- **Offline and local**: no install, no server. Data stays in the computer's browser.
- **French or English interface** (flags at the top right). Catalogue data stays in French.

### Usage

1. Open `catalogue.html` (double-click, preferably with Chrome or Edge).
2. Drop the FTBE export **`Liste des articles.xml`** (XML format) onto the page.
3. The catalogue is remembered for next time. To update it, click **Charger les fichiers** with the new export.

> ⚠️ Use **only "Liste des articles"**, never "Liste détaillée des articles": despite its name, it is not the same list with more details but a management report (stock, costs) without descriptions, photos or catalogue categories, which also contains thousands of items that are not for sale.

Shortcuts: `/` to search, `↑` `↓` to navigate, `Enter` to copy.

### Privacy

The XML exports contain internal data (prices, references): they are **not tracked** (see `.gitignore`).

### Roadmap

- Automatic splitting of multi-line Article cells (item + services) in the Complete an Excel tab.
- Parsers for other formats (CSV, Excel, structured XML) with column mapping.

> The catalogue data (product names, categories) is in French.
