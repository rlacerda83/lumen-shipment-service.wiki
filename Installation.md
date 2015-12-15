### Clone the repository and run composer install!

```
git clone https://github.com/rlacerda83/lumen-shipment-service.git
```

```
composer install
```

### Run migrations
```bash
- php artisan migrate:install
- php artisan migrate
```

### Seed database
```bash
- php artisan db:seed
```

### Cache
This package uses the Elocache, so you will need memcached or Redis. See more details at this [link](https://github.com/rlacerda83/lumem-elocache/wiki).

### Virtual host
Setup the virtual host:
- [NGINX] (http://laravel-recipes.com/recipes/26/creating-a-nginx-virtualhost)
- [Apache] (http://laravel-recipes.com/recipes/25/creating-an-apache-virtualhost)

[Configuration →](https://github.com/rlacerda83/lumen-shipment-service/wiki/Configuration)