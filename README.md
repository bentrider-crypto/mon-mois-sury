# Mon mois (Sury-le-Comtal)

Application web (PWA) pour aider au quotidien : **courses, argent, papiers, parler à quelqu'un**.  
Spécialisée pour **Sury-le-Comtal (Loire)** (ex. contacts CCAS et France Services locaux).

Conçue pour être respectueuse et rassurante : textes grands, voix (vitesse réglable), un seul geste par écran, aucun compte, aucune donnée envoyée, aucun jugement.

![Sury-le-Comtal](sury.jpg)

## Captures

![Ma liste](ma_liste.jpg)
![Mon total — récapitulatif des courses](mon-total.jpg)

## Fonctionnalités
- **Mes courses** : choix du budget, produits illustrés, liste avec total, barre « il te reste / il manque », récapitulatif de caisse, écoute vocale et envoi de la liste.
- **Mon argent** : argent qui reste, jours qui restent, calcul « tu peux dépenser par jour », résultat lu à voix haute.
- **Mes papiers** : photos des papiers gardées dans le téléphone, ajoutées un par un.
- **Parler à quelqu'un** : contacts locaux (CCAS de Sury-le-Comtal, France Services…), numéros à appeler et phrase à dire, écoutable.
- **Voix lente** : réglage de la vitesse de lecture, mémorisé sur le téléphone.

L'application fonctionne hors-ligne dans le navigateur (rien n'est envoyé, tout reste dans le téléphone) et peut être installée sur l'écran d'accueil (PWA : `manifest.webmanifest` + `sw.js`).

## Utilisation
- Version d'origine en ligne : https://belles-salamandres.netlify.app/
- En local : ouvrir `index.html`, ou servir le dossier :
  ```
  python3 -m http.server 8000 --bind 0.0.0.0
  ```
  puis `http://localhost:8000` (ou `http://<IP-du-PC>:8000` depuis le téléphone sur le même Wi-Fi).

## Fichiers
- `index.html` — application (HTML/CSS/JS intégrés)
- `manifest.webmanifest` — manifeste PWA
- `sw.js` — service worker (cache hors-ligne)
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` — icônes
- `sury.jpg` — photo de Sury-le-Comtal
- `ma_liste.jpg`, `mon-total.jpg` — captures de l'écran des courses

## Origine
Sauvegarde reconstituée depuis le déploiement Netlify (`belles-salamandres`, équipe `franck-ety`), puis améliorée sur GitHub.
