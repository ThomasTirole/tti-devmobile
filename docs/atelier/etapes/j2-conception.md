# J2 – Conception

**Jalon avec marge : mercredi 16 décembre.**

La conception définit à quoi ressemble votre application, comment on s'y déplace et comment ses données sont organisées. On avance par étapes : d'abord la structure des écrans, ensuite le style.

## Livrables

### Wireframes

Des esquisses simples de **tous les écrans** : disposition, zones de contenu, boutons principaux. Ajoutez un **schéma de navigation** qui montre comment on passe d'un écran à l'autre.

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

Vous utilisez l'outil que vous voulez, tant que tout est clairement décrit et représenté.

::: tip
Le modèle évoluera pendant le développement, c'est normal. Il doit simplement vous donner une base solide pour démarrer en janvier.
:::

## Critères minimaux

- Chaque écran a son wireframe, et la navigation est représentée.
- La charte couvre les couleurs, la typographie et les composants, avec un logo.
- Au moins 3 écrans principaux sont maquettés avec la charte.
- Le modèle de données couvre les stories indispensables et précise les droits d'accès.

## Après le J2 : mise en place

Du jeudi 17 au mardi 22 décembre, en parallèle de la préparation du [pitch](pitch.md) :

- créer le **repo GitHub** et le partager avec le formateur ;
- créer le **tableau Kanban** (GitHub Projects) et y reporter le backlog ;
- créer le **projet Supabase**.
