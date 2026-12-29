# Leitmotiv 4e A · version élève

Site de la séquence « Musique et leitmotiv » pour les élèves, à héberger sur GitHub Pages.

## Contenu

- `index.html` : la page entière (styles et code compris).
- `video/capsule.mp4` : la capsule « Le rôle de la musique de film ».
- `audio/` : un extrait de 20 secondes de chacun des huit leitmotivs étudiés et de « La Seine » (au plus 30 secondes et moins d'un dixième de l'œuvre, comme le prévoient les accords sur l'exception pédagogique). Le thème de l'évaluation n'y est pas, volontairement.

## Ajouter les paroles de « La Seine »

1. Ouvrez `index.html` dans un éditeur de texte (sur GitHub : le crayon « Edit this file »).
2. Cherchez `À COMPLÉTER` (Ctrl+F). Vous trouvez ce bloc :

   ```js
   const PAROLES={
    1:``, // Séance 1 : couplet 1
    2:``, // Séance 2 : refrain
    3:``, // Séance 3 : couplet 2 et pont
    4:``, // Séance 4 : la chanson en entier
    5:``  // Séance 5 : la chanson en entier
   };
   ```

3. Collez les paroles **entre les deux accents graves** de chaque ligne. Vous pouvez aller à la ligne normalement, les retours à la ligne s'affichent tels quels. Les apostrophes ne posent aucun problème.
4. Une ligne laissée vide n'affiche rien. Les paroles de la ligne 4 apparaissent aussi sur la page d'accueil, dans « Les paroles ».

## Les lecteurs audio

Les extraits sont déjà branchés : sur l'accueil (« Réécouter les leitmotivs »), sur les diapositives d'écoute et sur les diapositives de chant. Pour retirer le lecteur de « La Seine », remplacez `const AUDIO_SEINE='audio/seine.mp3';` par `const AUDIO_SEINE='';`. Pour remplacer un extrait, déposez un autre fichier sous le même nom dans `audio/`, en gardant 30 secondes au maximum.

## Mettre en ligne avec GitHub Pages

1. Créez un dépôt (par exemple `leitmotiv-4e`) et déposez-y tout le contenu de ce dossier, en gardant les sous-dossiers.
2. Dans le dépôt : **Settings → Pages → Build and deployment**, source **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
3. Au bout d'une minute ou deux, le site est en ligne à l'adresse `https://votre-identifiant.github.io/leitmotiv-4e/`.

## Bon à savoir

- Les accords sur l'exception pédagogique prévoient une mise en ligne réservée aux élèves de la classe. Avec un compte gratuit, un site GitHub Pages est public, et un dépôt public est visible par tous : réservez l'accès à la classe (dépôt privé, ENT ou espace protégé).
- GitHub refuse les fichiers de plus de 100 Mo.
- La liste « Je me prépare à l'évaluation » est enregistrée dans le navigateur de chaque élève.
