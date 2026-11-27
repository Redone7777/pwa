# Université Lumen — PWA de démonstration

Portail étudiant mobile (université et données fictives).

## Fichiers
- `index.html` : l'appli (accueil, carte, informations, inscriptions, paramètres), navigation par `#hash`
- `manifest.webmanifest` : nom, couleurs, icônes, mode `standalone`
- `sw.js` : service worker (cache d'abord → fonctionne hors ligne)
- `icons/` : icônes 192, 512 et maskable

## Lancer en local
```bash
cd pwa
python3 -m http.server 8080
# ouvrir http://localhost:8080
```
Le service worker exige `localhost` ou HTTPS.

## Installer sur iPhone
Héberger le dossier en HTTPS (GitHub Pages, Netlify, Vercel…), l'ouvrir dans Safari,
puis Partager → « Sur l'écran d'accueil ».

## Personnaliser
Les données fictives sont dans l'objet `D` au début du `<script>` d'`index.html`.
Les couleurs sont dans les variables CSS `:root` (`--top`, `--bg`, `--gold`).
