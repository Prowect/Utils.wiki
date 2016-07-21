Mithilfe der Funktion `class_aliase` können Aliase für Klassen erzeugt werden.

## Beispiel ##

```php
<?php

class_aliase([
    'OB' => OutputBuffer::class
]);
```

> Durch das obige Beispiel kann nun anstelle von `OutputBuffer` auch `OB` verwendet werden. (`OutputBuffer` ist nach wie vor möglich)