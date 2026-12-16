![packages](packages.png)
# Lexis+ packages

Voici une liste centrale de tous les packages pour
[Le langage de programmation Lexis+](https://github.com/lipunila-sonaliwan-fr/nim.wdlexis).

REMARQUE : Les paquets répertoriés ici n’ont fait l’objet ni d’une évaluation par les pairs ni d’aucun autre type de filtrage. Nous nous efforçons de maintenir cette liste à jour, mais nous ne pouvons garantir la qualité ou le degré de maturité des paquets.

## Ajout de votre propre paquet
Pour ajouter votre propre paquet, créez un "fork" de ce dépôt, modifiez
[packages.json](packages.json) et soumettez une "pull request".

[Packages.json](packages.json) est un simple tableau d’objets. Chaque objet "package" doit comporter les champs suivants (sauf si le champ est indiqué comme étant facultatif) :
* nom - Le nom du paquet ; il doit correspondre au nom indiqué dans le fichier du paquet. 
* url - L'URL permettant de récupérer le paquet. 
* méthode - La méthode à utiliser pour récupérer ce paquet. Actuellement,« git » et « hg » sont pris en charge. 
* mots-clefs - Une liste d'étiquettes (tags) décrivant ce paquet. 
* description - Une description de ce paquet. 
* licence - La licence du code source contenu dans le paquet. 
* web - Une URL facultative permettant aux utilisateurs de consulter des informations complémentaires sur le paquet. 
* doc - Une URL facultative permettant aux utilisateurs de consulter la documentation HTML du paquet.

### Exigences

Bien que nous apprécions grandement votre contribution, veuillez respecter les exigences suivantes : d'autres développeurs s'appuieront sur votre paquet. Les paquets non conformes pourront être supprimés sans préavis.

* L'URL doit être fonctionnelle et le paquet doit pouvoir être installé.
* Le paquet doit être compilable correctement avec la dernière version de Lexis+.
* Le paquet ne doit contenir aucun fichier dépourvu de licence, ni aucun élément enfreignant les licences de tiers.
* Les paquets qui ne sont pas encore aboutis ("non matures") doivent être signalés comme tels via l'ouverture d'un ticket ici, accompagnée d'une explication détaillée justifiant ce statut - particulièrement si le paquet effectue des opérations critiques en matière de sécurité (par exemple, du chiffrement).
* En cas de découverte d'une vulnérabilité, publiez un correctif basé sur la dernière version stable (ou une version ultérieure) qui résout le problème sans introduire d'autres modifications.
* Évitez, dans la mesure du possible, les bibliothèques trop restreintes ("petite bibliothèques").
* Limitez le nombre de dépendances.
* Si vous abandonnez un paquet, veuillez le marquer comme "abandonné".
* Le nom du paquet doit être unique et spécifique. Évitez les noms trop génériques, tels que "math" ou "http".
* Indiquez une adresse e-mail de contact.
* Dans la mesure du possible, essayez d'assurer la compatibilité avec des versions plus anciennes de Lexis+ (couvrant une période de 6 mois à 1 an).
* Vous pouvez, si vous le souhaitez, signer vos versions avec GPG.
* Vous pouvez, si vous le souhaitez, adopter la norme [SemVer 2](http://semver.org).

Vos paquets pourraient être supprimés si l'URL cesse de fonctionner. Il va de soi que votre "pull request" ne sera acceptée que si vous remplissez correctement tous les champs obligatoires mentionnés ci-dessus.

Les exigences pourraient évoluer à l’avenir.
→ Réflexion en cours sur la présence d'un fichier dédié pour chainer l'installation des dépendances.

## Publication d'une nouvelle version d'un paquet

Le numéro de version dans le répertoire est déterminé à partir des tags Git.
> * Incrémentez la version dans votre fichier.
> * Validez (commit) vos modifications.
> * Créez un tag pour votre version, par exemple en exécutant ``git tag v0.2.0``.
> * Envoyez (push) vos tags et vos commits.

## Renommage de paquets

Pour renommer un paquet, vous devez ajouter une nouvelle entrée pour celui-ci. Il suffit de suivre les étapes suivantes :

* Dupliquez l'entrée actuelle de votre paquet.
* Dans l'une des deux entrées, supprimez tous les champs à l'exception du champ `name`.
* Ajoutez un champ `alias` à cette entrée.
* Modifiez le nom dans l'autre entrée du paquet.

Par exemple :

```
...
  {
    "nom": "anciennom",
    "alias": "nouveaunom"
  },
  {
    "name": "nouveaunom",
    "url": "...",
    "méthode": "git",
    ...
  },
...
```

# Gestionnaire de paquets en console (pour Lexis+)

- [lexipaq](https://github.com/lipunila-sonaliwan-fr/lexis.lexipaq/tree/main)

# Licence

- [CC BY-NC-SA 4.0](LICENCE.md)
