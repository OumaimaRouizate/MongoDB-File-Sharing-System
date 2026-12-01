# 5.2.2 Collections MongoDB

Le modèle tient en quatre collections : `users` et `shares` (Mongoose), `fs.files` et `fs.chunks` (GridFS).

## Collection `users`

| Champ | Type | Contraintes |
| --- | --- | --- |
| _id | ObjectId | Clé primaire, générée par MongoDB |
| nom | String | Requis |
| email | String | Requis, unique, converti en minuscules |
| motDePasse | String | Requis, hash bcrypt (jamais le mot de passe en clair) |
| role | String | `admin` ou `user`, défaut `user` |
| createdAt | Date | Date de création |

```js
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  nom: { type: String, required: true, trim: true },
  email: { type: String, required: true, unique: true, lowercase: true, trim: true },
  motDePasse: { type: String, required: true, select: false },
  role: { type: String, enum: ['admin', 'user'], default: 'user' }
}, { timestamps: { createdAt: true, updatedAt: false } });

module.exports = mongoose.model('User', userSchema);
```

## Collections GridFS `fs.files` et `fs.chunks`

Ces deux collections sont créées automatiquement par le driver au premier upload. Le bucket par défaut s'appelle `fs`. Le champ libre `metadata` reçoit nos informations métier.

| Collection | Champ | Type | Rôle |
| --- | --- | --- | --- |
| fs.files | _id | ObjectId | Identifiant du fichier |
| fs.files | filename | String | Nom d'origine |
| fs.files | length | Number | Taille totale en octets |
| fs.files | chunkSize | Number | Taille d'un chunk : 261 120 octets (255 Ko) par défaut |
| fs.files | uploadDate | Date | Date de fin d'upload, fixée par le driver |
| fs.files | metadata.ownerId | ObjectId | Propriétaire (référence vers `users`) |
| fs.files | metadata.contentType | String | Type MIME |
| fs.files | metadata.expiresAt | Date | Date d'expiration : upload + 24 h |
| fs.chunks | _id | ObjectId | Identifiant du chunk |
| fs.chunks | files_id | ObjectId | Référence vers `fs.files._id` |
| fs.chunks | n | Number | Numéro d'ordre du chunk, à partir de 0 |
| fs.chunks | data | Binary | Contenu du chunk |

Exemple : un fichier de 52 428 800 octets (50 Mo) donne 201 chunks, numérotés de 0 à 200, car 52 428 800 / 261 120 ≈ 200,8.

```js
// Document de fs.files
{
  _id: ObjectId('665f1c2a9b1e8a0012a4b101'),
  filename: 'rapport.pdf',
  length: 52428800,
  chunkSize: 261120,
  uploadDate: ISODate('2026-11-29T10:05:00Z'),
  metadata: {
    ownerId: ObjectId('665f1c2a9b1e8a0012a4b001'),
    contentType: 'application/pdf',
    expiresAt: ISODate('2026-11-30T10:05:00Z')
  }
}
```

## Collection `shares`

| Champ | Type | Contraintes |
| --- | --- | --- |
| _id | ObjectId | Clé primaire |
| fileId | ObjectId | Requis, référence vers `fs.files._id` |
| ownerId | ObjectId | Requis, référence vers `users._id` |
| sharedWith | [ObjectId] | Utilisateurs autorisés ; vide si le partage se fait seulement par lien |
| token | String | Requis, unique, généré par `crypto.randomBytes(32).toString('hex')` |
| permissions | String | `read` |
| expiresAt | Date | Requis, base de l'index TTL |
| createdAt | Date | Date de création |

```js
const mongoose = require('mongoose');

const shareSchema = new mongoose.Schema({
  fileId: { type: mongoose.Schema.Types.ObjectId, required: true },
  ownerId: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  sharedWith: [{ type: mongoose.Schema.Types.ObjectId, ref: 'User' }],
  token: { type: String, required: true, unique: true },
  permissions: { type: String, enum: ['read'], default: 'read' },
  expiresAt: { type: Date, required: true }
}, { timestamps: { createdAt: true, updatedAt: false } });

shareSchema.index({ expiresAt: 1 }, { expireAfterSeconds: 0 });
shareSchema.index({ sharedWith: 1 });
shareSchema.index({ fileId: 1 });

module.exports = mongoose.model('Share', shareSchema);
```

`fileId` n'a pas de `ref` Mongoose : `fs.files` n'est pas un modèle Mongoose, donc `populate` ne fonctionne pas. On utilise `$lookup` (voir 5.2.3).
