# AIS — Observatoire des avis (version gratuite)

Site statique en français, sans API, sans serveur applicatif, sans bibliothèque distante ni compte de facturation. Une page pour chacune des trois agences et une quatrième page de comparaison. Le site fonctionne avec JavaScript et le stockage local du navigateur.

## 1. Publication sur GitHub Pages

1. Décompresser l'archive ZIP.
2. Créer un dépôt sur https://github.com/new, par exemple `ais-avis` (un dépôt public et GitHub Pages permettent un hébergement gratuit selon les conditions GitHub).
3. Ajouter **tous les fichiers à la racine** du dépôt, notamment `index.html`, `agence-2.html`, `agence-3.html`, `comparatif.html`, `app.js`, `config.js`, `calcul.js` et `style.css`. Le fichier `.nojekyll` est facultatif mais recommandé. Ne pas déposer seulement le fichier ZIP.
4. Aller dans Settings > Pages, choisir Deploy from a branch, branche `main` et dossier `/ (root)`, puis Save.
5. Ouvrir l'adresse fournie par GitHub Pages, généralement `https://VOTRE-PSEUDO.github.io/ais-avis/`.

Si vous voulez essayer sans publier, un double-clic sur `index.html` affiche la page ; toutefois, les navigateurs peuvent isoler ou bloquer le stockage local sur les URL `file://`. Pour un vrai test local partagé entre pages, si Python est installé, ouvrir un terminal dans le dossier du site et lancer `python -m http.server 8000`, puis ouvrir `http://localhost:8000`. Aucun logiciel autre que le navigateur n'est nécessaire sur GitHub Pages.

## 2. Mise à jour des chiffres

- Ouvrir la page d'une agence. Le bouton Fiche Google ouvre sa fiche d'origine (lien fourni par l'utilisateur).
- Relever le nombre d'avis et la note moyenne affichée. Dans « Enregistrer un relevé », saisir ces chiffres, choisir la date du relevé et cliquer sur Enregistrer.
- Les indicateurs et le calcul du prochain dixième sont mis à jour. Ajouter un relevé à une nouvelle date permet de tracer l'évolution. Un relevé par date et par agence ; une nouvelle saisie pour une date existante remplace le relevé après confirmation si les chiffres changent. Le dernier relevé chronologique détermine les indicateurs.
- Le tableau permet de modifier ou de supprimer un relevé. Le bouton CSV exporte l'historique de l'agence (UTF-8, séparateur point-virgule).
- Les trois chiffres initiaux (Saint-Cast 133 avis et 4,7 ; Dinan 76 avis et 4,2 ; Lancieux 96 avis et 4,9) reprennent le relevé ponctuel indiqué dans la conversation précédente, daté du 7 décembre 2026. **Ils ne sont pas revérifiés dans cette version**, sont marqués « à vérifier », et doivent être confirmés/corrigés sur Google. Aucun avis client n'est fourni à titre de démonstration.

## 3. Avis récents

Dans la section « Avis récents », cliquez sur Derniers avis sur Google, puis sélectionnez « Les plus récents » sur la fiche. Pour suivre un avis dans le tableau de bord, ajoutez sa date, sa note, éventuellement les initiales de l'auteur et votre propre résumé. Les avis saisis manuellement sont affichés par date décroissante. Ils peuvent être modifiés ou supprimés. Ils ne constituent pas une liste exhaustive et **ne sont pas synchronisés automatiquement**. N'ajoutez pas de données personnelles inutiles et ne publiez pas de copies d'avis sans droit de le faire.

## 4. Historique, comparatif et sauvegarde

Le graphique affiche soit le nombre d'avis, soit la note, avec des dates espacées selon le temps réel écoulé et une échelle verticale adaptée aux valeurs. Le comparatif présente les derniers relevés disponibles des trois agences, qui peuvent avoir des dates différentes.

Les données sont enregistrées automatiquement dans `localStorage`, sur le navigateur et l'origine du site. Elles ne sont pas envoyées à GitHub ni à un serveur. Le dépôt et ses fichiers restent inchangés quand vous saisissez des données. D'autres appareils, navigateurs, profils, utilisateurs ou adresses Web n'ont pas accès aux mêmes données. L'effacement des données du site peut supprimer l'historique ; une navigation privée peut également le perdre. Les pages sur une même origine utilisent une sauvegarde commune.

- « Exporter la sauvegarde » en bas de chaque page télécharge un JSON contenant les relevés et avis des trois agences.
- « Importer » lit cette sauvegarde et remplace les données locales après confirmation. Exporter d'abord la sauvegarde actuelle si vous souhaitez la conserver. Le fichier est validé avant import.
- Conserver les fichiers JSON dans un emplacement privé. Ne pas les mettre dans un dépôt public s'ils contiennent des informations personnelles ou internes.
- Pour un suivi partagé automatiquement entre plusieurs utilisateurs, il faudrait un autre mode de stockage ; cette version ne dispose pas de compte utilisateur ni de synchronisation.

## 5. Calcul du prochain dixième

Hypothèses : moyenne arithmétique, étoiles entières de 1 à 5 et arrondi classique au dixième. Pour afficher 4,6, le seuil théorique est 4,55. La note exacte n'étant pas connue, l'outil détermine les sommes entières d'étoiles compatibles avec l'arrondi affiché. Pour un nombre d'avis N, une somme d'étoiles S et un seuil T, le nombre minimal d'avis supplémentaires de 5 étoiles est max(0, plafond((T*N-S)/(5-T))). L'estimation centrale correspond à la somme entière la plus proche de la moyenne affichée ; les bornes correspondent aux sommes minimale et maximale compatibles. À 5,0, le maximum affichable est atteint. Aucun résultat n'est garanti par Google. Les nouvelles notes non 5 étoiles, les modifications ou suppressions d'avis peuvent changer l'objectif.

## 6. Fichiers et vérifications

- `index.html` : AIS Saint-Cast-le-Guildo ; `agence-2.html` : AIS Dinan ; `agence-3.html` : AIS Lancieux ; `comparatif.html` : comparatif réseau.
- `config.js` : données initiales et liens ; `calcul.js` : calcul de l'objectif ; `app.js` : saisie, historique, graphiques et sauvegarde ; `style.css` : mise en page responsive.
- Aucun appel API ni ressource Web externe n'est nécessaire au fonctionnement. Les liens vers Google s'ouvrent uniquement lorsque vous les cliquez.
- Vérifications : syntaxe JavaScript, formules, rendu bureau/mobile et interactions avec le DOM dans Chromium, en utilisant un stockage simulé. La navigation HTTP locale est bloquée dans l'environnement de création ; les liens entre pages, le stockage réel et le déploiement GitHub Pages restent à confirmer en conditions réelles. Les liens Google et les chiffres n'ont pas été revérifiés dans cette version.
