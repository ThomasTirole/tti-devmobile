# Exigences techniques

Votre application doit remplir ces exigences pour le rendu final. Elles reprennent les objectifs du module 335.

| Domaine | Exigence | Objectif M335 |
| --- | --- | --- |
| Stack | Ionic (Vue) + Capacitor + Supabase | 3.1, 3.2 |
| Plugins | Au moins 2 plugins Capacitor utilisés dans une vraie fonctionnalité, dont au moins un capteur (voir ci-dessous) | 2.2 |
| Hors ligne | Au moins une fonctionnalité utilisable sans connexion (Preferences ou SQLite), et l'utilisateur voit quand il est hors ligne | 2.4 |
| Sécurité | Connexion via Supabase, RLS activée sur toutes les tables, clés hors de Git (`.env` ignoré) | 2.3, 5.2 |
| Ergonomie | Composants Ionic, navigation cohérente, retours visuels (chargement, erreurs, succès) | 1.1, 1.2 |
| Appareil | Application installée et testée sur un vrai téléphone Android | 1.3, 3.1 |
| Tests | Plan de tests rédigé et exécuté | 5.1, 5.2 |
| Publication | Fiche store complète. Publication réelle en bonus | 4.1 – 4.3 |

## Les plugins

Sur vos 2 plugins, au moins un doit être un **capteur** : quelque chose qui mesure ce qui se passe autour du téléphone ou ce que fait l'utilisateur.

| Capteurs (au moins un) | Autres plugins |
| --- | --- |
| Géolocalisation, suivi de position | Appareil photo, galerie |
| Accéléromètre, gyroscope (mouvement, inclinaison, secousse) | Notifications locales ou push |
| Boussole, orientation | Retour haptique (vibrations) |
| Podomètre | Partage, presse-papiers |
| Détection du réseau | Biométrie (empreinte, visage) |

L'appareil photo seul ne suffit pas : il est utile, mais il ne fait pas découvrir ce qui rend une app mobile différente d'un site. Le choix reste libre tant qu'il sert vraiment votre projet. En cas de doute, demandez au formateur.

## Pages du support utiles

- [APIs Capacitor](../module/programmer-application/api-capacitor.md)
- [Fonctions et capteurs](../module/concevoir-concept-solution/fonctions-capteurs.md)
- [Persistance et scénarios offline](../module/concevoir-concept-solution/persistance-scenarios-offline.md)
- [Persistance cloud et BaaS](../module/concevoir-concept-solution/persistance-cloud-baas.md)
- [Authentification](../module/concevoir-concept-solution/authentification-gestion-utilisateurs.md)
- [Exercice Apprendre Supabase](../exercices/apprendre-supabase/setup-supabase.md), notamment [RLS](../exercices/apprendre-supabase/rls.md) et [Détection réseau](../exercices/apprendre-supabase/detection-reseau.md)
- [Générer et installer une APK](../tips-and-tricks/generate-install-apk.md)

::: warning Les clés Supabase
Ne mettez jamais vos clés sur GitHub. Ajoutez `.env` au `.gitignore` dès le premier commit, et fournissez un `.env.example` sans les vraies valeurs.
:::
