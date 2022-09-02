
I - Pour faire fonctionner le site avec le jeux , mettre absolument à jour se qui est notez ci-dessous !


PHP > **8.1.9**

Symfony CLI version >** 5.4.13 **

Scoop > **v0.2.4**

Composer version > **2.4.0**

faire un : scoop update

cache clear : php bin/console cache:clear

----------------------------------------------------------------------------------------------------------------------------------------------

II - Rajouter dans le fichier my.ini, clic droit laragon > MySQL > my.ini (en-dessous de datadir= "C:/laragon/data/mysql") cette ligne de code :

**sql_mode = "STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION"**


III - Créer un ".env.local" dans le projet symfo - **le nom de la bdd est pixelup** 

DATABASE_URL="mysql://root:motdepasse@127.0.0.1:3306/pixelup?serverVersion=5.7&charset=utf8mb4"

IV - Exécutez dans la console -> **Composer install **

V - Exécutez dans la console -> **php bin/console doctrine:database:create**

VI - Exécutez dans la console -> **php bin/console doctrine:migrations:migrate** (Ajoute toutes les tables nécessaire au bon fonctionnement) 

VII - Optionnel - Exécutez dans la console -> **symfony console doctrine:fixtures:load**  (Permet d'ajouter plein d'utilisateurs fictif)


## Enjoy! :D

