Der OutputBuffer ermöglicht das Speichern von Ausgaben in Strings. 

## Beispiel

```php
<?php

use Drips\Utils\OutputBuffer;

echo "before output Buffer<br/>";

$buffer = new OutputBuffer();

// alle folgenden Strings werden in $content gespeichert.
$buffer->start();
echo "Hello World";
$buffer->end();

echo "after output Buffer<br/>";

// Ausgabe
echo $buffer->getContent();

?>
```

erzeugt folgende Ausgabe:

```
before outputBuffer
after outputBuffer
Hello World
```