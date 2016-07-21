Mithilfe des `Event`-Traits können PHP-Klassen Events auslösen und somit Callback-Funktionen auslösen.

Grundsätzlich kann von außen eine Callback-Funktion für ein Event registriert werden. Sobald die Klasse das Event auslöst wird, werden alle registrieren Callback-Funktionen (zu diesem Event) ausgeführt.

## Events auslösen ##

```php
<?php

use Drips\Utils\Event;

class MyClass
{
    use Event;

    public function __construct()
    {
        static::call('create', $this);
    }
}
```

## Callback registrieren ##

```php
<?php

MyClass::on('create', function($obj){
    echo 'Es wurde ein neues Objekt erzeugt:';
    var_dump($obj);
});
```

> **Anmerkung:** Die Callbacks müssen registriert werden bevor die Events ausgelöst werden, andernfalls werden sie nicht ausgeführt!