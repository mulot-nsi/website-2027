---
name: edu-site-images
description: Ajouter, capturer, recadrer ou optimiser une image du site mulot.prof (projets/site). À utiliser avant toute capture d'écran d'une application (CapyCode, Filius…), tout ajout ou remplacement d'image dans une page, et toute réduction du poids des images.
---

# Images du site

Les élèves consultent le site sur des Chromebook ASUS CM14 (CM1406), écran 14 pouces.
Une image est réussie quand l'élève y lit sans effort ce que l'énoncé lui demande de regarder,
et qu'elle montre l'application telle qu'il la voit sur son propre écran.

## Repères

| Repère                             | Valeur         | Origine                                                      |
| :--------------------------------- | :------------- | :----------------------------------------------------------- |
| Dalle du Chromebook                | 1920 × 1200    | Fiche technique, confirmée par l'utilisateur                 |
| Écran vu par ChromeOS              | 1396 × 873     | Taille d'affichage réglée à 110 %, relevée par l'utilisateur |
| Zone d'affichage Chrome de l'élève | **1396 × 700** | Relevée par l'utilisateur, fenêtre agrandie                  |
| Colonne de texte du site           | 720 px         | `--sl-content-width: 45rem` de Starlight                     |
| Largeur maximale d'une image       | **1440 px**    | Deux fois la colonne, net sur tous les écrans                |

ChromeOS recalcule la taille de l'écran selon le réglage « Taille d'affichage ». Un élève qui change
ce réglage n'a donc plus la même zone d'affichage. Les captures visent le réglage à 110 %.

Dans la page, l'image occupe au plus les 720 px de la colonne.
Le plugin `starlight-image-zoom` l'agrandit au clic, mais l'élève doit pouvoir lire l'essentiel sans cliquer.

## Placement et insertion

- Fichier dans `src/assets/images/`, nommé `<matiere>_<theme>_<sujet>.png`
  (`nsi1re_fonctions_capycode_touch.png`). Jamais dans `public/`, où rien n'est optimisé.
- Insertion avec `<Image>` d'`astro:assets`, qui convertit en WebP à la construction :

  ```mdx
  import { Image } from "astro:assets";

  <Image
    src={import("@/assets/images/nsi1re_fonctions_capycode_touch.png")}
    alt="Terminal de CapyCode après la commande touch salutation.py"
    class="mx-auto block"
  />
  ```

- Le `alt` décrit ce que l'élève doit voir dans l'image.

## Capture d'écran d'une application

Les captures se font avec Claude in Chrome (`mcp__claude-in-chrome__*`), dans un nouvel onglet,
sur le compte réel de l'utilisateur. Ne rien y supprimer ni écraser, et lui dire ce qui a été créé ou modifié.

### Choisir le cadrage

- **Zone utile** (cas général) : dès que l'élève doit lire quelque chose (terminal, menu, Explorateur, code),
  la capture se limite à cette zone. Une fenêtre entière réduite à 720 px divise la taille du texte
  par deux et le rend illisible.
- **Fenêtre entière** : seulement pour présenter la disposition générale de l'application.

### Procédure

1. **Taille de la fenêtre.** Demander la zone d'affichage de l'élève avec `resize_window`,
   puis lire `innerWidth` et `innerHeight` avec `javascript_tool`. `resize_window` annonce un succès
   même quand la fenêtre n'a pas bougé (plein écran, fenêtre agrandie ou ancrée), donc seule cette lecture fait foi.
   - Pour une fenêtre entière, la taille du tableau est obligatoire. Si elle n'est pas atteinte,
     demander à l'utilisateur de régler sa fenêtre plutôt que de capturer à une autre taille.
   - Pour une zone utile, la disposition compte moins. Capturer si la zone s'affiche comme chez l'élève
     (pas de panneau replié ni de texte tronqué) et indiquer la taille réelle dans le compte rendu.
2. **État de l'application.** Préparer exactement ce que l'énoncé décrit (projet, fichier ouvert, commande tapée).
   CapyCode se capture en thème sombre, comme les captures existantes.
   Vérifier qu'aucune donnée personnelle n'apparaît (nom, adresse électronique, autres projets).
3. **Curseur.** Le pointeur de la souris est dessiné dans les captures. Le sortir de la zone avec `hover`.
4. **Capture.** `computer` avec `action: "zoom"`, `region` limitée au cadrage choisi et `save_to_disk: true`.
   Sur l'écran Retina de l'utilisateur, une région de 720 px CSS de large donne directement
   une image de 1440 px, nette. Une région plus large est rendue avec moins de pixels par point,
   et la fenêtre entière sort à peu près à l'échelle 1. Préférer donc une région d'au plus 720 px de large
   à un recadrage après coup, qui partirait d'une image moins détaillée.
5. **Contrôle.** Ouvrir le fichier obtenu avec `Read`. Vérifier le cadrage, l'absence du curseur
   et la netteté du texte, puis relever ses dimensions (`sips -g pixelWidth -g pixelHeight`).
6. **Largeur.** Ramener à 1440 px au plus si l'image dépasse. Ne jamais agrandir une image plus étroite.
7. Fermer l'onglet.

Réduction et, si besoin, recadrage se font avec `sharp`, installé avec le site (commandes à lancer depuis `projets/site`) :

```sh
# Réduire à 1440 px de large au plus
node -e 'const s=require("sharp"),fs=require("fs"),f=process.argv[1];s(f).resize({width:1440,withoutEnlargement:true}).toBuffer().then(b=>fs.writeFileSync(f,b))' chemin/image.png

# Recadrer (valeurs en pixels de l'image)
node -e 'const s=require("sharp"),fs=require("fs"),[f,l,t,w,h]=process.argv.slice(1);s(f).extract({left:+l,top:+t,width:+w,height:+h}).toBuffer().then(b=>fs.writeFileSync(f,b))' chemin/image.png GAUCHE HAUT LARGEUR HAUTEUR
```

## Optimisation du poids

À faire pour toute image ajoutée ou remplacée, une fois le cadrage et la largeur réglés.
Garder d'abord une copie de l'original dans le dossier temporaire de la session.

- **Capture ou schéma en PNG** : recompression en palette de 256 couleurs.

  ```sh
  node -e 'const s=require("sharp"),fs=require("fs"),f=process.argv[1];s(f).png({palette:true,quality:90,compressionLevel:9,effort:10}).toBuffer().then(b=>fs.writeFileSync(f,b))' chemin/image.png
  ```

- **Photo ou image à dégradés** : la palette y crée des bandes. Garder le format d'origine
  et se contenter de ramener la largeur à 1440 px, puisqu'Astro produit le WebP servi aux élèves.
- **SVG** : servi tel quel, sans conversion, donc son poids arrive entier chez l'élève.
  Le passer dans `svgo` avec `pnpm dlx svgo@4 --multipass fichier.svg`. Cette commande télécharge `svgo`
  depuis npm. La proposer à l'utilisateur plutôt que de la lancer sans son accord.

Ouvrir ensuite l'image et la comparer à l'original. Si le texte a perdu en netteté ou si les couleurs
ont changé, revenir à l'original.

## Vérification

1. `pnpm build` se termine sans avertissement.
2. L'image s'affiche dans la page, centrée, et son texte se lit à la largeur de la colonne.
3. Le compte rendu indique la taille de la fenêtre lors de la capture, le cadrage retenu,
   les dimensions de l'image et son poids avant et après optimisation.
