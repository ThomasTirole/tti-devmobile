# J2 – Conception

**Jalon avec marge : mercredi 16 décembre.**

La conception définit à quoi ressemble votre application, comment on s'y déplace et comment ses données sont organisées. On avance par étapes : d'abord la structure des écrans, ensuite le style.

## Livrables

### Wireframes

Des esquisses simples de **tous les écrans**, réalisées sur Figma : disposition, zones de contenu, boutons principaux. Ajoutez un **schéma de navigation** qui montre comment on passe d'un écran à l'autre.

### Charte graphique

Basez-vous sur les [composants Ionic](https://ionicframework.com/docs/components), puisque vous les utiliserez dans l'app.

- Les couleurs : une principale, éventuellement une secondaire, les couleurs de succès et d'erreur, les fonds et les textes.
- La typographie : une famille principale et la hiérarchie des titres et du texte.
- Le style des boutons, des champs de saisie et des cartes.
- Les arrondis, les espacements, avec ou sans ombres.
- Un logo.

### Maquettes

Les **3 à 5 écrans principaux** en version finale, avec la charte appliquée. Un prototype cliquable n'est pas obligatoire.

### Modèle de données

La structure de votre base Supabase :

- les tables, leurs colonnes et leurs types ;
- les relations entre les tables ;
- qui peut lire et modifier quoi (ce sera la base de vos règles RLS).

Vous utilisez l'outil que vous voulez pour le schéma des tables, tant que tout est clairement décrit et représenté.

::: tip
Le modèle évoluera pendant le développement, c'est normal. Il doit simplement vous donner une base solide pour démarrer en janvier.
:::

## Comment s'y prendre

### Wireframes et maquettes sur Figma

Vous réalisez les wireframes et les maquettes sur **[Figma](https://www.figma.com)**. Le compte gratuit suffit, et vous pouvez travailler à deux sur le même fichier.

- **Wireframe** : la structure d'un écran, en gris, sans couleurs ni images. On y place les zones, les listes et les boutons.
- **Maquette** : le même écran en version finale, avec vos couleurs, votre typographie et vos composants.

Commencez par les wireframes de tous les écrans, reliez-les avec des flèches pour montrer la navigation, puis maquettez les écrans principaux. Utilisez un cadre (frame) aux dimensions d'un téléphone, par exemple iPhone 16 ou Android Compact.

Partagez le lien du fichier Figma avec le formateur.

### Partir des composants Ionic

Avant de dessiner un écran, regardez dans la [documentation des composants Ionic](https://ionicframework.com/docs/components) ce qui existe déjà : listes, cartes, onglets, boutons, champs, modales, barres d'outils… Chaque page de la documentation montre le rendu et le code.

Ne réinventez pas la roue : vos maquettes doivent utiliser ces composants tels quels. Commencez simple, avec le style de base d'Ionic. Une fois l'app fonctionnelle, vous pourrez retravailler le thème et le CSS pour lui donner plus de personnalité.

### Charte graphique et thème Ionic

Vos couleurs serviront directement dans l'app : Ionic définit le thème avec des variables `primary`, `secondary`, `success`, `danger`, etc. Le **[générateur de couleurs Ionic](https://ionicframework.com/docs/theming/color-generator)** vous donne le code à copier dans votre projet.

### Droits d'accès

Pour chaque table, décrivez en phrases simples qui peut lire, ajouter, modifier et supprimer. Par exemple :

| Table | Lire | Ajouter | Modifier | Supprimer |
| --- | --- | --- | --- | --- |
| `profiles` | Les joueurs connectés | Le joueur, pour lui-même, à l'inscription | Le joueur, son propre profil | Personne |
| `scores` | Tout le monde | Le joueur, pour lui-même | Personne | Personne |

Ces phrases deviendront vos règles RLS en janvier. Le principe est expliqué dans le chapitre [Persistance cloud (BaaS)](../../module/concevoir-concept-solution/persistance-cloud-baas.md), vu en module le 15.01.

## Critères minimaux

- Les wireframes et les maquettes sont réalisés sur Figma, et le lien est partagé.
- Chaque écran a son wireframe, et la navigation est représentée.
- La charte couvre les couleurs, la typographie et les composants, avec un logo.
- Au moins 3 écrans principaux sont maquettés avec la charte.
- Le modèle de données couvre les stories indispensables et décrit les droits d'accès de chaque table.

## Après le J2 : mise en place

Du jeudi 17 au mardi 22 décembre, en parallèle de la préparation du [pitch](pitch.md) :

- créer le **repo GitHub** `2627-devmobile-<nom-de-l-app>` et le partager avec le formateur ;
- créer le **tableau Kanban** (GitHub Projects), lié au repo, et y reporter le backlog ;
- créer le **projet Supabase**, sans rien dedans pour l'instant : l'un de vous crée l'organisation `2627-devmobile-<nom-de-l-app>` et, dedans, un projet qui porte le nom de l'app. Il ajoute l'autre membre comme administrateur, puis le formateur (thomas.tirole@ik.me) avec le rôle Developer.

Par exemple, pour une app « Pointe vers Paris » : repo et organisation Supabase `2627-devmobile-pointe-vers-paris`, projet Supabase `pointe-vers-paris`.

Ne commencez pas encore à développer : le code commence à la reprise, le 11.01, avec l'app de départ du J3.
