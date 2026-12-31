# API du Tableau pèriodique des éléments

- Projet : Mise en place d'une plateforme de partage d'informations sur le tableau périodique des éléments.  
- Visualisation : Affichage du tableau périodique avec différents filtres interactifs et définitions associées.  

- Détails des éléments : Présentation complète des informations et descriptions spécifiques pour chaque élément, incluant actuellement vingt-huit caractéristiques dans la fiche technique. Ce nombre augmentera progressivement.  

- Back-office utilisateur : Accès aux données du tableau ainsi qu'à la documentation de l'API pour la récupération des éléments.  

- Back-office administrateur : Accès aux fonctionnalités utilisateur avec, en plus, la possibilité de modifier les éléments et les définitions.

- Back-office super_administrateur : Gestion complète du système et des utilisateurs dont la mise à jour en masse des données en fonction d'une caractéristique spécifique.

- Mise en place de l'API : Requêtes GET, gestion des erreurs, pagination et mise en cache.

Prérequis : PHP 8.4 ou supérieur, Composer et Docker.

Principe d'installation : 

- Clonez le dépôt GitHub sur votre machine locale.
- Le dossier vendor n'est pas inclus dans le dépôt, il est donc nécessaire d'installer les dépendances via Composer. Utiliser la commande "composer install".
- Dupliquez le fichier .env en créant un fichier .env.local, puis configurez la variable DATABASE_URL avec les informations de connexion à la base de données fournies par le service `database` du docker-compose.yml, par exemple : `DATABASE_URL="mysql://root:root@127.0.0.1:3306/apiperiodictable?serverVersion=8.0&charset=utf8mb4"`.
- Démarrez la base de données via Docker avec la commande "docker compose up -d".
- Importez les tables et les données initiales, uniquement sur une base neuve (attention : l'import remplace les tables existantes). Lancez "docker compose cp mendeleievtable.sql database:/tmp/dump.sql", puis "docker compose exec database mysql -uroot -p --default-character-set=utf8mb4 apiperiodictable -e 'source /tmp/dump.sql'" et saisissez le mot de passe root défini dans docker-compose.yml.
- Appliquez les migrations Doctrine avec la commande "php bin/console doctrine:migrations:migrate".
- Lancez le serveur local avec la commande "symfony server:start" (ou "php -S 127.0.0.1:8000 -t public").

Dernière mise à jour : 31/12/2026

