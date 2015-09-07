- Leave your .env file like this:
    ```
    APP_ENV=local
    APP_DEBUG=true
    APP_KEY=key_with_32_characters
    
    APP_LOCALE=en
    APP_FALLBACK_LOCALE=en
    
    DB_CONNECTION=mysql
    DB_HOST=your_host
    DB_PORT=3306
    DB_DATABASE=your_database
    DB_USERNAME=your_username
    DB_PASSWORD=you_password
    
    CACHE_DRIVER=memcached
    SESSION_DRIVER=cookie
    QUEUE_DRIVER=database
    
    # SHIPMENT CONFIGURARION
    SHIPMENT_WEIGHT_UNIT=KG
    SHIPMENT_DIMENSION_UNIT=CM
    SHIPMENT_CURRENCY_CODE=BRL
    SHIPMENT_EMAIL_TRACKING_NUMBER=true
    
    SHIPMENT_FROM_NAME=name
    SHIPMENT_FROM_PHONE=
    SHIPMENT_FROM_EMAIL=email
    SHIPMENT_FROM_ADDRESS1=
    SHIPMENT_FROM_CITY=São Paulo
    SHIPMENT_FROM_STATE=SP
    SHIPMENT_FROM_POSTAL_CODE=05346000
    SHIPMENT_FROM_COUNTRY_CODE=BR
    
    # API CONFIGURATION
    API_VENDOR=app
    API_PREFIX=api
    API_VERSION=v1
    API_NAME=Shipment
    API_CONDITIONAL_REQUEST=false
    API_STRICT=false
    API_DEFAULT_FORMAT=json
    API_DEBUG=false
    ```

[← Installation](https://github.com/rlacerda83/lumen-shipment-service/wiki/Installation) | [Companies Management →](https://github.com/rlacerda83/lumen-shipment-service/wiki/Companies Management)