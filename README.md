# Portfolio sur GitHub Pages

GitHub Pages héberge le site statique. Le formulaire de contact utilise Formspree pour recevoir les messages : les données envoyées comprennent le nom, l’adresse e-mail, le sujet et le message. Elles sont consultables dans la boîte de réception Formspree du propriétaire du formulaire.

## Configurer le formulaire

1. Créez un compte sur [Formspree](https://formspree.io/) et un nouveau formulaire.
2. Copiez son identifiant depuis l’URL fournie (la partie après `/f/`).
3. Dans `index.html`, remplacez `REMPLACER_PAR_ID` dans l’attribut `action` du formulaire par cet identifiant.
4. Publiez le changement sur GitHub Pages et envoyez un message de test.

L’identifiant du formulaire est public et peut figurer dans le site. Ne mettez jamais de clé privée ou de jeton API dans le code côté navigateur. Consultez la politique de confidentialité et les paramètres de conservation de Formspree avant d’y collecter des données personnelles.

Pour activer GitHub Pages, ouvrez **Settings → Pages** dans le dépôt et choisissez la branche et le dossier contenant `index.html`.
