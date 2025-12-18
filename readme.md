# Créer un serveur Node
## Télécharger Node
Pour pouvoir créer un projet node et utiliser le gestionnaire de package npm il faudra [télécharger NodeJs](https://nodejs.org/en) (prendre la version LTS)

## Créer un dossier
Nous allons devoir initialiser un dossier comme étant notre projet Node.

## Initialiser le projet
Pour initialiser notre projet comme étant un projet Node, il faudra taper dans la console (Ctrl + J dans VSC) :
```cmd
npm init
```
Vous seront demandées les informations suivantes pour créer le projet :
> **package name** : nom du projet (par défaut nom du dossier)

> **version** : version du projet (par défaut 1.0.0)

> **description** : description rapide du projet (par défaut vide)

> **entry point** : définit le nom du fichier qui sera le point d'entrée du serveur (par défaut index.js) (je préfère app.js)

> **test command** : la commande pour lancer le testing (par défaut vide)

> **git repository** : mettre le lien du repository distant si on le connait déjà (par défaut vide)

> **keywords** : mot clefs relatifs à votre projet (par défaut vide)

> **author** : auteur du projet (par défaut vide)

> **license** : type de license du projet (par défaut ISC)

📃 Un fichier **package.json** est ensuite créé. C'est ce fichier qui définit tout le **setup** de votre projet. Dedans il y aura plus tard également toutes les **dépendances** du projet (toutes les librairies/modules dont le projet à besoin pour fonctionner)

<hr>

Nous devrons ensuite : 
* Créer le fichier **main** (si vous avez laissé index.js, vous devrez créer un fichier du même nom, si vous avez mis **app.js**, pareil)
* Rajouter une ligne dans les scripts (dans le package.json) pour pouvoir lancer notre projet.
    ```json
    "scripts": {
        /* autres commandes */
        "start" : "node app.js"
    }
    ```

<hr>

Pour initialiser git dans le projet et le mettre sur gitlab(github) : 

* Quand on fait un projet Node, il va être super important de ne jamais mettre certains fichiers/dossiers sur git. Nous avons donc besoin d'un fichier gitignore.
    > Option 1 : Le faire à la main (mais vous devez penser à tous les fichiers à ignorer)

    > Option 2 : Installer une **extension** qui permet de créer des fichiers .gitignore en fonction du projet qui s'appelle [gitignore - Code Zombie](https://marketplace.visualstudio.com/items?itemName=codezombiech.gitignore). Tapez soit [Ctrl] + [Maj] + [P] soit [F1] et un menu apparait en haut de VSC, tapez gitignore dedans et une option **Add gitignore** apparait. Vous recherchez **Node** et vous cliquez dessus. Votre fichier .gitignore est apparu.

* initialiser le projet comme étant un repository git local 
```cmd
git init
```

* ensuite faire comme d'habitude (lien vers repository distant, add, commit, push)

## Lancer le projet
Il faudra taper dans la console :
```cmd
npm start
```
qui ira exécuter la commande qui se trouve dans les scripts sur package.json qui s'appelle start.

## Créer un serveur Node :