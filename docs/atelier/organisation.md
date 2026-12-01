# Organisation du travail

## Disponibilités du formateur

| Jour | Présence | Ce que vous en faites |
| --- | --- | --- |
| **Lundi** | Absent | Travail en autonomie sur ce qui a été lancé la semaine précédente |
| **Mardi** | 07h30 – 11h00 | Questions, points rapides, déblocages |
| **Mercredi** | Toute la journée | Validations, jalons, revues de sprint |
| **Jeudi après-midi** | Dans une autre salle, joignable | Questions si besoin, présentation finale le 25.03 |

::: tip Anticipez vos validations
Tout ce qui demande une validation du formateur se fait le **mardi matin** ou le **mercredi**. Préparez le lundi ce que vous voulez faire valider le mardi.
:::

## Règles des jalons

- **Les dates ne bougent pas.** À chaque jalon, vous présentez ce que vous avez, terminé ou non.
- **Un livrable incomplet ne bloque pas la suite.** Il est évalué tel quel, puis vous passez à la phase suivante.
- **Le périmètre peut changer, pas les dates.** Une story indispensable irréalisable est remplacée avec l'accord du formateur, et documentée.
- **Chaque membre porte ses propres fonctionnalités.** Les stories sont attribuées nommément, et la contribution de chacun se voit dans les commits et les pull requests.

## Kanban

Un tableau **GitHub Projects** par binôme, lié au repo, avec les colonnes :

| Backlog | Sprint | En cours | À vérifier | Terminé |
| --- | --- | --- | --- | --- |

Chaque carte est une user story ou une tâche, avec une **estimation** et une **personne attribuée**.

## Journal de travail

Chaque personne tient son journal : ce qui a été fait, quand, les problèmes rencontrés et leurs solutions.

## Git

- Repo GitHub partagé avec le formateur dès la mise en place (semaine du 14.12).
- Branches :
    - `main` : version stable, montrée en revue ;
    - `develop` : version en cours ;
    - `feature/nom-de-la-fonctionnalite` : une branche par fonctionnalité.
- Une fonctionnalité rejoint `develop` par **pull request**, relue et validée par l'autre membre du binôme. `develop` rejoint `main` avant chaque revue.
- Messages de commit au format [Conventional Commits](https://www.conventionalcommits.org/fr/) :

```text
feat: ajout de la page de profil
fix: correction du bug de connexion
docs: mise à jour du README
```

## Utilisation de l'IA

L'IA est autorisée comme aide : expliquer une erreur, proposer une piste, relire du code.

::: warning Vous devez comprendre votre code
Vous devez pouvoir expliquer chaque ligne de votre projet. En revue, le formateur peut vous demander d'expliquer ou de modifier n'importe quelle partie du code en direct.
:::
