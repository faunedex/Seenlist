[README.md](https://github.com/user-attachments/files/36650859/README.md)
# Seen List (version vierge)

Une petite application pour noter les films et séries qu’on a vus, garder une liste « À voir », et suivre ses statistiques. La liste est vide au départ : chacun la remplit.

Il n’y a ni compte ni serveur : c’est une simple page web (`index.html`).

## Mettre en ligne avec GitHub Pages (à faire une seule fois)

1. Crée un dépôt sur GitHub (par exemple `seen-list`).
2. Envoie-y `index.html`, `.nojekyll` et ce fichier (« Add file » → « Upload files »).
3. Dans le dépôt : **Settings → Pages**, source **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
4. Après une ou deux minutes, la page est disponible sur `https://TON-PSEUDO.github.io/seen-list/`. Il suffit ensuite d’envoyer ce lien à la famille.

## Utilisation

- **Bibliothèque** : « + Ajouter » crée une fiche (titre, type, note sur 10, plateforme, date, durée, tags, avis, affiche, emoji). Recherche, filtres, tris, vue grille ou liste.
- **À voir** : la liste de ce qu’on veut regarder, avec un tirage au hasard filtré (type, plateforme, durée, tag). « J’ai vu » transforme un titre en fiche notée.
- **Stats** et **Bilan** : temps de visionnage, notes, plateformes, tags, et un récapitulatif par année.
- Le bouton ⏱ en bas à droite convertit des heures en minutes (pratique pour la durée d’une série).
- Les cartes prennent la couleur de la note, et les 10/10 ont un effet doré.

## Important : chacun a sa propre liste

Les données sont enregistrées **dans le navigateur de chaque personne**, sur chaque appareil. Personne ne voit la liste des autres, et le téléphone et l’ordinateur d’une même personne ne sont pas synchronisés.

- **Sauvegarde** : en bas de la bibliothèque, « Exporter (JSON) » crée une copie complète (affiches ajoutées comprises). « Importer une sauvegarde… » la restaure, par exemple sur un autre appareil.
- Vider les données du site dans le navigateur efface la liste : pense à faire une sauvegarde de temps en temps.
- Les affiches s’ajoutent fiche par fiche (« Choisir une affiche… ») et sont recadrées automatiquement.
