# 3️⃣ Connecter Ionic à Supabase

## 3️⃣.1️⃣ Récupérer les clés Supabase
Référez-vous à l'étape 0️⃣.6️⃣ de l'exercice [Configurer Supabase](../apprendre-supabase/setup-supabase.md)

## 3️⃣.2️⃣ Créer le fichier `.env`
À la racine du projet (`clash-cards`), copiez le modèle `.env.example` en `.env` :

```bash
cp .env.example .env     # Windows (PowerShell) : copy .env.example .env
```

Puis remplacez les valeurs par les vôtres :

```env [.env]
VITE_SUPABASE_URL=https://xxxx.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_xxXxxxxXxXXXxx
```
::: warning **⚠️ IMPORTANT**
Préfixez les variables d'environnement par `VITE_` pour qu'elles soient accessibles dans le code client avec Vite.

Tout ce qui commence par `VITE_` finit **dans l'app**, lisible par n'importe qui. On n'y met donc que la clé **publishable** (`sb_publishable_...`), jamais la clé secrète (`sb_secret_...`). Le fichier `.env` est déjà dans le `.gitignore` : il ne part pas sur GitHub.
:::

## 3️⃣.3️⃣ Le client Supabase
Le client existe déjà dans `src/lib/supabase.ts`. Ouvrez-le et repérez :
- les deux variables lues dans le `.env` ;
- `auth.storage` : la session est rangée avec Capacitor **Preferences** plutôt que dans le `localStorage`, que le téléphone peut vider (chapitre 2.5) ;
- l'export `supabase`, à importer partout avec `import { supabase } from '@/lib/supabase'`.

> ✅ Relancez `npm run dev` après avoir modifié le `.env` : Vite ne le relit qu'au démarrage.
