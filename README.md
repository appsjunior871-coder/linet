# lineT

Liseuse web qui affiche n'importe quel PDF comme un vrai livre : couverture, double page, pages qui se tournent en 3D, zoom, plein écran, sommaire et marque-page automatique.

Le PDF est lu directement dans le navigateur (pdf.js) : il n'est jamais envoyé sur un serveur.

## Télécharger en double page

Une fois un PDF ouvert, le bouton de téléchargement reconstruit le fichier avec
deux pages par feuille, dans la pagination de la liseuse : couverture seule à
droite, puis 2-3, 4-5… Les pages d'origine sont embarquées (pdf-lib) et non
rasterisées, donc le texte reste sélectionnable et le fichier reste léger.
Pratique pour imprimer en livret. Le module n'est chargé qu'au premier clic.

## Déployer sur Vercel

Site statique, aucune compilation : un seul `index.html`.

En ligne : <https://linet-ten.vercel.app>

**Avec la ligne de commande**

```bash
npm i -g vercel
vercel login
vercel --prod
```

Le projet prend le nom du dossier. L'option `--name` n'existe plus dans les
versions récentes du CLI, et un nom en majuscules est refusé : pour fixer un
nom différent du dossier, utilise `vercel link --project <nom-en-minuscules>`.

**Avec GitHub** : le dépôt est relié au projet Vercel, chaque push sur `main`
déclenche un déploiement en production et chaque branche obtient son URL de
prévisualisation.

## Raccourcis

← → pour tourner les pages · + − pour zoomer · F pour le plein écran
