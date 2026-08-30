# IWT - Marche Japonaise — Version mobile Android (PWA)

Ce dossier contient la même application (mêmes fonctions, même style) packagée
en **PWA (Progressive Web App)**, installable comme une vraie app sur Android :
icône sur l'écran d'accueil, plein écran (sans barre d'adresse), fonctionnement
hors-ligne une fois lancée une première fois.

## 1. Fichiers à ajouter avant déploiement

Place tes 11 fichiers audio (.m4a) **dans ce même dossier**, à côté de `index.html` :

```
A_fond.m4a
Au_taquet.m4a
On_donne_tout.m4a
on_accélère.m4a
Ralenti_cadence.m4a
Ralentis.m4a
Reprends_ton_souffle.m4a
on_relache.m4a
Séance_terminée.m4a
Séance_terminée_au_top.m4a
Tu_feras_mieux_la_prochaine_fois.m4a
```

## 2. Héberger l'application

Une PWA doit être servie via **HTTPS** (obligatoire pour le Service Worker,
sauf en local via `localhost`). Options simples et gratuites :
- **GitHub Pages** (glisser le dossier dans un repo, activer Pages)
- **Netlify / Vercel** (glisser-déposer le dossier)
- Ton propre hébergement web existant

## 3. Installer sur Android

1. Ouvre l'URL de l'app dans **Chrome** sur ton téléphone Android.
2. Un bandeau "Ajouter à l'écran d'accueil" apparaît automatiquement
   (ou : menu ⋮ → "Installer l'application" / "Ajouter à l'écran d'accueil").
3. Valide : une icône IWT (🚶) apparaît sur l'écran d'accueil, l'app s'ouvre
   en plein écran comme une app native, sans barre de navigateur.

## 4. Aller plus loin : générer un vrai fichier .apk

Ce que je peux te livrer directement dans cet environnement, c'est la PWA
ci-dessus — je n'ai pas accès à Android Studio / au SDK Android ni à internet
ici pour compiler un `.apk` ou `.aab`. Si tu veux un vrai fichier installable
(ou une publication sur le Play Store), deux options gratuites une fois la
PWA en ligne (étape 2) :

- **[PWABuilder.com](https://www.pwabuilder.com)** : colle l'URL de ton app,
  il génère un `.apk`/`.aab` prêt à installer ou publier — aucune
  compétence technique requise.
- **[Bubblewrap](https://github.com/GoogleChromeLabs/bubblewrap)** (outil
  Google en ligne de commande) : pour les utilisateurs plus techniques
  voulant personnaliser le build.

## Notes techniques

- `manifest.json` : nom, icônes, couleur de thème, mode plein écran (`standalone`).
- `service-worker.js` : met en cache l'app et les audios pour l'usage hors-ligne.
- `icons/` : icônes 192px, 512px et une version "maskable" (icône adaptative Android).
