Fichier concerné : 
* `background.js`

***

Le service worker d'ItsBetter est littéralement le cœur de l'extension. C'est lui qui organise toutes les injections et met à jour les ressources.

### Qu'est-ce qu'un service worker ?

D'après la [documentation officielle](https://developer.chrome.com/docs/extensions/develop/concepts/service-workers) :
> An extension service worker is loaded when it is needed, and unloaded when it goes dormant. Once loaded, an extension service worker generally runs as long as it is actively receiving events, though it [can shut down](https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle#idle-shutdown). Like its web counterpart, an extension service worker cannot access the DOM, though you can use it if needed with [offscreen documents](https://developer.chrome.com/docs/extensions/reference/api/offscreen).  
> Extension service workers are more than network proxies (as web service workers are often described). In addition to the [standard service worker events](https://developer.mozilla.org/docs/Web/API/ServiceWorkerGlobalScope#events), they also respond to extension events such as navigating to a new page, clicking a notification, or closing a tab. They're also registered and updated differently from web service workers.

En résumé, un service worker est un script qui s'exécute lorsque des événements bien définis surviennent et applique une action en conséquence. Un service worker **ne s'exécute pas en continu** et **ne peut pas accéder directement à une page web**. Chrome fournit [différentes API](https://developer.chrome.com/docs/extensions/reference/api) pour écouter des événements ou faire des actions.

### Le service worker d'ItsBetter

#### Mise à jour des paramètres

À chaque mise à jour de l'extension, ou lors de son installation, le service worker crée de nouveaux paramètres et nettoie ceux devenus inutiles.