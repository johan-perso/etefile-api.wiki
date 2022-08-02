Certains éléments d'EteFile sont différents que ceux disponibles dans HiberFile. Puisqu'aucune documentation n'existe actuellement pour l'API d'EteFile, suivez celle d'[HiberFile](https://api.hiberfile.com/documentation/static/) et regarder cette page du wiki.

### En général

* Les messages d'erreurs sont bien différents que ceux donnés par l'API d'HiberFile


### Expiration des tokens de compte

Les tokens expirent automatiquement au bout de quelque temps, le fait de réobtenir un token régulièrement ou d'entrer les informations de connexion (adresse email + mot de passe) dans le body est à faire.

> Ce problème peut être rencontrer dans le fork du site, et j'suis pas un assez bon développeur Nuxt pour réussir à le résoudre :(


### POST /files/create

Les différences entre HiberFile et EteFile pour l'upload d'un fichier sont :

* Il est possible d'utiliser un champ "email" et "password" dans le body pour se connecter
* Le système pour tronquer des fichiers en plusieurs chunks n'a pas encore été développé.
* L'option "private" n'a pas été développé, et ne compte pas l'être (j'ai pas compris ça correspond à quoi)
* Vous ne pouvez pas utiliser de webhooks
* Le nom du fichier a une limite de 64 caractères


### Upload le fichier vers Firebase

Après avoir créé un fichier (POST /files/create), vous devrez l'upload vers les serveurs de Firebase en utilisant un lien donné dans le contenu de la requête.

* Comparé à HiberFile, vous devrez utiliser POST et non PUT lorsque vous envoyer le fichier à Firebase
* Quand vous envoyez le fichier, vous devrez aussi utiliser un header `Authorization` (la précédente requête le donne dans son body, celui-ci correspond également au token de votre compte).
* La date d'expiration du fichier est prise en compte dès la première requête (POST /files/create).
* Si vous prenez plus de 12 heures à envoyer le fichier à Firebase, et que la première requête (POST /files/create) a été faite, le fichier sera supprimé (si la date d'expiration est plus faible, il peut être supprimé avant les 12 heures)
* Firebase ne renvoie pas des erreurs très user-friendly (un peu trop de "Permission denied" par exemple)