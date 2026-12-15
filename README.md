# MAISON BARBER

Site vitrine **fictif**, créé comme démonstration commerciale d'un barbershop haut de gamme à Genève. Le salon, l'équipe, les coordonnées, les tarifs et les horaires sont inventés. Les photographies sont des images d'illustration prises dans d'autres établissements.

## Aperçu et fonctionnalités

- Page d'accueil, présentation du concept, prestations en CHF, galerie et informations pratiques.
- Navigation adaptée aux ordinateurs, tablettes et téléphones.
- Fenêtre de réservation **simulée** : aucun créneau n'est réservé.
- Formulaire de contact **simulé** : aucune donnée n'est envoyée ni enregistrée. Utilisez uniquement des informations fictives pour le tester.

## Ouvrir le site sur son ordinateur

Dans ce dossier, double-cliquez sur `Ouvrir le site.cmd` (Windows). Vous pouvez aussi ouvrir `index.html` dans Chrome ou Edge avec **Ctrl + O**. Les images fonctionnent hors ligne ; les polices chargées depuis Google Fonts nécessitent une connexion. Des polices de remplacement sont prévues.

## Structure du projet

| Élément | Rôle |
| --- | --- |
| `index.html` | Contenu et structure de la page |
| `style.css` | Apparence et adaptation aux écrans |
| `script.js` | Menu, animations, réservation et formulaire simulés |
| `favicon.svg` | Icône MB de l'onglet |
| `images/` | Six photographies WebP locales |
| `SOURCES-PHOTOS.md` | Crédits et vérification des licences des photos |
| `.nojekyll` | Sert les fichiers tels quels sur GitHub Pages |

Le fichier `.gitignore` écarte les sauvegardes et outils locaux lors d'un envoi avec Git. Il ne filtre **pas** une sélection manuelle de fichiers dans le navigateur GitHub.

## Droits des images et des polices

Les six photos ont été vérifiées sur leurs [pages sources individuelles](SOURCES-PHOTOS.md). Elles indiquent une utilisation sous [licence Unsplash](https://unsplash.com/license), qui permet l'usage commercial gratuit. Les autorisations particulières des personnes, marques et lieux visibles ne sont pas attestées par ces pages. Pour un vrai salon, il faut remplacer ces images par des photos autorisées du client.

Les polices [DM Sans](https://github.com/google/fonts/blob/main/ofl/dmsans/OFL.txt) et [Playfair Display](https://github.com/google/fonts/blob/main/ofl/playfairdisplay/OFL.txt) sont distribuées sous **SIL Open Font License 1.1**, qui autorise leur usage commercial. Elles sont chargées via Google Fonts ; aucun fichier de police n'est redistribué dans ce dépôt.

## Publier sur GitHub Pages — uniquement quand vous le déciderez

GitHub Pages héberge gratuitement un site statique dans un **dépôt public** avec GitHub Free. Un dépôt public et son site sont visibles par tous. Ce projet n'a pas été envoyé sur GitHub ni publié.

1. Connectez-vous sur [github.com](https://github.com). Si vous n'avez pas de compte, créez-en un gratuitement.
2. Cliquez sur **+** en haut à droite, puis **New repository**. Nommez le dépôt `maison-barber-demo`, choisissez **Public**, puis cliquez sur **Create repository**. Vous pouvez laisser la case d'ajout automatique d'un README désactivée, puisque celui-ci existe déjà.
3. Dans le dépôt, choisissez **Add file → Upload files**. Depuis ce dossier local, sélectionnez **uniquement** `index.html`, `style.css`, `script.js`, `favicon.svg`, `README.md`, `SOURCES-PHOTOS.md`, `.nojekyll` et le dossier `images` avec ses six fichiers `.webp`. Vérifiez que `index.html` est à la racine et que les images se trouvent sous `images/`.
4. **N'envoyez pas** `sauvegarde-avant-optimisation-2026-12-15.zip`, `Ouvrir le site.cmd`, `verification.js` ni `RAPPORT-VERIFICATION.md`. En bas de la page GitHub, inscrivez par exemple « Ajout du site de démonstration » puis validez avec **Commit changes**.
5. Ouvrez **Settings → Pages** dans le dépôt. Sous **Build and deployment**, choisissez **Deploy from a branch**. Sélectionnez la branche **main**, puis le dossier **/(root)** et cliquez sur **Save**.
6. Après le déploiement, GitHub affichera une adresse du type `https://VOTRE-NOM.github.io/maison-barber-demo/`. Ouvrez-la et vérifiez les photos, le menu, les tarifs et le formulaire. Si la page n'apparaît pas immédiatement, consultez **Actions** dans le dépôt pour voir l'état du déploiement.

Ces étapes correspondent à la documentation officielle : [création d'un dépôt](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository), [envoi de fichiers](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository), [configuration de Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Modifier et vérifier

Ouvrez `index.html` pour changer les textes, `style.css` pour changer l'apparence et `script.js` pour voir les interactions. Enregistrez, puis actualisez le navigateur avec **Ctrl + R**. Si Node.js est installé, `node --check script.js` et `node verification.js` exécutent les contrôles techniques locaux. Node.js n'est pas nécessaire pour consulter ou publier le site.
