# MongoDB-File-Sharing-System
Application web de partage de fichiers volumineux avec Node.js, Express et MongoDB GridFS : autorisations, liens par e-mail et suppression automatique après 24 h.
File Sharing – Application web de partage de fichiers (MongoDB GridFS / Node.js)

# File Sharing – Application web de partage de fichiers (MongoDB GridFS / Node.js)

Application web de transfert et de partage de fichiers volumineux (plus de 16 Mo), développée avec **Node.js**, **Express** et **MongoDB (GridFS)**. Projet réalisé dans le cadre du module **SQL / NoSQL**.

> Démo en ligne : [à compléter après le déploiement](#)

## Fonctionnalités

- Inscription, connexion et déconnexion (JWT, mots de passe hachés avec bcrypt)
- Rôles : administrateur et utilisateur
- Upload de fichiers volumineux avec Multer, stockés dans MongoDB via GridFS
- Téléchargement en streaming
- Partage avec autorisations : fichier privé, partagé avec certains utilisateurs, ou accessible par lien
- Envoi du lien de téléchargement par e-mail (Nodemailer)
- Suppression automatique des fichiers de plus de 24 heures (node-cron)
- Espace d'administration : supervision des utilisateurs et des fichiers

## Technologies

| Couche | Outils |
|---|---|
| Backend | Node.js, Express |
| Base de données | MongoDB Atlas, Mongoose, GridFS |
| Upload | Multer |
| E-mail | Nodemailer |
| Planification | node-cron |
| Sécurité | JWT, bcrypt, helmet, express-rate-limit |
| Déploiement | Heroku (ou Render) |

## Prérequis

- Node.js 18 ou plus récent
- Un compte MongoDB Atlas (ou MongoDB en local)
- Un compte SMTP pour l'envoi d'e-mails (Gmail, Mailtrap...)

## Installation

```bash
git clone https://github.com/<votre-compte>/file-sharing-mongodb.git
cd file-sharing-mongodb
npm install
cp .env.example .env
# puis remplir les valeurs dans .env
npm start
```

L'application est accessible sur `http://localhost:3000`.

## Pourquoi GridFS ?

MongoDB limite la taille d'un document BSON à 16 Mo. GridFS découpe chaque fichier en morceaux (chunks de 255 Ko) stockés dans `fs.chunks`, et garde ses métadonnées dans `fs.files`. Cela permet de stocker des fichiers de n'importe quelle taille et de les lire en streaming.

## Équipe

- Mustapha
- Oumaima
- Tarik
- Hiba

Encadrant :Mr.Younes REGERAGUI

## Documentation

- Rapport de conception et cahier des charges : [lien à compléter]
- Diagrammes UML : dossier `docs/` (à compléter)

## Licence

Projet académique. Licence MIT.
