# Exigences techniques

Ces exigences sont **obligatoires** pour valider le [J4 – MVP complet](etapes/j4-mvp.md). Elles correspondent aux objectifs du module 335.

| Domaine | Exigence | Objectif M335 |
| --- | --- | --- |
| **Stack** | Ionic (Vue) + Capacitor + Supabase | 3.1, 3.2 |
| **Natif** | Au moins 2 plugins Capacitor utilisés pour de vrai : caméra, géolocalisation, notifications, capteurs de mouvement, retour haptique… | 2.2 |
| **Hors ligne** | Au moins une fonctionnalité reste utilisable sans réseau (Preferences ou SQLite), et l'utilisateur voit l'état du réseau | 2.4 |
| **Sécurité** | Authentification Supabase, RLS activée sur toutes les tables, clés hors de Git (`.env` ignoré) | 2.3, 5.2 |
| **Ergonomie** | Composants Ionic, navigation cohérente, retours visuels (chargement, erreurs, succès) | 1.1, 1.2 |
| **Appareil** | Application installée et testée sur un vrai téléphone Android, en portrait | 1.3, 3.1 |
| **Tests** | Plan de tests rédigé et exécuté avant le J5 | 5.1, 5.2 |
| **Publication** | Fiche store obligatoire. Publication réelle en bonus | 4.1 – 4.3 |

## Pages du support utiles

- [APIs Capacitor](../module/programmer-application/api-capacitor.md)
- [Persistance et scénarios offline](../module/concevoir-concept-solution/persistance-scenarios-offline.md)
- [Persistance cloud et BaaS](../module/concevoir-concept-solution/persistance-cloud-baas.md)
- [Authentification](../module/concevoir-concept-solution/authentification-gestion-utilisateurs.md)
- [Exercice Apprendre Supabase](../exercices/apprendre-supabase/setup-supabase.md), notamment [RLS](../exercices/apprendre-supabase/rls.md) et [Détection réseau](../exercices/apprendre-supabase/detection-reseau.md)
- [Générer et installer une APK](../tips-and-tricks/generate-install-apk.md)

::: warning Les clés Supabase
Ne versionnez jamais vos clés. Ajoutez `.env` au `.gitignore` dès le premier commit, et fournissez un `.env.example` sans valeurs réelles.
:::
