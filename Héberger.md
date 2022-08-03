> Notez que ces instructions s'appliquent pour l'hébergement de l'API. Si vous souhaitez héberger le site d'HiberFile, un [fork a été créé](https://github.com/johan-perso/etefile-web) pour vous le permettre.

> Le terme "StickStorage" dans les captures d'écrans est incorrecte, j'avais juste pas envie de les refaire car flemme

#### Créer un nouveau projet Firebase

> Si vous souhaiter utiliser un projet déjà existant, vous pouvez ignorer cette partie.

1. Rendez-vous sur la [console Firebase](https://console.firebase.google.com/).
![Page d'accueil](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/stickstorage-illustrations%2Ffirebase%2Fhomepage.jpg?alt=media)

2. Cliquer sur "Ajouter un projet" et donner à votre projet le nom que vous souhaiter.
![Donner un nom au projet](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/stickstorage-illustrations%2Ffirebase%2Fcreate-project.png?alt=media)

3. Cliquer sur Continuer et patienter pendant que votre projet se créer.

#### Obtenir les informations d'identifications

1. Vous aurez maintenant besoin de configurer votre projet pour l'ajouter à une "application", celle-ci vous donnera accès aux informations d'identifications de votre projet.

2. Cliquer sur le logo `</>` pour configurer Firebase pour le web.
![Ajouter le SDK Firebase](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/stickstorage-illustrations%2Ffirebase%2FlandingSDK.png?alt=media)

3. Ajouter un nom à votre application et cliquer sur "Enregistrer l'application".
![Entrer un nom](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/stickstorage-illustrations%2Ffirebase%2FinitSDK.png?alt=media)

4. Noter les informations d'identification commençant par "apiKey: ", "authDomain: ", "databaseURL: ", "projectId: " et "storageBucket: ", vous en aurez besoin plus tard
![Récupérer les informations](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/stickstorage-illustrations%2Ffirebase%2FcopyCredentials.jpg?alt=media)

#### Créé des comptes

1. Allez sur la page "Authentication" depuis le menu déroulant à gauche puis cliquer sur "Configurer un mode de connexion"
![Allez sur la page](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/etefileapi-illustrations%2Fconfigure.jpg?alt=media)

2. Cliquer sur "Adresse e-mail/Mot de passe" puis cocher la première option et enregistrer
![Cliquez](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/etefileapi-illustrations%2Femailpass.jpg?alt=media)
![Cocher](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/etefileapi-illustrations%2Fcocheoption.jpg?alt=media)

3. Revenez dans l'onglet "Users" de la page "Authentication" et cliquer sur "Ajouter un utilisateur", rentrez un email de votre choix (celle-ci n'a pas besoin d'exister) et un mot de passe (retenez les bien).
![Ajouter un utilisateur](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/etefileapi-illustrations%2FaddUser.jpg?alt=media)

4. Une fois l'utilisateur ajouté, recliquer sur le bouton "Ajouter un utilisateur" pour créer un compte administrateur (l'adresse mail doit être différente).
![Ajouter un admin](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/etefileapi-illustrations%2FaddAdmin.jpg?alt=media)

5. Vous aurez ensuite besoin de l'UID utilisateur du compte que vous venez de créer. Notez aussi cette information.
![Copier l'UID](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/etefileapi-illustrations%2FcopyAdminId.jpg?alt=media)

#### Modifier les règles Storage

Rendez-vous dans l'onglet "Storage" puis dans l'onglet "Rules", copier-coller le code suivant : 
```
rules_version = '2';
service firebase.storage {
	match /b/{bucket}/o {
		match /{allPaths=**} {
			// Autoriser la lecture dans n'importe quelle dossier
			allow read;

			// Autoriser l'écriture dans le dossier etefile
			match /etefile/{fileId} {
				// Mais l'autoriser uniquement si le fichier n'existait pas avant, et qu'il fait moins de 4000 MB
				// SAUF si on est admin et qu'on veut définir une valeur vide (suppression)
				allow write: if (resource.metadata.uploaded == 'false' && request.resource.size < 4000 * 1024 * 1024) || request.auth.uid == "<uid du compte administrateur, obtenu a la précédente partie>";
			}
		}
	}
}
```

*(le contenu de l'image n'est pas à jour)*

![Modifier les règles de sécurité](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/etefileapi-illustrations%2FdefineStorageRules.jpg?alt=media)

#### Modifier les règles Firestore Database

Rendez-vous dans l'onglet "Firestore Database" puis dans l'onglet "Rules", copier-coller le code suivant puis cliquer sur "Publier" : 
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth.uid == "<uid du compte administrateur, obtenu a la précédente partie>";
    }
  }
}
```

![Modifier les règles de sécurité](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/etefileapi-illustrations%2FdefineDatabaseRules.jpg?alt=media)

#### Régler les CORS

> Modifer les CORS permettra à n'importe quel site (y compris le votre) de pouvoir intégrer et accéder à vos fichiers en utilisant leur URL.

1. Dans la partie "Storage", copier le nom du bucket (la partie après `gs://`), vous en aurez besoin dans les prochaines étapes.
![Copier l'URL du "bucket"](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/stickstorage-illustrations%2Ffirebase%2FbucketURL.jpg?alt=media)

2. Rendez-vous sur la [console Google Cloud](https://console.cloud.google.com/home/dashboard?cloudshell=true).

3. Vous verrez un terminal dans la partie en bas de l'écran, cliquer sur le "+" et sélectionner votre projet Firebase dans la liste.
![Ouvrer un terminal](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/stickstorage-illustrations%2Ffirebase%2Fterminal.jpg?alt=media)

4. Dans la partie contenant le terminal, copier-coller la commande suivante : `echo  "[ { \"origin\": [\"*\"], \"method\": [\"GET\"], \"maxAgeSeconds\": 3600 } ]"  > cors.json`

5. Pour finir, utiliser la commande `gsutil cors set cors.json <l'url du bucket, trouvé dans la première étape>`

#### Configurer les variables d'environnements

> Pour terminer, vous aurez besoin de remplir certaines informations dans les variables d'environnements.

> [Sur Vercel](https://firebasestorage.googleapis.com/v0/b/storage-bf183.appspot.com/o/etefileapi-illustrations%2FvercelEnv.jpg?alt=media), allez dans les paramètres de votre projet puis cliquer sur "Environment Variables".

> Sinon, vous pouvez renommer le fichier [.env.example](https://github.com/johan-perso/etefile-api/blob/main/.env.example) en .env dans vos fichiers et le remplir.

Remplissez les variables `FIREBASE_API_KEY`, `FIREBASE_AUTH_DOMAIN`, `FIREBASE_DATABASE_URL`, `FIREBASE_ID_PROJECT`, `FIREBASE_STORAGE_BUCKET` par les informations d'identification de votre projet obtenu dans la 2ème étape.

Remplissez également `USER_EMAIL` et `USER_PASSWORD` par les informations du compte utilisateur créé dans la 3ème étape. Les informations sur le compte administrateur (obtenus à la même étape) peuvent être remplis via les variables `ADMIN_EMAIL` et `ADMIN_PASSWORD`.

Si vous souhaitez rendre votre instance de l'API privée (avec une connexion par les informations du compte utilisateur) vous pouvez définir la variable `ETEFILE_CONNECTION_REQUIRED_TO_UPLOAD` avec la valeur `true`.