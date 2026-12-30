# Guide technique

[← Retour à la présentation](../README.md)

## Configuration

Les réglages se trouvent dans le fichier `appsettings.json` de chaque projet. Les valeurs secrètes ne doivent jamais être enregistrées dans le dépôt : en local, utilisez les secrets utilisateur de .NET.

```bash
dotnet user-secrets set "ConnectionStrings:DogFriendlyContext" "<chaîne de connexion>" --project src/DogFriendly.API
```

| Réglage | API | Web | Admin |
|---|:---:|:---:|:---:|
| `ConnectionStrings:DogFriendlyContext` | ✓ | | ✓ |
| `Firebase` | ✓ | ✓ | ✓ |
| `FileStorage` | ✓ | | ✓ |
| `ApiUrl` et `PhotoUrl` | | ✓ | |

### Firebase

Firebase gère la connexion des utilisateurs. Dans la [console Firebase](https://console.firebase.google.com/), ouvrez les paramètres du projet, puis copiez ces valeurs :

```json
"Firebase": {
  "ApiKey": "VOTRE_API_KEY",
  "AuthDomain": "VOTRE_AUTH_DOMAIN",
  "ProjectId": "VOTRE_PROJECT_ID",
  "AppId": "VOTRE_APP_ID"
}
```

Le projet `DogFriendly.Admin` a aussi besoin des informations d'un compte de service Firebase (`project_id`, `private_key`, `client_email`, etc.).

### Stockage des photos (Cloudflare R2)

La section `FileStorage` configure l'accès à Cloudflare R2, avec le SDK AWS S3.

| Réglage | Rôle |
|---|---|
| `AccountId` | Identifiant du compte Cloudflare |
| `AccessKey` | Clé d'accès |
| `SecretKey` | Clé secrète associée |
| `BucketName` | Nom de l'espace de stockage |
| `DomainUri` | Adresse de base du stockage |
| `UsersUri` | Emplacement des photos de profil |
| `PlacesUri` | Emplacement des photos des lieux |
| `NewsUri` | Emplacement des fichiers des actualités |
| `AmenitiesUri` | Emplacement des fichiers des équipements |

## Base de données

La base est mise à jour automatiquement au démarrage de l'API.

Pour ajouter une migration, dans la console du gestionnaire de package de Visual Studio :

```powershell
Add-Migration <Nom> -Project DogFriendly.Infrastructure -StartupProject DogFriendly.API
```

Pour l'appliquer sans démarrer l'API :

```powershell
Update-Database -Project DogFriendly.Infrastructure -StartupProject DogFriendly.API
```

## Docker

Les commandes se lancent à la racine du dépôt. Les réglages se passent au conteneur par des variables d'environnement, par exemple `-e ApiUrl=<adresse>`.

| Projet | Construire l'image | Lancer le conteneur |
|---|---|---|
| Site | `docker build -f Front.Dockerfile -t dogfriendly-client .` | `docker run -d -p 8080:8080 dogfriendly-client` |
| API | `docker build -f Back.Dockerfile -t dogfriendly-api .` | `docker run -d -p 8181:8181 dogfriendly-api` |
| Administration | `docker build -f Admin.Dockerfile -t dogfriendly-admin .` | `docker run -d -p 8282:8282 dogfriendly-admin` |

## Intégration et déploiement

Le projet suit GitFlow : une branche par fonctionnalité, puis une pull request vers `develop` ou `main`. À chaque pull request, GitHub Actions construit les trois images Docker.

Le projet peut être déployé sur [Sliplane](https://sliplane.io) :

1. Créez un projet et connectez le dépôt GitHub.
2. Créez un déploiement pour chaque partie, avec son fichier : `Front.Dockerfile`, `Back.Dockerfile` ou `Admin.Dockerfile`.
3. Activez la construction automatique pour redéployer à chaque envoi de code sur la branche choisie.
