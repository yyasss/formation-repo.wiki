## Home

***

### Formation Angular du 30/07/2018 :
 
### Programme : 

- Architecture
- Components
- Modules
- Test unitaires
- Services
- Observable

Pour rafraîchir un tableau éviter la librairie angular material, utiliser plutôt ng-bootstrap,   


### Génération de documentation automatique : 

http://compodoc.app

Ensuite télécharger via npm.

### Tests unitaire : 

ng test 

### Création de constantes : 

export const COLLECTION: Item[] = [
  {
    id: 'ssdpks',
    name: 'Yassine',
    reference: '1234',
    deliveryDate: 'iso',
    state: State.ALIVRER
  },
  {
    id: 'ssdpks',
    name: 'Yuzhu',
    reference: '1234',
    deliveryDate: 'iso',
    state: State.ENCOURS
  },
  {
    id: 'ssdpks',
    name: 'Dominique',
    reference: '1234',
    deliveryDate: 'iso',
    state: State.LIVREE
  }
];

### configuration tslint: 

Codelizer.js

### Règles : 

- On peut déclarer des variable en private cependant si on veut l'utiliser dans son template toujours en public
- Création de constantes : enums
- utiliser un selector à l'extérieur de son module (dans tous les autres) le mettre dans exports: [headerComponent]
- afterviewInit si on veut modifier le DOM, car il faut charger avant la vue, elle est chargé après onInit et onChanges
- Créer des interfaces pour simuler les entites.
- pour utiliser des raccourci html avec "emmet"
- rem 1.5 la taille du navigateur, efficace pour les margin padding, pour avoir quelque chose de repsonsive
- De préférence mettre tout dans le styles.css si connaissance en css limité.
- initialiser les margin (left, right, top) des block  (ex: card) à 1rem. puis mettre le tout dans un container.

### Bonnes pratiques CSS : 

- poids des selector : 
     - selector simple = ex: h1{}
     - selector de classe = .class
     - selector d'attribut = [src]
     - pseudo selector = ex: :hover
     - selector d'id = #id

Plus on cible plus le poids est important. selector de classe > selector simple.La bonne pratique consiste à encapsuler 
dans d'autres blocks ex: body>header

Header est encapsuler dans body.

Au lieu de #id il vaut mieux utiliser [id="id"] qui est moins lourd.


### Interface onChange : 

- Déclenchée par : events, Observables, @Input()
  - Performance : 17 ms
Plus l'application grossit plus elle met du temps.
A VOIR.

### Routing : 

- data: {}  permet de modifier les metadata des pages html, comme le title etc...
- enableTracing permet de tracer chaque events (une route produit des events pour vérifier les guard, resolver etc..) pour permettre de voir si une erreur c'est produite dans la console comme un token recuperer au mauvais moment.
- routerLinkActive permet de rendre active (en surbrillance) l'url sur laquelle on se trouve dans le header par exemple.
- pour créer un systeme de routing à l'interieur d'un path on utilise "children" te mettre les path etc..
Ensuite il faudra réutiliser la balise <router-outlet> dans le composant parent.
- Pour chaque component il préférable d'avoir un module.routing afin d'alleger le app.routing.
Il faut utiliser cette fois ci RouterModule.forchild(appRoutes) et de l'importer dans le module correspondant.
-  LazyLoading : on utilise pour cela loadChildren.

### Observables : 

2 types : chaud ou froid
Voir : reactivex pour plus d'infos.


### Astuce html : 

$event.stopPropagation permet de stopper si on a deux boutons superposés pour interrompre le bouillonnement. 


### Base de donnée Firebase : 
sur le site de firebase créer un nouveau projet.
faire un npm install -g firebase-tools, puis :
- firebase login, faire un build --prod, puis : 
- firebase init (choisir "hosting" avec espace)

répondre aux questions. directory dist/nomApplication
Il créera deux fichier firebase.json et firebasc, si une erreur est survenu au questionnaire suprimmer juste ces deux fichier et recommencer le firebase init
Ensuite créer une base de donnée dans firebase (database)
télécharger angularfire2


### Observable 02 : 

Si on utilise un Observable il faut souscrire et unsubscribe dans le (ngOndestroy).
Sinon on peut utiliser le pipe | async et envoyer directement l'observable sans y souscrire.
Il est conseillé d'utiliser le plus souvent le BehaviourSubject.