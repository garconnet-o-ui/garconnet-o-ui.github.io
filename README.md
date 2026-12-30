# oliv_website

Site personnel publié avec GitHub Pages : https://garconnet-o-ui.github.io/

Tout se modifie directement sur github.com, sans rien installer.

## Modifier un texte

1. Sur github.com, cliquer sur le fichier de la page (voir le tableau ci-dessous).
2. Cliquer sur l'icône crayon (« Edit this file »).
3. Remplacer le texte entre crochets `[...]` par le vrai contenu (en enlevant les crochets).
4. Cliquer sur « Commit changes ».
5. Le site est à jour 1 à 2 minutes après.

| Ce que je veux changer | Fichier |
|---|---|
| Prénom, nom, poste, labo, email, photo, liens HAL/ORCID | `_config.yml` |
| Texte de présentation et actualités de l'accueil | `index.md` |
| Axes, projets de recherche et publications | `recherche.md` |
| Postes, diplômes | `parcours.md` |
| Cours | `enseignement.md` |
| Polices et couleurs du site | `assets/style.css` (bloc « CHARTE GRAPHIQUE » en haut) |

## Changer la photo

1. Ouvrir le dossier `images`, cliquer sur « Add file » puis « Upload files » et déposer la photo (ex : `photo.jpg`).
2. Dans `_config.yml`, remplacer `photo: "images/photo.svg"` par `photo: "images/photo.jpg"`.

## Ajouter une publication avec un PDF

1. Ouvrir le dossier `pdfs`, « Add file » puis « Upload files », déposer le PDF.
   Conseil : un nom simple sans espaces ni accents, ex : `dupont-2026-revue.pdf`.
2. Dans `recherche.md`, dans la section « Publications », copier une ligne qui commence par `-`, la coller en haut de la bonne rubrique, et écrire à la fin : `[PDF](pdfs/dupont-2026-revue.pdf)`

## Petit mémo Markdown

| J'écris | Ça donne |
|---|---|
| `## Titre` | un titre de section |
| `- texte` | un élément de liste |
| `**texte**` | **gras** |
| `*texte*` | *italique* |
| `[texte](https://adresse)` | un lien |

Une ligne vide sépare deux paragraphes.

## Ajouter une page au menu

1. Créer un fichier, par exemple `colloques.md`, qui commence par :

   ```
   ---
   layout: default
   title: Colloques
   ---
   ```

2. Dans `_config.yml`, section `menu`, ajouter :

   ```
     - titre: "Colloques"
       lien: "colloques.html"
   ```

## En cas de problème

Si le site ne se met plus à jour après une modification, c'est souvent un guillemet oublié dans `_config.yml`. L'onglet « Actions » du dépôt GitHub montre en rouge la modification qui a échoué : il suffit de la corriger.
