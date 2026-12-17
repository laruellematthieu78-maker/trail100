# Trail 100 km

Plan d’entraînement de 35 semaines pour la **MXTREME** du Montreux Trail Festival : 102 km et 7 000 m D+, prévue le samedi 24 juillet 2027 (date pas encore officielle).

L’appli tient en une seule page, sans serveur. Elle marche sur iPhone, Android et ordinateur, même hors ligne.

## Ce qu’elle contient

- Le plan semaine par semaine, en 5 phases : Base, Développement, Spécifique trail, Pic, Affûtage.
- Chaque séance de tapis, de piste ou de côtes est détaillée étape par étape : vitesse en km/h, allure, distance estimée et temps, plus la pente sur le tapis. Les transitions de 15 s du tapis sont comptées.
- Toutes les vitesses et allures se recalculent avec la VMA (réglage dans Repères).
- Un minuteur pour les séances de tapis, de piste et de côtes : il enchaîne échauffement, efforts, récups et retour au calme, en plein écran avec une couleur par étape. Avant chaque changement, il fait 3 bips courts puis un long, et annonce l’étape à voix haute. Sur Android, il fait aussi vibrer le téléphone ; sur iPhone, Safari ne permet pas aux sites de faire vibrer. L’écran reste allumé pendant la séance. Si l’appli est fermée en cours de route, la séance reprend là où elle en est.
- La saisie des activités faites (durée, distance, D+, ressenti, lien Strava), avec import d’une capture d’écran Strava ou de montre, lue directement sur le téléphone, ou d’un fichier GPX.
- Les anneaux de progression et le volume par semaine.

## L’installer sur iPhone

1. Ouvre l’appli dans Safari.
2. Touche le bouton Partager, puis « Sur l’écran d’accueil ».

Elle s’ouvre alors en plein écran, comme une app.

## Où sont tes données

Ta progression reste dans le navigateur de l’appareil, elle n’est envoyée nulle part. Elle n’est donc pas partagée entre ton téléphone et ton ordinateur.

Dans Repères → Réglages :

- **Exporter une sauvegarde** crée un fichier `.json` avec toute ta progression.
- **Importer une sauvegarde** la recharge, sur le même appareil ou sur un autre.
- **Lien d’import** : colle un lien d’import pour charger une progression d’un coup. Sur iPhone, fais-le dans l’appli ouverte depuis l’écran d’accueil, qui ne partage pas ses données avec Safari.

Exporte une sauvegarde de temps en temps : si tu effaces les données de Safari, la progression part avec.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `index.html` | toute l’appli (plan, calculs, affichage) |
| `app.webmanifest` | nom et icônes pour l’installation |
| `sw.js` | cache pour l’usage hors ligne |
| `icons/` | icônes de l’appli |
| `ocr/` | lecteur de captures (tesseract.js), chargé seulement à l’import d’une capture |

Pour publier une nouvelle version, remplace `index.html`. Les appareils la téléchargent en arrière-plan et l’affichent à l’ouverture suivante.
