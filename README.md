# Site Label Musique

Ce projet est un site web dynamique pour un label de musique, développé en **PHP** natif.

## ⚠️ Pourquoi ça ne marche pas sur GitHub Pages ?
GitHub Pages ne supporte que les sites **statiques** (HTML/CSS/JS).
Ce site utilise **PHP** et une base de données **MySQL**, il a donc besoin d'un serveur (comme XAMPP ou un hébergeur web) pour fonctionner.

## 🚀 Comment l'installer ?

### 1. En local (sur votre ordinateur)
1. Installez **XAMPP** (ou WAMP/MAMP).
2. Placez les fichiers dans le dossier `htdocs` (ex: `C:\xampp\htdocs\mon_site`).
3. Lancez **Apache** et **MySQL** via le panneau XAMPP.
4. Ouvrez votre navigateur sur `http://localhost/mon_site/install.php` pour créer la base de données automatiquement.
5. Le site est ensuite accessible sur `http://localhost/mon_site/`.

### 2. En ligne (Hébergement)
Vous devez choisir un hébergeur supportant **PHP et MySQL** (ex: AlwaysData, InfinityFree, OVH...).
1. Envoyez les fichiers via FTP (FileZilla).
2. Créez la base de données chez l'hébergeur et importez les tables (ou adaptez le fichier `install.php`).
3. Modifiez les identifiants de connexion (`$host`, `$username`, `$password`) dans `index.php` et `admin.php`.