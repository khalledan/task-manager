# Task Manager • PHP et MySQL

Chaque utilisateur dispose de sa propre liste de tâches en arabe. Une tâche contient un titre, une description facultative et un état. Un clic permet de passer de « en attente » à « terminée » ou de rouvrir la tâche.

## Installation locale

Avec PHP 8, PDO MySQL et un serveur MySQL local, exécutez ces commandes dans le terminal.

```bash
git clone https://github.com/khalledan/task-manager.git
cd task-manager
```

Dans phpMyAdmin, exécutez le SQL suivant sur une installation de développement neuve. Le nom `taskss_manager` correspond à [config/database.php](config/database.php).

```sql
CREATE DATABASE taskss_manager CHARACTER SET utf8mb4;
USE taskss_manager;
CREATE TABLE users (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(100) NOT NULL,
  email VARCHAR(254) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL
);
CREATE TABLE tasks (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  user_id INT UNSIGNED NOT NULL,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  status ENUM('pending','completed') NOT NULL DEFAULT 'pending',
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);
```

Vérifiez les paramètres de connexion locaux sans publier d’identifiants. Depuis le dossier du projet, lancez `php -S 127.0.0.1:8080` et ouvrez [le formulaire d’inscription](http://127.0.0.1:8080/auth/register.php).

## Vérification manuelle

1. Créez un compte de test, connectez-vous et ajoutez une tâche.
2. Marquez-la comme terminée puis rechargez la page.
3. Déconnectez-vous et créez un second compte. Sa liste doit être vide.
4. Revenez au premier compte et supprimez la tâche.

[Inscription](auth/register.php) · [Connexion](auth/login.php) · [Tableau de bord](index.php)
