Ceci décrit les étapes de base pour écrire une extension JavaScript pour le front-end de  Jupyter. Cela vous permet de personnaliser le comportement des différentes pages telles que le tableau de bord, le bloc-notes ou l'éditeur de texte.

**La structure d'une extension front-end**

Une extension front-end est un fichier JavaScript qui définit un module AMD qui expose au moins une fonction appelée load_ipython_extension, qui ne prend aucun argument. Nous n'entrerons pas dans les détails de la définition de chacun de ces termes, mais voici le code minimal requis pour une extension de travail:

`// file my_extension/main.js

define(function(){

    function load_ipython_extension(){
        console.info('this is my first extension');
    }

    return {
        load_ipython_extension: load_ipython_extension
    };
});`

Si vous êtes familier avec JavaScript, vous pouvez utiliser ce modèle pour demander n'importe quel module Jupyter et modifier sa configuration, ou faire quoi que ce soit d'autre dans le Javascript côté client. Votre extension sera chargée au bon moment lors de l'initialisation de la page de bloc-notes pour vous permettre de configurer un écouteur pour les différents événements que la page peut déclencher.

Vous pouvez accéder aux instances actuelles des différents composants du bloc-notes Jupyter sur la page, par opposition aux classes définies dans les modules. Les instances actuelles sont exposées par un module nommé base/ js/namespace. Si vous envisagez d'accéder aux instances de la page, vous devez utiliser ce module plutôt que d'accéder à la variable globale Jupyter, qui sera supprimée à l'avenir. L'exemple suivant montre comment accéder à l'instance actuelle du bloc-notes:
// file my_extension/main.js

`define([`
    `'base/js/namespace'`
`], function(`
    `Jupyter`
`) {`
    `function load_ipython_extension() {`
        `console.log(`
            `'This is the current notebook application instance:',`
            `Jupyter.notebook`
        `);`
    `}`

    `return {`
        `load_ipython_extension: load_ipython_extension`
    `};`
`});`

## Installation et activation d'extensions

Vous pouvez installer votre nbextension avec la commande:

`jupyter nbextension install path/to/my_extension/ [--user|--sys-prefix]`

Pour Plus de detail voir [jupyter-notebook-docs](http://jupyter-notebook.readthedocs.io/en/latest/index.html)