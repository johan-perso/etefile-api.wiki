> page encore en dev ptdr

Certains éléments d'EteFile sont différents que ceux disponibles dans HiberFile. Puisqu'aucune documentation n'existe actuellement pour l'API d'EteFile, suivez celle d'[HiberFile](https://api.hiberfile.com/documentation/static/) et regarder cette page du wiki.

### Expiration des tokens de compte

Les tokens expirent automatiquement au bout de quelque temps, le fait de réobtenir un token régulièrement ou d'entrer les informations de connexion (adresse email + mot de passe) dans le body est à faire.

> Ce problème peut être rencontrer dans le fork du site, et j'suis pas un assez bon développeur Nuxt pour réussir à le résoudre :(


### POST /files/create

Les différences entre HiberFile et EteFile pour l'upload d'un fichier sont :

* Il est possible d'utiliser un champ "email" et "password" dans le body pour se connecter
* Le système pour tronquer des fichiers en plusieurs chunks n'a pas encore été développé.
* L'option "private" n'a pas été développé, et ne compte pas l'être (j'ai pas compris ça correspond à quoi)
* Vous ne pouvez pas utiliser de webhooks
* Le nom du fichier entré ne correspondra pas exactement à celui que vous souhaitez (un identifiant sera rajouté au début)
* Le nom du fichier a une limite de 64 caractères (ne prend pas en compte l'identifiant rajouté au début)

### Upload le fichier vers Firebase

Après avoir créé un fichier (POST /files/create), vous devrez l'upload vers les serveurs de Firebase en utilisant un lien donné dans le contenu de la requête.

* Comparé à HiberFile, vous devrez utiliser POST et non PUT lorsque vous envoyer le fichier à Firebase
* Quand vous envoyez le fichier, vous devrez aussi utiliser un header `Authorization` (la précédente requête le donne dans son body, celui-ci correspont également au token de votre compte).
* Vous pouvez modifier le nom du fichier dans les paramètres de la requête (impossible de trouver comment bloquer ça)
* temps pas infini pour upload (fonction pour supprimer les fichiers)
* pas giga friendly, si les règles de sécurité correspondent pas y'a une erreur "permission denied"

pouvoir mettre le nom de fichiers qu'on veut dans la requête vers firebase