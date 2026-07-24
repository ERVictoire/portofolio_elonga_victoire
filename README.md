# Portfolio d'El Rwaba Victoire

Portfolio professionnel statique présentant le parcours, les compétences et les projets d'El Rwaba Victoire dans les domaines de l'électricité industrielle, du développement informatique, de l'automatisation, des réseaux et de la sécurité électronique.

**Site en ligne :** [elrwabavictoire.github.io](https://elrwabavictoire.github.io/)

## Fonctionnalités

- Quatre pages : accueil, compétences, projets et contact.
- Interface responsive adaptée aux ordinateurs, tablettes et téléphones.
- Animations au défilement, effets lumineux et interactions au survol.
- Galeries d'images navigables pour les projets.
- Vidéo de présentation intégrée.
- CV consultable dans le navigateur.
- Formulaire de contact sans base de données avec FormSubmit.
- Métadonnées SEO, données structurées, sitemap et fichier `robots.txt`.
- Icônes SVG locales et aucune dépendance à un framework.

## Technologies

- HTML5
- CSS3
- JavaScript natif
- GitHub Pages
- FormSubmit

## Structure du projet

```text
.
|-- index.html
|-- pages/
|   |-- competences.html
|   |-- projets.html
|   `-- contact.html
|-- assets/
|   |-- css/styles.css
|   |-- js/
|   |   |-- icons.js
|   |   `-- main.js
|   |-- images/
|   |-- videos/
|   `-- docs/
|-- robots.txt
|-- sitemap.xml
|-- LICENSE
`-- ASSETS_NOTICE.md
```

## Utilisation locale

Clonez le dépôt :

```bash
git clone https://github.com/elrwabavictoire/elrwabavictoire.github.io.git
cd elrwabavictoire.github.io
```

Le site peut être ouvert directement avec `index.html`. Pour le tester avec un serveur local :

```bash
python -m http.server 8000
```

Ouvrez ensuite `http://localhost:8000` dans un navigateur.

## Ressources personnelles

Le code source peut être réutilisé selon la licence MIT, mais les ressources personnelles de ce portfolio ne sont pas incluses dans cette autorisation.

Les chemins suivants contiennent notamment des portraits, des photographies de projets, une vidéo et un CV :

```text
assets/images/**
assets/videos/**
assets/docs/**
```

Après avoir cloné le dépôt, vous devez supprimer ou remplacer immédiatement le contenu de ces dossiers avant de personnaliser ou de republier le site. Vous pouvez conserver la structure des dossiers, mais pas les fichiers personnels d'origine. Consultez [ASSETS_NOTICE.md](ASSETS_NOTICE.md) pour les conditions détaillées.

Un dépôt GitHub public ne permet pas d'interdire techniquement le téléchargement d'un dossier particulier. Les fichiers nécessaires à l'affichage du site restent accessibles au navigateur. L'avis relatif aux ressources définit donc les droits d'utilisation, mais ne constitue pas un blocage technique.

## Personnalisation

Avant toute publication, remplacez les éléments suivants :

1. Le nom, la présentation et les coordonnées dans les quatre fichiers HTML.
2. Les liens vers les réseaux sociaux et l'adresse du formulaire de contact.
3. Les portraits, images de projets, vidéos et documents personnels.
4. Le contenu des expériences, compétences et projets.
5. Les balises `title`, `description`, Open Graph, Twitter et les données JSON-LD.
6. Les URL canoniques dans les pages HTML.
7. Le nom de domaine dans `sitemap.xml` et `robots.txt`.
8. La balise `google-site-verification`, qui appartient au site d'origine.

### Images et projets

Ajoutez vos images dans `assets/images/` et `assets/images/projects/`. Modifiez ensuite les chemins et les textes alternatifs des balises `<img>` dans les pages HTML.

Pour créer un nouveau projet, dupliquez une section de projet existante dans `pages/projets.html`, puis remplacez son titre, sa description, ses informations et sa galerie.

### CV

Placez votre propre PDF dans `assets/docs/`, puis mettez à jour tous les liens qui pointent actuellement vers le CV d'origine.

### Vidéo

Placez une vidéo optimisée pour le web dans `assets/videos/`, puis modifiez la balise `<video>` de `pages/projets.html`.

### Formulaire de contact

Le formulaire utilise [FormSubmit](https://formsubmit.co/) pour transmettre les messages sans serveur ni base de données. Remplacez l'adresse de destination dans `pages/contact.html`. Lors du premier envoi, FormSubmit transmet un courriel d'activation à cette nouvelle adresse.

## Déploiement sur GitHub Pages

1. Créez un dépôt GitHub ou utilisez un dépôt nommé `votre-identifiant.github.io`.
2. Envoyez les fichiers personnalisés sur la branche `main`.
3. Dans GitHub, ouvrez `Settings`, puis `Pages`.
4. Choisissez `Deploy from a branch`, la branche `main` et le dossier `/ (root)`.
5. Enregistrez et attendez la publication du site.

Pour un dépôt nommé `votre-identifiant.github.io`, l'adresse sera `https://votre-identifiant.github.io/`. Pour un autre nom de dépôt, elle sera généralement `https://votre-identifiant.github.io/nom-du-depot/` et les chemins absolus devront être vérifiés.

Le même projet peut également être déployé sur Netlify, Vercel ou tout hébergeur de fichiers statiques.

## Référencement

Après le déploiement :

1. Ajoutez le domaine dans Google Search Console.
2. Remplacez la balise de vérification par celle fournie pour votre domaine.
3. Soumettez l'adresse de votre `sitemap.xml`.
4. Demandez l'indexation de la page d'accueil et des pages principales.

## Licence

Le code source est distribué sous [licence MIT](LICENSE).

Les photos, vidéos, documents, données personnelles, nom et représentation d'El Rwaba Victoire sont exclus de cette licence et restent protégés. Consultez [ASSETS_NOTICE.md](ASSETS_NOTICE.md).
