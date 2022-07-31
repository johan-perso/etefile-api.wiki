## Liste des variables d'environnements

Certaines variables d'environnements peuvent être définis pour utiliser EteFile, voici la liste :

#### Authentification Firebase

* `FIREBASE_API_KEY`
* `FIREBASE_AUTH_DOMAIN`
* `FIREBASE_DATABASE_URL`
* `FIREBASE_ID_PROJECT`
* `FIREBASE_STORAGE_BUCKET`

Ces valeurs doivent être remplies pour qu'EteFile sache quels sont les informations sur votre projet Firebase.

Pour comprendre comment les définir, lisez la page du [wiki](https://github.com/johan-perso/etefile-api/wiki/H%C3%A9berger) pour héberger EteFile vous-même.

#### Compte utilisateur

* `USER_EMAIL`
* `USER_PASSWORD`

Les informations sur l'utilisateur autorisé à uploader des fichiers vers Firebase. Vous pouvez donner ces identifiants sans risque. Si la variable `ETEFILE_CONNECTION_REQUIRED_TO_UPLOAD` est défini sur false, ces informations seront également utilisées.

#### Compte administrateur

* `ADMIN_EMAIL`
* `ADMIN_PASSWORD`

Les informations sur l'utilisateur autorisé à modifier la base de données et supprimer des fichiers dans Storage. Ces clés ne doivent être utilisées nulle part ailleurs que dans ce fichier.

#### Personnalisation

* `ETEFILE_CODE_LENGTH` | Taille des codes générés | Défaut : `6`
* `ETEFILE_CODE_CHARLIST` | Liste des caractères utilisés pour la génération d'un code | Défaut : `ABCDEFGHJKLMoprstuvxyz012345679`
* `ETEFILE_CONNECTION_REQUIRED_TO_UPLOAD` | Une connexion est requise pour upload des fichiers ? | Défaut : `true`
* `ETEFILE_PORT` | Port utilisé pour le serveur web, certains hébergeurs (exemple, vercel) l'ignore | Défaut : `3000`
* `ETEFILE_MAX_REQUESTS_BEFORE_RATE_LIMIT` | Nombre de requêtes maximum en une minute avant de bloquer l'IP | Défaut : `150`