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

[Configuration →](https://github.com/rlacerda83/lumen-shipment-service/wiki/Configuration)