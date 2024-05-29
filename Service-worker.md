Fichier concerné : 
* `internal/background.js`

***

Le service worker d'ItsBetter est littéralement le cœur de l'extension. C'est lui qui organise toutes les injections et met à jour les ressources.

### Qu'est-ce qu'un service worker ?

D'après la [documentation officielle](https://developer.chrome.com/docs/extensions/develop/concepts/service-workers) :
> An extension service worker is loaded when it is needed, and unloaded when it goes dormant. Once loaded, an extension service worker generally runs as long as it is actively receiving events, though it [can shut down](https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle#idle-shutdown). Like its web counterpart, an extension service worker cannot access the DOM, though you can use it if needed with [offscreen documents](https://developer.chrome.com/docs/extensions/reference/api/offscreen).  
> Extension service workers are more than network proxies (as web service workers are often described). In addition to the [standard service worker events](https://developer.mozilla.org/docs/Web/API/ServiceWorkerGlobalScope#events), they also respond to extension events such as navigating to a new page, clicking a notification, or closing a tab. They're also registered and updated differently from web service workers.

En résumé, un service worker est un script qui s'exécute lorsque des événements bien définis surviennent et applique une action en conséquence. Un service worker **ne s'exécute pas en continu** et **ne peut pas accéder directement à une page web**. Chrome fournit [différentes API](https://developer.chrome.com/docs/extensions/reference/api) pour écouter des événements ou faire des actions.

### Le service worker d'ItsBetter

#### Mise à jour des paramètres

À chaque mise à jour de l'extension, ou lors de son installation, le service worker crée de nouveaux [paramètres dans le navigateur](https://github.com/devmlb/itsbetter/wiki/Stockage-des-param%C3%A8tres#navigateur) et nettoie ceux devenus inutiles.  
  
Pour cela, il compare la liste locale des paramètres avec celle du fichier `available-mods.json`. Les nouveaux mods sont ainsi ajoutés aux paramètres stockés dans le navigateur et inversement, les mods stockés dans le navigateur qui ne sont plus référencés dans `available-mods.json` sont supprimés. Cela permet d'éviter d'éventuels conflits entre d'anciens mods abandonnés et des nouveaux qui porteraient le même id.  
  
> Note 1 : le paramètre indiquant si l'extension est activée ou non n'est jamais modifié.  
  
> Note 2 : si l'extension vient d'être mise à jour, le paramètre de mise à jour est modifié afin que le message de mise à jour soit affiché.

#### Injection des fichiers

ItsBetter injecte les fichiers de façon [programmatique](https://developer.chrome.com/docs/extensions/develop/concepts/content-scripts#programmatic) et non [statique](https://developer.chrome.com/docs/extensions/develop/concepts/content-scripts#static-declarative) afin de permettre à l'utilisateur de choisir les mods à activer.  
  
> Note 1 : cette façon de procéder implique que les fichiers de l'extension ne soient pas prioritaires sur ceux d'Itslearning, créant des problèmes pour remplacer les règles CSS par exemple.  
  
Itslearning fonctionne quasiment toujours de la même manière : la barre de navigation est chargée dans la frame principale et le contenu de la page est affiché au travers d'une ou plusieurs iframes.  
  
Le service worker doit donc être capable d'injecter des fichiers dans toutes les frames. Ainsi, à chaque fois qu'une URL contenant le terme "itslearning" est demandée, le service worker va effectuer les actions suivantes :
1. Obtention des paramètres stockés dans le navigateur et du contenu de `available-mods.json`
2. Pour chaque mod **activé**, vérification de la portée de l'injection (toutes les frames ou seulement la principale) et ajout à la liste des fichiers à injecter en conséquence
3. Injection des fichiers dans la page d'Itslearning selon la liste construite précédemment  
  
> Note 2 : le fichier `update-inject.js` permettant d'afficher un message après une mise à jour est automatiquement ajouté quand il y a besoin.