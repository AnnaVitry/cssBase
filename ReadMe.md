# Guide pour lancer les fichiers .qmd

Ce guide explique comment prévisualiser et générer les fichiers Quarto `.qmd` dans ce dossier.

## Prérequis

- Installer [Quarto](https://quarto.org/).
  - Pour installer Quarto :
    ```bash
    conda install -c conda-forge quarto
    # ou
    pip install quarto-cli
    # ou télécharger depuis https://quarto.org/docs/get-started/
    ```
- (Optionnel) Installer [R](https://cran.r-project.org/) ou [Python](https://www.python.org/) si vos fichiers `.qmd` utilisent ces langages. 
- Python3

## Prévisualiser un fichier .qmd

Pour prévisualiser un fichier `.qmd` dans le navigateur avec rechargement automatique :

```bash
quarto preview <nom_du_fichier>.qmd
```

Exemple :
```bash
quarto preview cssBaseAnna.qmd
```
les option --no-browser et --port ou --no-watch-inputs peuvent être ajoutées si nécessaire:

    --no-browser : pour ne pas ouvrir automatiquement le navigateur.
    --port <numéro_de_port> : pour spécifier un port différent (par
exemple, si le port par défaut 4200 est déjà utilisé).
    --no-watch-inputs : pour désactiver le rechargement automatique.
    

## Vérifier le fichier .qmd

Avant de générer le rendu, il est conseillé de vérifier le fichier :

```bash
quarto review <nom_du_fichier>.qmd
```

Exemple :
```bash
quarto review cssBaseAnna.qmd
```

## Générer le rendu d’un fichier .qmd

Pour générer le rendu (HTML, PDF, etc.) :

```bash
quarto render <nom_du_fichier>.qmd
```

Exemple :
```bash
quarto render cssBaseAnna.qmd
```

## Commandes supplémentaires

- Pour générer tous les fichiers `.qmd` du dossier :
  ```bash
  quarto render
  ```
- Pour obtenir de l’aide :
  ```bash
  quarto --help
  ```

## Résolution des problèmes

- Si la commande n’est pas reconnue, vérifiez que Quarto est bien installé et présent dans votre PATH.
- Pour plus d’informations, consultez la [documentation Quarto](https://quarto.org/docs/).
