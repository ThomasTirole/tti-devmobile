# 2️⃣ Création du projet Ionic-Vue

## 2️⃣.1️⃣ Partir du projet de départ
Cette année, on **ne fait pas** `ionic start` : la commande crée maintenant un projet en Ionic 9 et Capacitor 9, alors que le module reste en version 8 (voir [3.1 Environnement](/module/programmer-application/setup-environnement)). On part donc du **projet de départ** de l'atelier, déjà réglé en version 8.

1. Téléchargez le ZIP : [devmobile-2627-starter.zip](/atelier/devmobile-2627-starter.zip)
2. Décompressez-le et renommez le dossier `devmobile-2627-starter` en `clash-cards`.
3. Dans le terminal :

```bash
cd clash-cards
npm install
npm run dev
```
> ✅ Vérifiez que l'app s'ouvre dans le navigateur avec les 3 onglets en bas.

::: tip **🧑‍💻 Noms des pages**
Les exercices utilisent les pages du projet de départ : `AccueilPage.vue` (1er onglet), `Onglet2Page.vue` et `Onglet3Page.vue`. Si vous suivez une ancienne version ou un checkpoint GitHub, `Tab1Page.vue` correspond à `AccueilPage.vue`, `Tab3Page.vue` à `Onglet3Page.vue`, et `ionic serve` à `npm run dev`.

Pensez aussi à changer l'`appId` dans `capacitor.config.ts` (par exemple `ch.divtec.clashcards`) : voir [Donner une identité à son app](/tips-and-tricks/identite-app).
:::

## 2️⃣.2️⃣ Ce qui est déjà installé
Le projet de départ contient déjà tout ce qu'il faut pour commencer, rien à installer :
- **Pinia** (les stores), déjà activé dans `src/main.ts` ;
- **supabase-js** et le client dans `src/lib/supabase.ts` ;
- **Capacitor Preferences**, qui garde la session Supabase (chapitre 2.5).

Ouvrez `src/main.ts` pour voir comment Pinia est activé :
```ts [src/main.ts]
const app = createApp(App).use(IonicVue).use(createPinia()).use(router)

router.isReady().then(() => {
  app.mount('#app')
})
```




