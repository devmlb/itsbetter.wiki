Fichiers concernés : 
* `available-mods.json`
* `release.json`

***

ItsBetter utilise différents moyens pour stocker des informations.

### Navigateur

Chrome offre la possibilité aux extensions de disposer d'un "espace de stockage", qui est en fait un objet JS accessible par l'extension. ItsBetter stocke de cette façon les paramètres de l'extension :  
* l'état d'activation de l'extension : paire **unique** constituée de la clé `active-extension` associée à un booléen `true`/`false`
* l'état de mise à jour (indique si l'extension vient juste d'être mise à jour ; sert à afficher le message de mise à jour) : paire **unique** constituée de la clé `updated` associée à un booléen `true`/`false`
* la liste des mods : des paires formées de l'id du mod fourni dans `available-mods.json` et d'un booléen `true`/`false` qui correspond à l'état d'activation du mod par l'utilisateur

### Fichiers propres à l'extension

#### release.json

Ce fichier contient la liste des dernières modifications apportées à l'extension qui sont affichées dans le message de mise à jour. Ce fichier doit être complété avant la publication de chaque nouvelle mise à jour.

#### available-mods.json

Ce fichier est au coeur du fonctionnement de  l'extension. C'est ici que sont répertoriés les différents mods dans une liste.  
Un mod se présente sous la forme suivante :

```json 
{
    "id": "mod-float-perso-menu",
    "title": "Menu personnel flottant",
    "desc": "Transforme le menu personnel en menu flottant et unifie son apparence",
    "frame": "main",
    "default-state": true,
    "files": ["/mods/float-perso-menu.css"],
    "matches": ["https://*.itslearning.com/*"],
    "version": "v1.0",
    "hidden": false
}
```

- `id` : identifiant **unique** utilisé par le script de l'extension pour identifier votre mod
- `title` : titre de votre mod affiché dans le popup de l'extension
- `desc` : description de votre mod affichée dans le popup de l'extension
- `frame` : `main` pour que vos fichiers soient injectés dans la frame principale uniquement ou `all` pour qu'ils soient injectés dans toutes les frames (iframes)
- `default-state` : `true` pour que votre mod soit activé par défaut quand l'utilisateur installe l'extension ou la met à jour, ou au contraire `false`
- `files` : liste des chemins des fichiers CSS et/ou JS mélangés nécessaires pour faire fonctionner votre mod ; un chemin est de la forme `/mods/votre-fichier`  
*Note : le `/` initial n'est pas obligatoire*
- Facultatif *(non implémenté pour l'instant)* `matches` : la ou les URL pour lesquelles votre mod sera appliqué
- `version` : la version de votre mod affichée dans le popup de l'extension
- `hidden` : `true` pour que votre mod soit affiché dans le popup de l'extension, ou au contraire `false`