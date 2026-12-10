# Transformer un site en PWA

Une **Progressive Web App (PWA)** est un site web qu'on peut installer sur l'écran d'accueil, ouvrir en plein écran et utiliser hors ligne (voir le chapitre [2.1 Typologie des applications](../module/concevoir-concept-solution/typologie-applications.md)).

Pour transformer un site en PWA, il faut trois ingrédients :

1. le site servi en **HTTPS** (ou `localhost` pendant le développement) ;
2. un **manifeste** qui décrit l'app : nom, icônes, couleurs, mode d'affichage ;
3. un **service worker** qui met les fichiers en cache pour le hors ligne (et qui reçoit les notifications push).

## 1. Le manifeste

Créez un fichier `manifest.webmanifest` à la racine du site :

```json
{
  "name": "Mon App Mobile",
  "short_name": "MonApp",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#f4f1ea",
  "theme_color": "#141414",
  "icons": [
    { "src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

Puis liez-le dans le `<head>` de la page, avec l'icône utilisée par l'iPhone :

```html
<link rel="manifest" href="/manifest.webmanifest">
<link rel="apple-touch-icon" href="/icons/icon-180.png">
```

| Champ | Rôle |
| --- | --- |
| `name`, `short_name` | Nom de l'app, et nom court affiché sous l'icône |
| `start_url` | Page ouverte au lancement |
| `display: standalone` | Ouverture en plein écran, sans barre d'adresse |
| `background_color`, `theme_color` | Couleurs de l'écran de démarrage et de la barre système |
| `icons` | Icônes de l'écran d'accueil (au moins 192 et 512 px) |

## 2. Le service worker

Le service worker est un script qui tourne en arrière-plan, **entre l'app et le réseau**. Ici, il met les fichiers principaux en cache à l'installation, puis les sert depuis le cache quand le réseau manque.

```js
// sw.js
const CACHE = 'v1';

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE).then((cache) =>
      cache.addAll(['/', '/index.html', '/app.js', '/style.css'])
    )
  );
});

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then((reponse) => reponse || fetch(event.request))
  );
});
```

La page l'enregistre au chargement :

```js
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js');
}
```

## 3. Avec Vue et Vite : `vite-plugin-pwa`

Dans un projet Vue (ou Ionic Vue), on n'écrit pas le service worker à la main : le plugin [vite-plugin-pwa](https://vite-pwa-org.netlify.app/) génère le manifeste et le service worker au moment du `npm run build`.

```bash
npm i -D vite-plugin-pwa
```

```ts
// vite.config.ts
import { VitePWA } from 'vite-plugin-pwa'

export default defineConfig({
  plugins: [
    vue(),
    VitePWA({
      registerType: 'autoUpdate',
      manifest: {
        name: 'Mon App Mobile',
        short_name: 'MonApp',
        theme_color: '#141414',
        icons: [
          { src: '/icons/icon-192.png', sizes: '192x192', type: 'image/png' },
          { src: '/icons/icon-512.png', sizes: '512x512', type: 'image/png' }
        ]
      }
    })
  ]
})
```

Un même projet Ionic Vue peut ainsi être publié **comme PWA** (le dossier `dist/` sur un hébergement HTTPS) **et** comme app Android et iOS avec Capacitor.

## 4. Vérifier

- **Chrome sur ordinateur** : outils de développement (F12), onglet **Application**, puis **Manifest** et **Service workers**. Les erreurs du manifeste y sont listées.
- **Hors ligne** : dans le même onglet, cochez **Offline** et rechargez la page.
- **Sur téléphone** : installez l'app comme dans l'infographie du chapitre 2.1.3.

::: info Bon à savoir
- Depuis **iOS 26**, n'importe quel site ajouté à l'écran d'accueil depuis Safari s'ouvre comme une app web. Ce qui distingue une vraie PWA d'un simple raccourci, c'est surtout le **hors ligne** et les **notifications**.
- Sur iPhone, les notifications push d'une PWA ne fonctionnent que si elle a été ajoutée à l'écran d'accueil (depuis iOS 16.4).
- Chrome n'exige plus de service worker pour proposer l'installation depuis son menu, mais il en faut toujours un pour afficher la proposition d'installation automatique.
:::

## Sources

- [MDN – Progressive Web Apps](https://developer.mozilla.org/docs/Web/Progressive_web_apps)
- [MDN – Manifeste d'application web](https://developer.mozilla.org/docs/Web/Manifest)
- [Chrome – Revisiting Chrome's installability criteria](https://developer.chrome.com/blog/update-install-criteria)
- [WebKit – Web Push pour les web apps sur iOS](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)
- [vite-plugin-pwa](https://vite-pwa-org.netlify.app/)
