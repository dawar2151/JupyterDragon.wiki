### # Ce que vous aurez besoin pour installer jupyter

Pour installer JupyterDragon il est nécessaire d'installer Anaconda qui contient qui est est la plate-forme de science des données Python la plus populaire au monde. Anaconda, Inc. continue à mener des projets open source comme Anaconda, NumPy et SciPy qui constituent la base de la science moderne des données. Le produit phare d'Anaconda, Anaconda Enterprise, permet aux entreprises de sécuriser, gouverner, étendre et étendre Anaconda pour fournir des informations exploitables qui stimulent les entreprises et les industries.

Anaconda va vous installer tout les ressources pour pouvoir lancer jupyter via la commande : **jupyter notebook**

![Jupyter](http://198.211.110.122/project_screens/a.png)

### Installer JupyterDragon

1 - git clone 
2 - importer le module dans jupyter

`import notebook.nbextensions`
`notebook.nbextensions.install_nbextension('/Users/mac/Desktop/sageDragon/jupyter-dragon/jupyterdragon.js', user=True)`

3 - lire l'extension 

`%%javascript`
`Jupyter.utils.load_extensions('jupyterDragon')`

4 - utiliser le bouton jupyterDragon pour exciter vos cellules