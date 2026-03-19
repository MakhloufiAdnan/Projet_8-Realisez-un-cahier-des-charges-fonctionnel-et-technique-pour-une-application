# Projet 8 — Réalisez un cahier des charges fonctionnel et technique pour une application

## Mise en place de l'environnement de développement

### Initialisation de la base de données
Télécharger MySQL 8.

Créer un utilisateur.

Créer une nouvelle base de données nommée `livrai`.

Appliquer le script SQL `db/init-script.sql`.

### Lancement du serveur
Télécharger Eclipse (un JDK > 6 est nécessaire).

Importer le projet Maven dans Eclipse.

Télécharger Tomcat 8.5 et l'ajouter à la vue **Server** d'Eclipse.

Ajouter le projet `app` au serveur.

Modifier le fichier `AbstractDao.java` et ajuster le port, le username et le password de votre base de données.

Lancer le serveur.

Visiter l'URL : `localhost:8080/app`

### 1ère connexion
Il est nécessaire de créer un utilisateur admin en base :

```sql
INSERT INTO user (email, name, password, admin) VALUES
  ('<email>', 'Livrai', '<password>', TRUE);