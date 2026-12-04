# architechfr.github.io

Racine du site GitHub Pages d'ARCHI-TECH-FR.

- `.well-known/assetlinks.json` : vérification du lien entre l'appli Android Templum et le site
  (à remplir avec le nom du paquet et l'empreinte SHA-256 de la clé de signature, au moment de l'emballage).
- `index.html` : renvoie vers Templum (architechfr.github.io/Templum/).
- `.nojekyll` : sans lui, GitHub Pages ignorerait le dossier `.well-known`.
