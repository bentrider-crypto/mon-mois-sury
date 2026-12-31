# Mon mois (Sury-le-Comtal)

Application web (PWA) simple pour aider les personnes en difficulté avec la lecture et le calcul à gérer leur quotidien : **courses, argent, papiers, aide**.  
Spécialisée pour **Sury-le-Comtal (Loire)** (ex. contact CCAS local).

![Sury-le-Comtal](sury.jpg)

## Fonctionnalités
- **Mon argent** : saisie du budget restant, du nombre de jours, calcul « combien par jour ».
- **Mes courses** : aide aux courses.
- **Mes papiers** : rappels/repères administratifs (attestation d'adresse, CAF, etc.).
- **Besoin d'aide** : contacts utiles (dont CCAS de Sury-le-Comtal).

L'application fonctionne en local dans le navigateur (rien n'est envoyé, données sur le téléphone) et peut être installée sur l'écran d'accueil (PWA : `manifest.webmanifest` + `sw.js`).

## Utilisation
- En ligne : https://belles-salamandres.netlify.app/
- En local : ouvrir `index.html` dans un navigateur, ou servir le dossier via un petit serveur statique.

## Fichiers
- `index.html` — application (HTML/CSS/JS intégrés)
- `manifest.webmanifest` — manifeste PWA
- `sw.js` — service worker (cache hors-ligne)
- `icon-192.png` — icône
- `sury.jpg` — photo de Sury-le-Comtal

## Sauvegarde / origine
Sauvegarde reconstituée depuis le déploiement Netlify (`belles-salamandres`, équipe `franck-ety`).
