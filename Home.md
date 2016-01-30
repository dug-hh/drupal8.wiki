Welcome to the drupal8 wiki!

Documentation about the drupal8 Installation during the Drupal 8 Sprint Day


     =========

# Lokale Drupal Installation


Installieren einer kompakten Drupal-Umgebung auf dem lokalen Rechner (Mac) mit

Server, Datenbank, 


Vorraussetzungen:
 
 Versionskontrolle (git), Installationsmanager (Composer)
 

- Git installieren

[- git installieren](https://git-scm.com/book/de/v1/Los-geht%E2%80%99s-Git-installieren)


- Composer installieren mit
<source lang="bash">
curl -sS https://getcomposer.org/installer | php
mv {where composer ist downloaded to} /usr/local/bin/composer
</source>

- Clone Event-Manager von bit https://bitbucket.org/comm-press/
<source lang="bash"> 
git clone https://bitbucket.org/comm-press/environment-manager-cli.git
</source>

- Composer Update
composer update