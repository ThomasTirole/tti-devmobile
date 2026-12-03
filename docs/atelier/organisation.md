# Organisation du travail

## Disponibilités du formateur

| Jour | Présence | Pour vous |
| --- | --- | --- |
| Lundi | Absent | Travail en autonomie sur ce qui a été lancé la semaine précédente |
| Mardi | 07h30 – 11h00 | Questions, points rapides |
| Mercredi | Toute la journée | Validations, jalons, revues de sprint |
| Jeudi après-midi | Dans une autre salle, joignable | Questions si besoin, présentation finale le 25.03 |

::: tip
Ce qui doit être validé par le formateur se fait le mardi matin ou le mercredi. Préparez le lundi ce que vous voulez montrer le mardi.
:::

## Les jalons

Un jalon est un **délai à respecter**, avec un contenu minimum à présenter. Il y en a deux types.

| Type | Jalons | Règle |
| --- | --- | --- |
| **Fixes** | J0 Idées (03.12), Pitch (23.12), J4 MVP (10.03), Rendu final (25.03) | Date non négociable : tout le monde présente en même temps. |
| **Avec marge** | J1 Cadrage (09.12), J2 Conception (16.12), J3 App de départ (20.01), revues de sprint (03.02 et 24.02) | Un retard d'une demi-journée à une journée est toléré si vous prévenez le formateur. Pas plus. |

- Ce qui n'est pas prêt à la date est évalué tel quel. Vous le terminez ensuite, sans bloquer l'étape suivante.
- Le respect des jalons compte dans l'évaluation.
- Si une story indispensable s'avère irréalisable, vous la remplacez en accord avec le formateur et vous l'expliquez dans la documentation.
- Chaque membre porte ses propres fonctionnalités, selon la répartition faite au [J1](etapes/j1-cadrage.md#_3-repartition-par-fonctionnalites) : les stories sont attribuées par nom dans le Kanban, et la contribution de chacun se voit dans les commits et les pull requests.

## Kanban

Un tableau GitHub Projects par binôme, lié au repo, avec ces colonnes :

| Backlog | Sprint | En cours | À vérifier | Terminé |
| --- | --- | --- | --- | --- |

Chaque carte correspond à une user story ou une tâche, avec une estimation et la personne qui s'en charge.

## Journal de travail

Chacun tient son journal : ce qu'il a fait, quand, les problèmes rencontrés et comment il les a résolus.

## Git

Le repo est partagé avec le formateur dès la mise en place (semaine du 14.12). Le flux de branches et le format des commits sont décrits dans la page [Sprints de développement](etapes/sprints.md#le-flux-git).

## Utilisation de l'IA

Vous avez le droit d'utiliser l'IA pendant l'atelier. Profitez-en pour expérimenter et tester : le but est que cette première app mobile soit une bonne expérience.

Elle est particulièrement utile pour :

- **imaginer et pré-valider** : générer des maquettes, un prototype, ou même un prototype fonctionnel en code pour vérifier qu'une idée est faisable ;
- **les tâches répétitives** : générer des données de test, rédiger des cas de test, compléter de la documentation ;
- **trouver des pistes** quand vous êtes bloqués : comprendre une erreur, découvrir un plugin, comparer deux solutions ;
- **le design** : proposer des palettes de couleurs, des idées de mise en page, des icônes.

Un prototype généré par l'IA sert à illustrer et à valider une idée. Le code de votre application, vous le réimplémentez vous-mêmes.

Vous restez maîtres de votre projet : l'IA donne des pistes, c'est vous qui décidez. Vous devez comprendre et pouvoir expliquer chaque partie de votre code.
