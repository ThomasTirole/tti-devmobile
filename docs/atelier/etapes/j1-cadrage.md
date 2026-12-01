# J1 – Cadrage

**Validation : mercredi 9 décembre.**

Le cadrage définit **ce que votre application doit faire** et **ce qui est réalisable**. Il remplace le cahier des charges complet : moins de texte, plus de décisions.

## Livrables

### 1. Fiche projet (2 pages maximum)

- Situation initiale et problème à résoudre
- Objectifs de l'application
- Utilisateurs ciblés
- Contraintes (techniques, temps, appareils)

### 2. Backlog trié

Toutes les fonctionnalités, rédigées sous forme de **user stories** :

> En tant que *[type d'utilisateur]*, je veux *[action]* afin de *[bénéfice]*.

Chaque story est classée dans un des trois niveaux :

| Niveau | Rôle | Nombre |
| --- | --- | --- |
| **Indispensable** | Votre MVP : sans ces stories, l'app n'a pas de sens | 5 à 6 maximum |
| **Souhaitable** | À faire si le temps le permet | libre |
| **Bonus** | Idées pour aller plus loin | libre |

Chaque story indispensable a ses **critères d'acceptation** : comment on vérifie qu'elle est terminée.

::: details Exemple de story indispensable {open}
**En tant qu'** utilisateur, **je veux** photographier un objet et l'ajouter à ma collection **afin de** retrouver tous mes objets au même endroit.

Critères d'acceptation :
- L'appareil photo s'ouvre depuis le bouton « Ajouter ».
- La photo est enregistrée avec un nom et une date.
- L'objet apparaît immédiatement dans la liste.
:::

### 3. Test de faisabilité

Une demi-journée sur **la fonctionnalité la plus risquée** de votre projet. Vous écrivez une courte conclusion : faisable, à adapter ou à abandonner, et pourquoi.

## Critères minimaux

- La fiche projet tient en 2 pages et couvre les 4 points.
- 5 à 6 stories indispensables, chacune avec ses critères d'acceptation.
- Au moins une story indispensable utilise une fonction native.
- Le test de faisabilité est fait et sa conclusion est écrite.

Une fois le J1 validé, vous passez directement à la [conception](j2-conception.md).
