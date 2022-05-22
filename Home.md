# Welcome to the Projet-Springfield wiki!

figma : https://www.figma.com/file/KNyuSzFs1RheFLyQprCK7S/Project-Springfield?node-id=0%3A1

Fonctionne avec Docker (ou sans).

L'index de la page dans : "project/www/index.php".

Mot de passe des utilisateurs : "secret" (ne pas conserver ce mot de passe sur un serveur en ligne).

Logins des utilisateurs par défaut : root, Homer, Skinner, Burns, Krusty, Szyslak, Bart, Quimby

## **(Avec Docker)**

$ ./install.sh

Page web : http://localhost:88/index.php

PhpMyAdmin : http://localhost:8086/

MailHog(email) : http://localhost:8031/

## **(Sans Docker)**

### 1. Configuration de base : 

-> $ cp -R config/img/ project/www/data/

-> $ cp config/sgbd_config.php project/www/src/config/

-> $ cp config/config.php project/www/src/config/

Modifier les fichiers de configuration.

### 2. Pour la base de données, il faut installer les fichiers (dans l'ordre):

-> config/0001-springfield.sql

-> config/0002-springfield.sql

-> config/0003-springfield.sql

-> config/0004-springfield.sql

-> config/0005-springfield.sql

-> config/0006-springfield.sql


