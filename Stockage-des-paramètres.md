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