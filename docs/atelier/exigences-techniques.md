# Exigences techniques

Votre application doit remplir ces exigences pour le rendu final. Elles reprennent les objectifs du module 335.

| Domaine | Exigence | Objectif M335 |
| --- | --- | --- |
| Stack | Ionic 8 (Vue) + Capacitor 8.5 minimum + Supabase, aux versions de la [présentation](presentation.md#la-stack) | 3.1, 3.2 |
| Plugins | Au moins 2 plugins Capacitor utilisés dans une vraie fonctionnalité, dont au moins un capteur avancé (voir [Capteurs et plugins](capteurs-plugins.md)) | 2.2 |
| Hors ligne | Au moins une fonctionnalité utilisable sans connexion (Preferences ou SQLite), et l'utilisateur voit quand il est hors ligne | 2.4 |
| Sécurité | Connexion via Supabase, RLS activée sur toutes les tables, clés hors de Git (`.env` ignoré) | 2.3, 5.2 |
| Ergonomie | Composants Ionic, navigation cohérente, retours visuels (chargement, erreurs, succès) | 1.1, 1.2 |
| Appareil | Application installée et testée sur un vrai téléphone, **Android ou iPhone** | 1.3, 3.1 |
| Tests | Plan de tests rédigé et exécuté | 5.1, 5.2 |
| Publication | Fiche store complète. Publication réelle en bonus | 4.1 – 4.3 |

## Les plugins

Sur vos 2 plugins, au moins un doit être un **capteur avancé** : position GPS, mouvement (accéléromètre, gyroscope), boussole ou podomètre. Le deuxième est libre : un autre capteur, l'appareil photo, les notifications, les vibrations, le micro…

La détection du réseau et le stockage local ne comptent pas : ils sont déjà obligatoires pour le hors ligne.

La liste complète, avec des exemples d'usage et le niveau de difficulté, est sur la page [Capteurs et plugins](capteurs-plugins.md).

## Pages du support utiles

- [APIs Capacitor](../module/programmer-application/api-capacitor.md)
- [Fonctions et capteurs](../module/concevoir-concept-solution/fonctions-capteurs.md)
- [Persistance et scénarios offline](../module/concevoir-concept-solution/persistance-scenarios-offline.md)
- [Persistance cloud et BaaS](../module/concevoir-concept-solution/persistance-cloud-baas.md)
- [Authentification](../module/concevoir-concept-solution/authentification-gestion-utilisateurs.md)
- [Exercice Apprendre Supabase](../exercices/apprendre-supabase/setup-supabase.md), notamment [RLS](../exercices/apprendre-supabase/rls.md) et [Détection réseau](../exercices/apprendre-supabase/detection-reseau.md)
- [Générer et installer une APK](../tips-and-tricks/generate-install-apk.md) (Android)
- [Tester son app sur iPhone](../tips-and-tricks/tester-sur-iphone.md) (iOS, avec le Mac de l'atelier)

::: warning Les clés Supabase
Ne mettez jamais vos clés sur GitHub. Ajoutez `.env` au `.gitignore` dès le premier commit, et fournissez un `.env.example` sans les vraies valeurs.
:::
