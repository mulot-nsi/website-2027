# TP de NSI

Un TP de NSI fait découvrir une notion du programme par la pratique, en Python, dans CapyCode.
Pages de référence : `src/content/docs/nsi1re/fonctions/doctest.mdx` et `assertions.mdx`
(TP court, une notion) et `decomposition.mdx` (TP long, fichiers fournis).

## Plan

Un TP court suit ce plan, avec `etapes: true`. Chaque titre `##` est une étape de la colonne
de droite.

| Section                  | Contenu                                                               |
| :----------------------- | :-------------------------------------------------------------------- |
| `## Introduction`        | Le problème posé en deux ou trois phrases, puis les objectifs         |
| `## Préparation`         | L'ouverture de CapyCode et la création du projet                      |
| `## Activité guidée`     | La notion découverte pas à pas sur un exemple, en sous-sections `###` |
| `## Mise en application` | Un exercice où l'élève réutilise seul la notion                       |
| `## Pour approfondir`    | Facultatif : liens vers des ressources, classés par objectif          |

Un TP long remplace « Activité guidée » par plusieurs sections `##` qui suivent la progression
du problème.

### Introduction

- Les objectifs sont dans `<Callout type="objectives">`, formulés par « Savoir… » ou
  « Comprendre… ». Avec un seul objectif, ajouter `title="Objectif"`.
- Les prérequis, s'il y en a, sont dans `<Checklist title="Prérequis">`, formulés par
  « Je sais… ». Ils ne citent que des notions des pages précédentes.

### Préparation

```mdx
L'ensemble de cette activité se fera sur **CapyCode**, un éditeur de code Python qui fonctionne directement dans le navigateur, sans aucune installation.

<Steps>

1. Lancez <AppLink app="capycode" />

2. Ouvrez le menu **Fichier** puis cliquez sur **Nouveau projet**
3. Nommez-le **Chapitre 4 - Assertions**

</Steps>
```

Le projet se nomme **Chapitre N - Notion**. Des fichiers fournis vont dans
`public/files/nsi1re/` sous forme de ZIP, importé par le menu **Fichier** puis
**Importer (ZIP)**.

### Activité guidée

Chaque sous-section `###` suit le même déroulé :

1. un court texte qui dit ce que l'élève va faire et pourquoi ;
2. le code à lire ou à compléter ;
3. les actions dans `<Steps>` ;
4. le résultat dans `<Callout type="result" title="Résultat attendu" collapsible>`.

La dernière sous-section peut se terminer par une correction repliable.

Quand l'élève complète un code déjà en place, le bloc montre le contexte et marque les lignes à
ajouter avec `ins={…}` sur la ligne d'ouverture. Elles s'affichent en vert, avec un `+` dans la
marge. L'étape dit « Ajoutez… » et non « Implémentez… », pour que l'élève ne modifie pas les
lignes voisines.

````mdx
```python title="multiplication.py" icon="python" ins={5-6}
def multiplication(x, y):
    """
    --- Docstring ---
    """
    assert isinstance(y, int)
    assert y >= 0

    # --- Code ---
```
````

### Mise en application

```mdx
Vous allez maintenant appliquer les concepts découverts dans le cadre de l'activité guidée.

<Callout type="question" title="Consigne" icon="clipboard-list">

Énoncé de la fonction à écrire, suivi d'un exemple d'appel dans la console Python.

<Steps>

1. …

2. …

</Steps>

</Callout>
```

- Les étapes reprennent aussi les acquis des TP précédents (documentation, tests).
- L'élève écrit d'abord l'algorithme en pseudo-code sur une feuille de brouillon, puis
  l'implémente une fois qu'il est au point. L'étape du brouillon contient la correction de
  l'algorithme dans un encadré replié, indenté de 3 espaces sous l'étape. Cette correction ne
  donne que l'algorithme, pas ce que les étapes suivantes demandent de trouver.
- Une aide sur un point hors sujet du TP se place après la consigne, dans un
  `<Callout type="tip" title="…">` par point.
- Pas de correction du code Python, sauf demande.

````mdx
4. Sur une feuille de brouillon, écrivez l'algorithme de la fonction en pseudo-code

   <Callout type="result" title="Correction de l'algorithme" collapsible>

   ```text
   reste ← a
   quotient ← 0
   Tant que reste ≥ b :
      reste ← reste - b
      quotient ← quotient + 1
   renvoyer quotient
   ```

   </Callout>
````

### Auto-vérification

Un TP long peut terminer chaque section par une `<Checklist>` de phrases « J'ai… ». Dans ce
cas, toutes les sections en ont une.

## CapyCode

Employer toujours les mêmes mots, pour que l'élève retrouve ce qu'il voit à l'écran.

| Action               | Formulation                                                                               |
| :------------------- | :---------------------------------------------------------------------------------------- |
| Créer un fichier     | « Dans le terminal de CapyCode, créez le fichier **x.py** avec la commande `touch x.py` » |
| Ouvrir un fichier    | « Ouvrez le fichier **x.py** depuis l'**Explorateur** de CapyCode »                       |
| Lancer le programme  | « Cliquez sur le bouton **Exécuter** »                                                    |
| Appeler une fonction | « depuis la console Python », après une exécution qui la rend disponible                  |

- Le **terminal** reçoit les commandes Linux, la **console Python** reçoit les appels. Le
  rappeler quand une étape risque la confusion.
- Après une modification du fichier, l'élève doit cliquer de nouveau sur **Exécuter** pour que
  la console connaisse la nouvelle version. L'écrire dans les étapes.
- Une boucle infinie peut bloquer l'onglet. Ordonner les étapes pour que l'élève ne puisse pas
  en déclencher une par un simple test.

## Python

- S'en tenir au programme de la classe et à ce que les pages précédentes ont introduit. Pas
  d'annotations de type.
- Une _docstring_ décrit la fonction, puis chaque paramètre sous la forme `nom -- Description`,
  puis, selon le TP, les tests. Elle s'adresse à celui qui appelle la fonction : elle dit ce
  que fait la fonction, pas comment.
- L'algorithme n'est jamais dans la _docstring_. Dans l'activité guidée, il est donné en
  pseudo-code dans l'étape d'implémentation (« Implémentez l'algorithme suivant en Python : »),
  dans un bloc `text` indenté de 3 espaces.
- Dans le pseudo-code, les variables portent des noms explicites (`total`, `reste`,
  `quotient`), et la fonction ne porte pas le nom d'une de ses variables.

```python
def multiplication(x, y):
    """
    Renvoie le produit de x par y.

    x -- Nombre
    y -- Entier positif ou nul

    >>> multiplication(2, 3)
    6
    """
```

- Les tests se lancent par ce bloc, placé en fin de fichier :

```python
if __name__ == "__main__":
    import doctest
    doctest.testmod()
```

- Dans un affichage d'erreur, les numéros de ligne doivent correspondre au fichier que l'élève
  a réellement sous les yeux. Surligner les lignes à lire (`{1,6}` sur la ligne d'ouverture).

## Construction pédagogique

Ces critères servent à choisir les exemples et à relire un TP.

- **L'exemple guidé est simple et son résultat est connu de l'élève.** Toute l'attention doit
  aller à la notion, pas à l'algorithme.
- **Le besoin précède l'outil.** L'élève constate d'abord le problème (un résultat faux, une
  erreur, une répétition), puis découvre la notion qui le résout. Un résultat faux obtenu sans
  message d'erreur est le constat le plus parlant.
- **Chaque règle est justifiée par une observation.** Une contrainte que rien ne motive est
  retirée. Exemple : on ne pose une précondition que sur un paramètre pour lequel l'algorithme
  échoue réellement.
- **Le texte dit exactement ce que l'élève observe.** Si deux appels sur quatre fonctionnent,
  le texte le dit et l'explique.
- **La mise en application n'est pas un clone de l'activité guidée.** Elle porte sur la même
  notion mais oblige l'élève à décider quelque chose lui-même. Exemple : après des préconditions
  identiques sur un paramètre, un exercice où elles diffèrent d'un paramètre à l'autre.
- **Une situation crédible vaut mieux qu'une contrainte arbitraire.** « On suppose que
  l'opérateur `//` n'existe pas » justifie de réécrire une division.
