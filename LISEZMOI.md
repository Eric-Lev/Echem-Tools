# Site Echem-Tools — hébergé par l'Université d'Angers (echem-tools.univ-angers.fr)

Un seul site pour les trois logiciels : une page d'accueil, puis une page par
logiciel, chacune en anglais et en français.

## Contenu
- `index.html` / `fr/index.html` : l'accueil (les trois logiciels, gratuité et inscription, rubrique « Données » commune)
- `cvsim/`, `datafit/`, `secplot/` : une page par logiciel (`fr/` pour le français)
- `assets/` : feuille de style (une couleur par logiciel), polices, script
- `docs/` : les trois licences d'utilisation (versions validées par les tutelles) et les plaquettes de CVSim
- `images/` : illustrations, captures, icônes

## Ce que le site contient de lui-même
- Les deux polices (Source Sans 3, Source Serif 4, licence SIL OFL 1.1) sont servies par le site : aucune requête vers Google Fonts.
- Aucun cookie, aucune mesure d'audience, rie## Mise en ligne
Le site est statique (HTML, CSS, un petit script) et tous ses liens sont
relatifs : il fonctionne tel quel, sans base de données, sans langage serveur
et sans configuration.

1. Déposer **le contenu** de ce dossier (pas le dossier lui-même), avec tous
   ses sous-dossiers, à la racine de `echem-tools.univ-angers.fr`.
2. Vérifier les pages :
   - accueil : `https://echem-tools.univ-angers.fr/` (français : `/fr/`)
   - CVSim : `/cvsim/`, DataFit : `/datafit/`, SECPlot : `/secplot/` (français : ajouter `fr/`)
3. Le serveur doit servir `index.html` comme page par défaut d'un dossier, et
   les polices `.woff2` avec le type `font/woff2`.

Mise à jour : remplacer le fichier modifié au même endroit ; rien d'autre à faire.

Mentions légales : éditeurs Olivier Alévêque et Eric Levillain ; hébergeur
Université d'Angers, 40 rue de Rennes, BP 73532, 49035 Angers Cedex 01, France
(dans le pied de chaque page).
