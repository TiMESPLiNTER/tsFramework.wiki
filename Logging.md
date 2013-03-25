```php
<?php

$logger = FrameworkLoggerFactory::getLogger($this);

$logger->info('A message to log');
$logger->error('An exception occured', new Exception('Hello world'));

/* EOF */
```