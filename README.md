# Site statique hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 200_Abstrait_Gif_HD »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/200_Abstrait_Gif_HD/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 4 · images : 200 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


## Structure

```text
.
+-- index.html
+-- image/ (index.html, page-2.html, page-3.html, page-4.html)
+-- musique/ (index.html)
```

## Ouverture locale

Double-cliquer sur `index.html` à la racine du dossier. Le site utilise uniquement des chemins relatifs pour naviguer en `file://`.

## Fonctionnalités

- Trois zones de navigation sur chaque page : menu principal, menu social et barre d'outils.
- Galeries d'images avec visionneuse plein écran, fermeture par Échap et navigation par flèches.
- Lecteurs audio/vidéo HTML5 natifs avec `preload="none"`.
- Mode clair/sombre et cycle de 5 polices persistants via `localStorage` quand le navigateur l'autorise.
- Pagination automatique au-delà de 50 médias par dossier.

## Ressources externes

Les feuilles CSS, icônes et lien canonical distants sont déclarés comme enrichissement facultatif. Si `filedn.eu` est indisponible, les pages restent utilisables grâce au CSS et au JavaScript inline.

Audit pré-flight : `script.js` distant est neutralisé car il modifie le DOM, installe un `MutationObserver` global, ajoute des gestionnaires directs et réécrit `document.title`. `menu.js` reste exclu car il réécrit `header.innerHTML`.

## Curseurs

Si une collection contient des fichiers `.cur` ou `.ani`, utiliser "Clic droit -> Enregistrer sous". Installation Windows : Paramètres -> Périphériques -> Souris -> Options de souris supplémentaires -> Pointeurs -> Parcourir.

## Récapitulatif

- Médias indexés : 207
- Pages HTML produites : 6
- Collections : 2
