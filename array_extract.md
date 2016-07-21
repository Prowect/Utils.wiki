Mithilfe der `array_extract` Funktion können nur bestimmte Elemente aus einem Array extrahiert werden.

## Beispiel

```php
<?php

$myArray = array(
    'firstname' => 'Max',
    'lastname' => 'Mustermann',
    'gender' => 'Male',
    'age' => 32
);

$extracted = array_extract(['firstname', 'lastname']);

// Ergebnis: array('firstname' => 'Max', 'lastname' => 'Mustermann')
```