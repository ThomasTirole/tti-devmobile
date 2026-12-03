# J1 – Cadrage

**Jalon avec marge : mercredi 9 décembre.**

Le cadrage fixe ce que votre application doit faire, qui fait quoi et comment vous allez vous y prendre. Il remplace le cahier des charges complet : moins de texte, mais des choix clairs.

## Livrables

### 1. Fiche projet (2 pages maximum)

Elle reprend et met à jour la fiche de l'idée retenue au J0 :

- La situation de départ et le problème à résoudre
- Les objectifs de l'application
- Les utilisateurs visés
- Les contraintes (techniques, temps, appareils)

### 2. Backlog

La liste de toutes les fonctionnalités, écrites sous forme de **user stories** :

> En tant que *[type d'utilisateur]*, je veux *[action]* afin de *[bénéfice]*.

Vous classez chaque story dans un de ces trois niveaux :

| Niveau | Signification | Nombre |
| --- | --- | --- |
| Indispensable | Sans elles, l'app n'a pas de sens. C'est votre MVP. | 5 à 6 maximum |
| Souhaitable | À faire si le temps le permet | libre |
| Bonus | Pour aller plus loin | libre |

Pour chaque story indispensable, ajoutez :

- ses **critères d'acceptation** : ce qu'on doit pouvoir constater pour dire qu'elle est terminée ;
- sa **taille** : S (moins d'une journée), M (2 à 3 jours) ou L (environ une semaine).

::: details Exemple de story indispensable {open}
En tant qu'utilisateur, je veux photographier un objet et l'ajouter à ma collection afin de retrouver tous mes objets au même endroit.

Taille : M

Critères d'acceptation :
- L'appareil photo s'ouvre depuis le bouton « Ajouter ».
- La photo est enregistrée avec un nom et une date.
- L'objet apparaît tout de suite dans la liste.
:::

### 3. Répartition par fonctionnalités

Vous découpez le travail par fonctionnalités, pas par couches techniques. Pour chaque membre du binôme :

- ses stories ;
- ses écrans Ionic ;
- au moins un plugin natif ;
- sa part des données Supabase (tables, règles RLS, synchronisation).

Personne ne fait que de la base de données ou que de l'interface : vous faites tous les deux du mobile.

### 4. Planning des sprints

Placez les stories indispensables dans les sprints 1 à 3 (voir le [calendrier](../calendrier.md)), en tenant compte de leur taille et des jours réellement disponibles (vacances, jours sans atelier).

### 5. Étude des plugins

Pour chaque plugin Capacitor prévu, d'après sa documentation officielle :

- le paquet exact et la version compatible avec **Capacitor 8** ;
- les permissions demandées sur Android et sur iOS ;
- ce qui ne marche pas, ou pas de la même façon, dans le navigateur, sur Android et sur iPhone ;
- un exemple d'appel tiré de la documentation.

La page [Capteurs et plugins](../capteurs-plugins.md) vous donne les liens de départ.

### 6. Les 3 principaux risques

Les trois points qui pourraient le plus mettre votre projet en difficulté (technique, temps, organisation), avec pour chacun une parade.

## Critères minimaux

- La fiche projet tient en 2 pages et couvre les 4 points.
- Le backlog contient 5 à 6 stories indispensables, chacune avec ses critères d'acceptation et sa taille.
- Les stories indispensables utilisent les 2 plugins prévus, dont le capteur avancé.
- La répartition par fonctionnalités est faite, et chaque membre a au moins un plugin natif.
- Les stories indispensables sont placées dans les sprints.
- L'étude de chaque plugin est faite.
- Les 3 risques principaux sont identifiés, avec une parade.

Une fois le cadrage validé, vous passez à la [conception](j2-conception.md).
