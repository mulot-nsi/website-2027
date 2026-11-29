---
name: edu-site-migration-2024
description: Migrer une page de l'ancien site mulot.prof 2024 (Material for MkDocs, dossier website-2024/src/docs) vers le site Starlight (projets/site). À utiliser dès qu'il faut convertir, porter ou reprendre un cours, un TP ou une activité de website-2024 en MDX.
---

# Migration du site 2024 (MkDocs) vers Starlight

Source : `/Users/ymulot/teacher/website-2024/src/docs/` (Material for MkDocs).
Cible : `src/content/docs/` du projet `site` (Astro, Starlight, `.mdx`).

Lire d'abord `.claude/CLAUDE.md` et le `README.md` du site : la migration est **fidèle**
(pas de nouveau composant, pas d'extension). Un élément sans équivalent direct prend
l'équivalent existant le plus proche, et il est **signalé** dans le compte rendu.

## Démarche

1. Lire la page source en entier, ainsi que l'`index.md` de son dossier (souvent une grille
   de cartes qui donne le libellé de l'activité).
2. Lire une page déjà migrée du même thème pour reprendre ses choix (ex. :
   `nsi1re/fonctions/decomposition.mdx`) et les docs des composants dans
   `src/content/docs/components/`.
3. Choisir l'emplacement : les dossiers numérotés deviennent des dossiers sans numéro
   (`04-fonctions` → `fonctions`), le fichier prend un nom court en kebab-case. Les sous-dossiers
   d'activités (`programmation-defensive/activite1.md`) sont aplatis dans le dossier du thème.
   La barre latérale est auto-générée : régler `sidebar.order`, et ne modifier
   `src/config/sidebar/*.mjs` que si un nouveau dossier apparaît.
4. Convertir avec les tables ci-dessous.
5. Images : copier dans `src/assets/images/` en préfixant `<matiere>_<theme>_`
   (`nsi1re_fonctions_maisons.png`), insérer avec `<Image>` d'`astro:assets`
   et un `alt` descriptif, en suivant la skill `edu-site-images`.
   Fichiers à télécharger : `public/files/<matiere>/`.
6. Appliquer les adaptations permanentes (section suivante).
7. Lancer `pnpm exec prettier --write <fichier>` puis `pnpm build` et lire les avertissements
   (notamment ceux de `starlight-codeblocks`).
8. Compte rendu : fichiers créés, équivalences approximatives, contenus adaptés,
   et **erreurs repérées dans l'original, non corrigées** (fautes, numérotations, chemins incohérents).

## Adaptations permanentes

- **Éditeur : CapyCode remplace Thonny.** Toute mention de Thonny (ou « l'IDE de votre choix »)
  devient CapyCode :
  - « Lancez Thonny » → `Connectez-vous à <AppLink app="capycode" />` (dans une `<Steps>`) ;
  - « Exécutez le programme » / `F5` → « avec le bouton **Exécuter** » ;
  - « Créez un nouveau fichier `CTRL+N` » → « Dans CapyCode, créez un nouveau fichier nommé **x.py** » ;
  - fichiers fournis en ZIP → « Dans CapyCode, ouvrez le menu **Fichier** puis cliquez sur
    **Importer (ZIP)** » ;
  - les encadrés propres à Thonny (raccourcis, installation) sont retirés et signalés.
- **Plus d'organisation de dossiers locaux** (OneDrive, Zone personnelle, `NSI\chapitre_XX`) :
  la section disparaît avec CapyCode ; les chemins d'enregistrement deviennent un simple nom de fichier.
- Les points d'usage de CapyCode non vérifiés (console interactive après exécution,
  raccourcis…) sont signalés plutôt qu'inventés.

## Encadrés (admonitions)

`!!!` = encadré ouvert, `???` = repliable (`collapsible`), `???+` = repliable ouvert (`collapsible open`).
Importer `Callout from "@components/Callout.astro"`. Laisser une ligne vide après la balise
ouvrante et avant la fermante.

| MkDocs                                             | Starlight                                                   |
| :------------------------------------------------- | :---------------------------------------------------------- |
| `target "Objectif(s)"`                             | `<Callout type="objectives">` (titre conservé si singulier) |
| `note "Instructions"`                              | `<Steps>` seul, sans encadré                                |
| `note "Consigne"`, `question`                      | `<Callout type="question" title="Consigne">`                |
| `success "Résultat attendu"`, solution, correction | `<Callout type="result" title="…" collapsible>`             |
| `tip "Aide - …"`, `help`                           | `<Callout type="tip" title="Aide - …" collapsible>`         |
| `tip "Conseil…"` ouvert                            | `<Callout type="tip" title="…">`                            |
| `info`, `note` (remarque)                          | `<Callout type="key">` si définition, sinon `type="note"`   |
| `example`                                          | `<Callout type="example">`                                  |
| `warning`, `caution`                               | `<Callout type="caution">`                                  |
| `danger`                                           | `<Callout type="danger">`                                   |

## Autres éléments

| MkDocs                                            | Starlight                                                                           |
| :------------------------------------------------ | :---------------------------------------------------------------------------------- |
| `# Titre` (H1)                                    | supprimé : devient `title` du frontmatter                                           |
| frontmatter `title`/`description`                 | repris, `description` terminée par un point ; `etapes: true` pour un TP en étapes   |
| `[:material-…: texte](url)` externe               | `<Link href="url">texte</Link>` (icône supprimée)                                   |
| `{:target="_blank"}`                              | supprimé (`Link` s'en charge)                                                       |
| liste numérotée d'instructions                    | `<Steps>`                                                                           |
| `=== "Onglet"` (plusieurs onglets de contenu)     | `<Tabs>` / `<TabItem label="…" icon="…">`                                           |
| `=== "Onglet"` ne contenant que des blocs de code | `:::code-tabs` avec `label="…"` sur chaque bloc                                     |
| onglet unique `=== ":material-console: Console"`  | bloc seul : ` ```python title="Console" frame="terminal" ` (`pycon` absent du site) |
| sortie console non Python (traceback, doctest)    | ` ```text title="Console" frame="terminal" `                                        |
| code d'un fichier                                 | ` ```python title="fichier.py" icon="python" `                                      |
| `` `#!python code` ``                             | `` `code{:python}` `` (suffixe **dans** les backticks)                              |
| `++ctrl+s++`, `<kbd>…</kbd>`                      | `<Kbd windows="Ctrl+S" mac="Cmd+S" />` (`starlight-kbd/components`)                 |
| `<figure markdown>` autour d'un tableau           | tableau Markdown seul                                                               |
| `<figure markdown>` + image                       | `<Image … class="mx-auto block" />`                                                 |
| `<div class="grid cards">`                        | `<CardGrid>` / `<LinkCard>` de Starlight                                            |
| `<i class="icon …">`, `:fontawesome-…:`           | supprimé                                                                            |
| `*texte*`                                         | `_texte_` (Prettier)                                                                |

Un bloc de code dans une étape de liste est indenté de 3 espaces sous le texte de l'étape.

## Ce qu'on ne fait pas

- Pas de correction du texte d'origine : les erreurs sont listées dans le compte rendu.
- Pas d'ajout de `Checklist`, `Scrollycoding`, `CodeWalkthrough` ou de reformulation :
  ce sont des évolutions que l'utilisateur décide ensuite.
- Pas de commit sans demande explicite.
