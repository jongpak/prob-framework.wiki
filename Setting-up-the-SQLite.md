Insert following in config/db.php:

```php
'connections' =>  [
    'sqlite' => [
        'driver'    => 'pdo_sqlite',
        'user'      => 'username',
        'passwrod'  => 'password',
        'path'      => 'path/db.sqlite',
        'memory'    => false
    ]
]
```