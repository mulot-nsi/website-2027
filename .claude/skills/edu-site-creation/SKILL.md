---
name: edu-site-creation
description: Créer ou réécrire une page du site mulot.prof (projets/site, Astro Starlight, MDX) - TP, activité, cours de SNT ou de NSI. À utiliser avant d'écrire une nouvelle page, d'ajouter une section ou un exercice à une page existante, ou de revoir la construction pédagogique d'un TP. Ne concerne pas la reprise d'une page de l'ancien site, qui suit edu-site-migration-2024.
---

# Création d'une page du site

Les pages sont lues par des lycéens, en classe, sur un Chromebook. Une page est réussie quand
l'élève sait à chaque instant ce qu'il doit faire, où il doit le faire et ce qu'il doit obtenir.

Ce fichier donne les règles valables pour toute page. Les règles propres à un type de page sont
dans `references/`.

| Page à écrire                         | Lire aussi                                                    |
| :------------------------------------ | :------------------------------------------------------------ |
| TP de NSI (Python, CapyCode)          | `references/tp-nsi.md`                                        |
| Autre type (cours, TP de SNT, projet) | Pas encore de référence : reprendre une page voisine du thème |

Quand aucune référence n'existe, le dire dans le compte rendu.

## Avant d'écrire

1. Lire `.claude/CLAUDE.md` et le `README.md` du site.
2. Lire une page du même thème pour reprendre ses choix, et les pages du chapitre qui
   précèdent pour savoir ce que l'élève connaît déjà.
3. Lire la documentation des composants utilisés dans `src/content/docs/components/`.
4. Vérifier dans le programme officiel que la notion et le vocabulaire sont au programme.

N'utiliser que Starlight, les plugins installés et les composants maison. Pas de nouveau
composant, pas de CSS, sauf demande explicite.

## Fichier et en-tête

- Emplacement : `src/content/docs/<matiere>/<theme>/<nom-court>.mdx`, nom en kebab-case.
- La barre latérale est générée automatiquement. Régler `sidebar.order`, et ne modifier
  `src/config/sidebar/` que si un nouveau dossier apparaît.
- Pas de titre de niveau 1 : le titre vient de `title`.
- `description` tient en une phrase terminée par un point.
- `etapes: true` affiche la page section par section, chaque titre `##` devenant une étape
  de la colonne de droite.
- N'importer que les composants utilisés.

```mdx
---
title: Protection des fonctions
description: Protection des fonctions avec les assertions.
etapes: true
sidebar:
  order: 3
---

import { Steps } from "@astrojs/starlight/components";
import Callout from "@components/Callout.astro";
```

## Choisir le bon élément

| Besoin                                         | Élément                                                               |
| :--------------------------------------------- | :-------------------------------------------------------------------- |
| Suite d'actions que l'élève exécute            | `<Steps>`                                                             |
| Objectifs de la page                           | `<Callout type="objectives">`                                         |
| Énoncé d'un exercice                           | `<Callout type="question" title="Consigne">`                          |
| Ce que l'élève doit obtenir                    | `<Callout type="result" title="Résultat attendu" collapsible>`        |
| Correction, solution                           | `<Callout type="result" title="Solution" collapsible>`                |
| Aide facultative                               | `<Callout type="tip" title="…">`, `collapsible` si elle est longue    |
| Définition, notion à retenir                   | `<Callout type="key" title="…">`                                      |
| Exemple                                        | `<Callout type="example">`                                            |
| Piège, erreur fréquente                        | `<Callout type="caution">`                                            |
| Prérequis, auto-vérification en fin de section | `<Checklist>`, phrases à la première personne                         |
| Ouverture d'une application                    | `<AppLink app="capycode" />` (clés dans `src/config/apps.ts`)         |
| Lien externe                                   | `<Link href="…">`                                                     |
| Touche ou raccourci clavier                    | `<Kbd windows="Ctrl+S" mac="Cmd+S" />`                                |
| Image                                          | `<Image … class="mx-auto block" />`, selon la skill `edu-site-images` |
| Bloc de code                                   | Selon la skill `starlight-codeblocks`                                 |

Laisser une ligne vide après la balise ouvrante d'un composant et avant sa balise fermante.

## Étapes

- Une étape contient une seule action et commence par un verbe à l'impératif, à la deuxième
  personne du pluriel.
- Reprendre la ponctuation finale des étapes de la page voisine.
- **Laisser une ligne vide après la première étape, et seulement après elle.** Cela suffit
  à écarter toutes les étapes de la liste à l'affichage.
- Un bloc de code ou une image placé dans une étape est indenté de 3 espaces.
- Une explication n'est pas une étape : elle se place dans le texte, avant la liste.

```mdx
<Steps>

1. Lancez <AppLink app="capycode" />

2. Ouvrez le menu **Fichier** puis cliquez sur **Nouveau projet**
3. Nommez-le **Chapitre 4 - Assertions**

</Steps>
```

## Blocs de code

Le titre du bloc dit à l'élève où il se trouve.

| Contenu                                  | Ligne d'ouverture                                   |
| :--------------------------------------- | :-------------------------------------------------- |
| Code d'un fichier                        | ` ```python title="fichier.py" icon="python" `      |
| Saisie et affichage de la console Python | ` ```text title="Console Python" frame="terminal" ` |
| Commande Linux                           | ` ```bash title="Terminal" frame="terminal" `       |

Du code Python dans une phrase prend le suffixe de langage dans les accents graves :
`` `multiplication(2, 2){:python}` ``.

## Rédaction

- Vouvoiement, phrases courtes, une idée par phrase.
- Typographie française : guillemets « », espace insécable avant `:` `;` `?` `!`.
- Pas de deux-points dans le contenu. En particulier, aucune phrase de la forme « concept :
  détail » (« Créez un projet : ouvrez le menu **Fichier** »). La seule exception est le
  deux-points qui annonce un exercice ou un exemple (bloc de code, appel dans la console).
  - Deux idées liées forment une seule phrase (« Ouvrez le menu **Fichier** puis cliquez sur
    **Nouveau projet** ») ou deux phrases.
  - Des exemples courts se placent entre parenthèses (« ses éléments (murs, toit, porte…) »).
  - Une liste est introduite par une phrase terminée par un point, et chaque élément commence
    par une majuscule.
  - La règle vaut aussi pour les textes alternatifs des images et les commentaires du code
    donné aux élèves.
- En gras : les éléments d'interface à cliquer (**Fichier**, **Exécuter**) et les noms de
  fichiers (**multiplication.py**). En code : les identifiants, les commandes, les valeurs.
- En italique : les termes étrangers (_docstring_, _doctest_).
- Ne jamais décrire un comportement d'application sans l'avoir vérifié. Sinon, le signaler
  dans le compte rendu.

## Vérifications

1. Exécuter tout code donné à l'élève et tout appel demandé, puis recopier l'affichage réel.
   Dire dans le compte rendu ce qui n'a pas été exécuté dans l'application des élèves.
2. Relire chaque affirmation du texte contre cet affichage : ce que la page annonce doit être
   ce que l'élève verra.
3. `pnpm exec prettier --write <fichier>`
4. `pnpm build`, en lisant les avertissements.

Ne pas commiter sans demande explicite.
