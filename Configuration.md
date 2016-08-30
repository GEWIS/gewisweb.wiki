Configuration for emails
------------------------

Edit `config/autoload/local.php` and configure the email, using a ZF2 email
transport. By default, it uses the `File` transport to put email into the
`data/mail/` folder. On the GEWIS server, the following configuration should
actually send emails to people:

```php
'email' => [
    'transport' => 'Smtp',
    'options' => [
        'name' => 'gewis.nl',
        'host' => 'smtp.tue.nl',
        'port' => 25
    ],
    'from' => 'web@gewis.nl'
]
```

Optional debugging configuration
--------------------------------

Copy `config/autoload/zdt.local.php.dist` to `config/autoload/zdt.local.php`.

Dreamspark configuration
---------------------------------------------------------

Edit `config/autoload/local.php` and configure your Dreamspark credentials.
