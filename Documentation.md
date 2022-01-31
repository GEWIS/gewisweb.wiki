# Gewisweb
All documentation is automatically collected from comments in the code and deployed on [this page](https://gewis.github.io/gewisweb/).

# Dependencies
The gewisweb project has several dependencies which can be found in [composer.json](https://github.com/GEWIS/gewisweb/blob/master/composer.json) and [package.json](https://github.com/GEWIS/gewisweb/blob/master/package.json).

Most prominently we make use of the following dependencies:
 - [PHP](https://www.php.net/manual/en/) for the complete back-end
 - [Laminas MVC Framework](https://docs.laminas.dev/mvc/) for handling HTTP requests
 - [Laminas Components](https://docs.laminas.dev/components/) for useful features to complement the framework
 - [Doctrine ORM](https://www.doctrine-project.org/projects/orm.html) for managing database schemas and querying the database
 - [NGINX](http://nginx.org/en/docs/) as a proxy for the php-fpm instance and serving static files
 - [HTML](https://developer.mozilla.org/en-US/docs/Web/HTML) for creating views (web pages)
 - [JavaScript](https://developer.mozilla.org/en-US/docs/Web/javascript) for adding functionalities to these pages
 - [Bootstrap](https://getbootstrap.com/docs/3.4/) for making our website beautiful
 - [Docker](https://docs.docker.com/engine/reference/builder/) and [Docker Compose](https://docs.docker.com/compose/compose-file/compose-file-v3/) for deploying everything