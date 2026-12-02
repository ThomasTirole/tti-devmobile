# J3 – App de départ

**Jalon avec marge : mercredi 20 janvier.**

Avant d'attaquer les fonctionnalités, votre application doit **tourner sur un vrai téléphone** et **parler à Supabase**. C'est la base sur laquelle vous construirez tous les sprints.

## Semaine du 11 janvier : Supabase

- Créer les tables à partir de votre [modèle de données](j2-conception.md#_4-modele-de-donnees).
- Activer la **RLS** et écrire les premières règles d'accès.
- Configurer l'**authentification**.
- Ajouter des **données de test**.

Le module aborde Supabase le vendredi 15 janvier. L'exercice [Apprendre Supabase](../../exercices/apprendre-supabase/setup-supabase.md) vous sert de référence.

## Semaine du 18 janvier : projet Ionic

Mise en place guidée du projet Ionic à partir du **projet de départ** fourni par le formateur :

- Lancer le projet et l'installer sur votre téléphone, Android ou iPhone (voir [Générer et installer une APK](../../tips-and-tricks/generate-install-apk.md) ou [Tester son app sur iPhone](../../tips-and-tricks/tester-sur-iphone.md)).
- Vérifier les versions : Ionic 8, Capacitor 8.5 minimum (`npx cap --version`).
- Brancher le client Supabase, avec les clés dans un fichier `.env` **non versionné**.
- Mettre en place la connexion et la déconnexion.
- Afficher un premier écran avec des données réelles.

## Critères minimaux

- L'application s'installe et se lance sur un vrai téléphone.
- Un utilisateur peut se connecter et se déconnecter via Supabase.
- Au moins un écran affiche des données venant de Supabase.
- La RLS est activée sur toutes les tables.
- Le code est sur GitHub, le fichier `.env` n'y est pas.
