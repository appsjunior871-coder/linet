# lineT

Liseuse web qui affiche n'importe quel PDF comme un vrai livre : couverture, double page, pages qui se tournent en 3D, zoom, plein écran, sommaire et marque-page automatique.

Le PDF est lu directement dans le navigateur (pdf.js) : il n'est jamais envoyé sur un serveur.

## Déployer sur Vercel

Site statique, aucune compilation : un seul `index.html`.

**Avec la ligne de commande**

```bash
npm i -g vercel
vercel login
vercel --prod --name linet
```

**Avec GitHub** : pousse ce dossier dans un dépôt `lineT`, puis sur vercel.com → *Add New… → Project* → importe le dépôt → *Framework Preset : Other* → *Deploy*.

## Raccourcis

← → pour tourner les pages · + − pour zoomer · F pour le plein écran
