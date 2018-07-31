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