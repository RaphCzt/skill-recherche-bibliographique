# skill-recherche-bibliographique

Skill Claude pour faire une recherche bibliographique (alphaXiv + vérification DBLP), évaluer la pertinence d'une problématique et rédiger un article scientifique sourcé en LaTeX/BibTeX.

## Installation

Dans Claude Code :

```text
/plugin marketplace add RaphCzt/skill-recherche-bibliographique
/plugin install recherche-biblio-article@raphczt-skills
```

Puis relancer Claude Code, ou taper `/reload-plugins`.

## Utilisation

Donner une problématique à Claude, ou appeler le skill directement :

```text
/recherche-biblio-article:recherche-biblio-article <votre problématique>
```

## Prérequis

- Connecteur alphaXiv (recommandé) : sans lui, le skill utilise la recherche web.
- Python 3 : génération de la bibliographie et vérification des citations.
- LaTeX avec `latexmk` (optionnel) : compilation du PDF.

## Mise à jour

```text
/plugin marketplace update raphczt-skills
/plugin update recherche-biblio-article@raphczt-skills
```
