# J2 – Conception

**Validation : mercredi 16 décembre.**

La conception donne à votre application son **apparence**, son **parcours** et sa **structure de données**. On avance par niveaux : d'abord le squelette, ensuite le style.

## Livrables

### 1. Wireframes

Esquisses basse fidélité de **tous les écrans** : disposition, zones de contenu, boutons principaux. Ajoutez le **schéma de navigation** entre les écrans.

### 2. Charte graphique légère

Basez-vous sur les [composants Ionic](https://ionicframework.com/docs/components) : vous les utiliserez de toute façon dans l'app.

- **Couleurs** : 1 couleur principale, 1 secondaire éventuellement, les couleurs d'accent (succès, erreur), fonds et textes.
- **Typographie** : 1 famille principale, la hiérarchie des titres et du texte.
- **Composants** : style des boutons, champs de saisie, cartes.
- **Règles** : arrondis, espacements (échelle de 4 ou 8 px), ombres ou non.
- **Un logo.**

### 3. Maquettes

Version visuelle des **3 à 5 écrans clés**, avec la charte appliquée. Le prototype cliquable est facultatif.

### 4. Modèle de données

Un seul livrable pour votre base Supabase :

- les **tables**, leurs colonnes et leurs types ;
- les **relations** entre les tables ;
- **qui a le droit de lire et d'écrire quoi** : c'est la base de vos règles RLS.

Outil au choix : Looping, draw.io, ou directement l'éditeur de schéma de Supabase.

::: tip Pas besoin de tout prévoir
Le modèle de données évoluera pendant le développement. L'important est d'avoir une base cohérente pour démarrer en janvier.
:::

## Critères minimaux

- Tous les écrans ont un wireframe, et la navigation est schématisée.
- La charte couvre couleurs, typographie et composants, avec un logo.
- Au moins 3 écrans clés sont maquettés avec la charte appliquée.
- Le modèle de données couvre toutes les stories indispensables, avec les droits d'accès.

## Après le J2 : mise en place

Du jeudi 17 au mardi 22 décembre, en parallèle de la préparation du [pitch](pitch.md) :

- Créer le **repo GitHub** et le partager avec le formateur.
- Créer le **tableau Kanban** (GitHub Projects) et y saisir le backlog.
- Créer le **projet Supabase**.
