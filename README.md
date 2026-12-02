<img src=".github/assets/banniere.svg" width="100%" alt="Tricolo. Montre un déchet à la borne, elle allume la bonne couleur : vert pour le recyclage, orange pour le compost, mauve pour la poubelle, rouge pour le reste.">

Tricolo est une borne de tri des déchets. Un Raspberry Pi photographie l'objet, l'IA le classe, puis une LED et un message audio indiquent où le jeter. Un tableau de bord suit les déchets triés et l'état des bacs.

C'est un prototype réalisé en équipe dans un cadre scolaire, ouvert aux contributions.

[Voir le tableau de bord](https://tricolo-frontend.vercel.app) · [L'installer](#installation) · [Contribuer](#contribuer)

## La borne et son tableau de bord

<p>
  <img src=".github/assets/borne.webp" width="36%" alt="La borne Tricolo : une caméra au-dessus d'un plateau blanc où est posé un morceau de carton, avec un haut-parleur à droite">
  <img src=".github/assets/tableau-de-bord.webp" width="50%" alt="Le tableau de bord : 204 déchets triés, répartis entre recyclable, compost, poubelle et autre">
</p>

## Comment ça marche

1. Tu poses un déchet et tu appuies sur le bouton.
2. La borne prend une photo et l'envoie à l'API.
3. Gemini choisit une seule catégorie.
4. La LED s'allume et la borne annonce le bac.
5. Le tableau de bord enregistre le résultat.

| LED | Catégorie | Exemples |
| :-- | :-- | :-- |
| Verte | Recyclage | Papier, carton, canettes, bouteilles |
| Orange | Compost | Restes alimentaires, matières organiques |
| Mauve | Poubelle | Verre cassé, carton sale, emballages de friandises |
| Rouge | Autre | Piles, électronique, ampoules, objets non identifiés |

```mermaid
flowchart LR
    U[Bouton] --> IOT[Raspberry Pi]
    IOT -->|Photo| API[API Node.js]
    API -->|Image| AI[Gemini]
    AI -->|Catégorie| API
    API --> DB[(MongoDB)]
    API -->|Catégorie| IOT
    IOT --> F[LED et audio]
    API --> FE[Tableau de bord]
```

## Les trois modules

Ce dépôt rassemble trois sous-modules Git.

| Module | Rôle | Technologies |
| :-- | :-- | :-- |
| [Tricolo_IoT](https://github.com/Andylamothe/Tricolo_IoT) | Bouton, caméra, LED et messages audio | Python, gpiozero, Picamera2 |
| [Tricolo_Backend](https://github.com/Andylamothe/Tricolo_Backend) | API, authentification, classement par IA et statistiques | TypeScript, Express 5, MongoDB |
| [Tricolo_frontend](https://github.com/Andylamothe/Tricolo_frontend) | Tableau de bord et administration | React 19, Vite 7 |

## Installation

Il te faut Node.js 20.19+ ou 22.12+, une base MongoDB et une clé d'API Gemini.

```bash
git clone --recurse-submodules https://github.com/Andylamothe/Tricolo.git
cd Tricolo
```

### L'API

Crée le fichier `Tricolo_Backend/src/config/env/development.env` avec tes propres valeurs :

```ini
PORT=3000
DB_URI=
JWT_SECRET=
JWT_EXPIRES_IN=
GEMINI_API_KEY=
```

Les variables `SENDGRID_API_KEY` et `SENDGRID_SENDER_EMAIL` servent aux courriels de notification. Lance ensuite l'API :

```bash
cd Tricolo_Backend
npm install
npm run dev
```

La documentation Swagger s'ouvre sur http://localhost:3000/docs.

### Le tableau de bord

```bash
cd Tricolo_frontend
npm install
npm run dev
```

Il s'ouvre sur http://localhost. Par défaut, il appelle l'API hébergée sur Render : remplace cette adresse dans `src` pour utiliser la tienne.

### La borne

Il te faut un Raspberry Pi, une caméra compatible Picamera2, un bouton poussoir, deux LED RGB et un haut-parleur.

```bash
sudo apt install mpg123 python3-picamera2
cd Tricolo_IoT
python3 main.py
```

Avant de lancer la borne, adapte les broches, l'adresse de l'API et les identifiants au début de `main.py`. Le [README du module](https://github.com/Andylamothe/Tricolo_IoT#readme) détaille le matériel et les bibliothèques Python.

## Contribuer

Les corrections, les idées et les retours d'expérience sont les bienvenus. Lis le [guide de contribution](.github/CONTRIBUTING.md), puis [ouvre une issue](https://github.com/Andylamothe/Tricolo/issues) avant un changement important. Pour une faille de sécurité, suis la [politique de sécurité](.github/SECURITY.md).

## Équipe

<img src=".github/assets/equipe.webp" width="60%" alt="Les quatre membres de l'équipe autour de la borne, pendant une démonstration">

Andy Lamothe (mainteneur principal), Samuel Robillard, Bradley Leneus et Alexandre Rusenov.

## Licence

Ce dépôt est sous [licence MIT](LICENSE). Chaque sous-module est un dépôt indépendant : vérifie sa licence avant de réutiliser son code.
