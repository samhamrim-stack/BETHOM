# Portfolio de Thomas

Site portfolio d'une page pour un graphiste : présentation, articles récents, projets et formulaire de contact. Le site est en HTML et CSS, sans framework ni JavaScript.

## Structure du projet

```
.
├── index.html
├── style.css
├── README.md
└── images/
    ├── logo.png
    ├── menu.png
    ├── photo.png
    ├── projet1.png
    ├── projet2.png
    ├── projet3.png
    ├── fb.png
    ├── instagram.png
    ├── twitter.png
    └── linkedin.png
```

Les noms des fichiers et du dossier `images` doivent être respectés, car ils sont utilisés dans `index.html`.

## Lancer le site

Aucune installation n'est nécessaire : ouvrir `index.html` dans un navigateur.

Une connexion Internet est requise pour charger la police Heebo (Google Fonts). Sans connexion, une police sans empattement du système la remplace.

## Contenu de la page (`index.html`)

| Section | Repère | Contenu |
|---|---|---|
| Navigation | `<nav>` | Logo, liens et icône de menu mobile |
| En-tête | `<header>` | Présentation, bouton CV et photo |
| Blog | `#blog` | Deux articles récents |
| Portfolio | `#projets` | Trois projets avec image, date, type et description |
| Contact | `#contact` | Coordonnées et formulaire |
| Pied de page | `<footer>` | Réseaux sociaux et copyright |

## Styles (`style.css`)

Le fichier est divisé en neuf parties commentées : général, navigation, header, blog, portfolio, contact, formulaire, footer et responsive.

### Couleurs principales

| Couleur | Utilisation |
|---|---|
| `#21243D` | Texte |
| `#FF6464` | Bouton CV |
| `#EDF7FA` | Fond de la section blog |
| `#00A8CC` | Lien « View all » |
| `#142850` | Étiquettes de date des projets |
| `#8695A4` | Type de projet |
| `#F7F7F7` | Champs du formulaire |

### Responsive

| Largeur d'écran | Affichage |
|---|---|
| Plus de 1024 px | Version ordinateur, contenu limité à 1200 px |
| 1024 px et moins | Images adaptables, espacements réduits, image et texte des projets à parts égales |
| 700 px et moins | Contenu empilé, titre réduit, liens du menu remplacés par une icône, coordonnées masquées |

## Corrections apportées

### HTML

- Fermeture de la `<div>` de texte dans les trois projets.
- Ajout d'une option vide « Choisissez une option » dans les deux listes déroulantes obligatoires.
- Remplacement de `<P>` par `<p>` pour le sous-titre.

### CSS

- Ajout d'un palier à 1024 px pour les tablettes et petits écrans.
- Adaptation des images à la largeur disponible, pour supprimer le défilement horizontal sur mobile.
- Répartition égale entre l'image et le texte des projets sur tablette.
- Réduction du titre principal à 34 px et des espacements des projets sur mobile.

## Tests

- HTML et CSS vérifiés avec le Nu Html Checker (W3C) : 0 erreur.
- Affichage contrôlé dans Chromium à 10 largeurs, de 320 à 1280 px : aucun débordement horizontal.

Les tests d'affichage ont été faits avec des images de remplacement et une police de secours. Le rendu reste à vérifier avec les images définitives.

## Reste à faire

- [ ] Rendre le menu mobile fonctionnel : l'icône n'ouvre rien pour le moment.
- [ ] Relier le formulaire à un service d'envoi (`action` et `method` absents).
- [ ] Ajouter le fichier du CV et son lien sur le bouton « Télécharger mon CV ».
- [ ] Remplacer les liens des réseaux sociaux par ceux des profils.
- [ ] Décider si les coordonnées doivent rester masquées sur mobile.
- [ ] Ajouter une balise `<main>` autour des sections.
- [ ] Traduire les textes restés en anglais et vérifier les dates.
