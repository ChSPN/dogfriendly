<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/bandeau-fixe.svg" />
  <img width="100%" alt="DogFriendly, des lieux où les chiens sont les bienvenus" src="docs/images/bandeau.svg" />
</picture>

Où manger, où dormir, que faire quand on voyage avec son chien ? Je me suis souvent posé la question avec le mien, et c'est ce qui m'a donné l'idée de **DogFriendly** : un site qui réunit les bonnes adresses sur une même carte, du restaurant à l'hôtel, en passant par les activités et les services.

Je l'ai conçu et développé seule en 2024, pour le titre **Développeur Web et Web Mobile** (RNCP niveau 5, bac +2). Il n'est plus en ligne aujourd'hui.

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## Le site en images

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/fiche.jpg" />
  <img width="100%" alt="Démonstration : choisir les restaurants, déplacer la carte, ouvrir la fiche de l'un d'eux" src="docs/images/demo.webp" />
</picture>

<table>
  <tr>
    <td width="72%"><img alt="La fiche d'un restaurant à côté de la liste des résultats et de la carte" src="docs/images/fiche.jpg" /></td>
    <td width="28%"><img alt="La recherche sur un téléphone" src="docs/images/telephone.jpg" /></td>
  </tr>
</table>

<sub>Démonstration et captures faites avec des lieux d'exemple. Fond de carte © les contributeurs d'OpenStreetMap.</sub>

## Ce qu'on peut faire

- **Chercher sur une carte** autour de soi, d'une ville ou d'une adresse
- **Filtrer** par catégorie, par équipement et par note
- **Consulter une fiche** : photos, équipements, adresse, horaires et avis
- **Se connecter** avec Google, Microsoft ou Facebook
- **Garder ses lieux préférés** dans des listes et **donner son avis**
- **Gérer le contenu** depuis un espace réservé aux administrateurs

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## Technologies

| Partie | Outils |
|---|---|
| Site | Blazor WebAssembly avec prérendu côté serveur, Bootstrap, Leaflet |
| API | ASP.NET Core (.NET 8), MediatR, Swagger |
| Données | PostgreSQL, Entity Framework Core |
| Connexion | Firebase Authentication |
| Photos | Cloudflare R2 |
| Tests | MSTest, Moq |
| Livraison | Docker, GitHub Actions |

## Organisation du code

| Projet | Rôle |
|---|---|
| `DogFriendly.Web.Client` | Les pages et les composants du site |
| `DogFriendly.Web` | L'hébergement du site et le prérendu des pages |
| `DogFriendly.Admin` | L'espace d'administration |
| `DogFriendly.API` | Les points d'accès utilisés par le site |
| `DogFriendly.Application` | Le traitement des demandes : recherches, avis, favoris, comptes |
| `DogFriendly.Domain` | Les entités, les modèles et les contrats partagés |
| `DogFriendly.Infrastructure` | La base de données et le stockage des photos |
| `DogFriendly.Tests` | Les tests unitaires |

## Lancer les tests

Il faut le [SDK .NET 8](https://dotnet.microsoft.com/download/dotnet/8.0) ou une version plus récente, avec le runtime .NET 8.

```bash
dotnet test src/DogFriendly.Tests
```

Pour lancer le site complet, il faut une base PostgreSQL pour les données, un projet Firebase pour la connexion et un espace Cloudflare R2 pour les photos. Tout est expliqué dans le [guide technique](docs/guide-technique.md).

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## En savoir plus

- [L'article sur la création du projet](https://medium.com/@8766_21533/creating-dog-friendly-my-journey-to-building-a-web-application-for-dog-lovers-6d034f024939) (en anglais)
- [Mon profil GitHub](https://github.com/ChSPN)
- [Mon profil LinkedIn](https://www.linkedin.com/in/charlene-scomparin/)

Projet sous licence [Apache 2.0](LICENSE).
