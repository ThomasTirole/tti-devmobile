# Sprints de développement

Le développement est découpé en **3 sprints de 2 semaines**. Chaque sprint se termine par une revue le mercredi, avec une démo sur téléphone.

| Sprint | Période | Revue | Contenu conseillé |
| --- | --- | --- | --- |
| Sprint 1 | 21.01 → 03.02 | mercredi 03.02 | Écrans, navigation, connexion |
| Sprint 2 | 04.02 → 24.02 | mercredi 24.02 | Données, stories indispensables, premiers plugins |
| Sprint 3 | 25.02 → 10.03 | mercredi 10.03 ([J4](j4-mvp.md)) | Plugins, hors ligne, finitions |

Le sprint 2 est coupé par les vacances de la semaine du 15.02.

## Déroulement d'un sprint

1. **Planification** en début de sprint : vous partez du planning établi au [J1](j1-cadrage.md#_4-planning-des-sprints), vous l'ajustez si besoin, et vous vous répartissez les stories selon votre répartition par fonctionnalités. Le Kanban est mis à jour.
2. **Point du matin**, 5 minutes chaque jour : ce que vous avez fait, ce que vous allez faire, ce qui vous bloque.
3. **Développement**, avec le flux Git décrit plus bas.
4. **Revue** le mercredi : démo sur téléphone et bilan des stories terminées ou non.

## Le flux Git

Le repo a deux branches principales :

- `main` : la version stable, celle qu'on montre en revue ;
- `develop` : la version en cours de développement.

Chaque nouvelle fonctionnalité se développe sur sa propre branche, créée depuis `develop` :

- `feature/nom-de-la-fonctionnalite` pour une nouvelle fonctionnalité ;
- `fix/nom-du-bug` pour une correction.

![Git flow : les branches feature et fix partent de develop et y reviennent par pull request, develop est fusionnée dans main avant chaque revue](/atelier/gitflow.svg)

1. Vous créez votre branche depuis `develop`.
2. Quand la fonctionnalité est prête, vous ouvrez une **pull request** vers `develop`.
3. L'autre membre du binôme relit le code et valide la pull request.
4. Avant chaque revue, `develop` est fusionnée dans `main`.

Les messages de commit suivent le format [Conventional Commits](https://www.conventionalcommits.org/fr/) :

```text
feat: ajout de la page de profil
fix: correction du bug de connexion
docs: mise à jour du README
```

## En revue

- Une démo sur un vrai téléphone de ce qui a été fait pendant le sprint.
- Le Kanban à jour.
- Le code présenté est sur `main`.
- Chacun présente les fonctionnalités qu'il a réalisées.

## Critères minimaux par revue

- Chaque membre du binôme a terminé au moins une story pendant le sprint.
- La démo tourne sur téléphone, pas seulement dans le navigateur.
- Les stories non terminées sont reportées au sprint suivant ou retirées, en accord avec le formateur.

::: tip Quand une story est-elle terminée ?
Quand ses critères d'acceptation sont remplis, qu'elle fonctionne sur téléphone, que sa pull request est validée et fusionnée, et que sa carte est dans la colonne « Terminé ».
:::
