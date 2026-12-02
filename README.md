# lineT

Liseuse web qui affiche n'importe quel PDF comme un vrai livre : couverture, double page, pages qui se tournent en 3D, zoom, plein écran, sommaire et marque-page automatique.

Le PDF est lu directement dans le navigateur (pdf.js) : il n'est jamais envoyé sur un serveur.

## Télécharger

Une fois un PDF ouvert, deux boutons apparaissent.

**Le livre** (icône livre) — un fichier `.html` autonome qui contient la liseuse
*et* le PDF. Un double-clic l'ouvre dans n'importe quel navigateur, avec les
pages qui se tournent en 3D, le zoom et le sommaire. Le moteur pdf.js est inliné
dans le fichier : il fonctionne **hors ligne**, sans rien installer, et se
partage par mail ou clé USB. Compter environ 1,4 Mo pour le moteur, plus le PDF.

**Le PDF à plat** (icône flèche) — un PDF reconstruit avec deux pages par
feuille, dans la pagination de la liseuse : couverture seule à droite, puis 2-3,
4-5… Les pages d'origine sont embarquées (pdf-lib) et non rasterisées, donc le
texte reste sélectionnable et le fichier léger. Pratique pour imprimer en
livret. Les pages ne s'y tournent pas : un PDF est un format figé, l'effet livre
demande le fichier HTML ci-dessus.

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
