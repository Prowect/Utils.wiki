Mithilfe des ClassGenerators können PHP-Klassen generiert werden.

## Beispiel ##

```php
<?php

use Drips\Utils\ClassGenerator;

$generator = new ClassGenerator('MyClass');
$class = $generator->generate();
```

> Das obige Beispiel erzeugt eine leere Klasse mit dem Namen: `MyClass`.

Zusätzlich kann die Klasse noch mit Attributen, Methoden usw. versehen werden.

## Klassenmethoden ##

 - `setNamespace()` - zum Festlegen des Namespaces
 - `addAttribute()` - zum Hinzufügen von Attributen zur Klasse
 - `addMethod()` - zum Hinzufügen von Methoden zur Klasse
 - `generate()` - zum Generieren der Klasse (als String)

> **Anmerkung:** Beim Anlegen eines neuen `ClassGenerator`-Objekts kann als 2. Parameter ein `extends` bzw. `implements` übergeben werden. Grundsätzlich wird der 2. Parameter einfach an den Klassennamen angehängt dementsprechend muss vollständig: `extends ExampleClass` anstelle von nur `ExampleClass` angegeben werden.