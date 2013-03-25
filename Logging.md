```php
<?php

$broadcastLogger = FrameworkLoggerFactory::getLogger($this);
$devLogger = FrameworkLoggerFactory::getLogger($this, 'dev');

$broadcastLogger ->info('A message to log');
$broadcastLogger ->error('An exception occured', new Exception('Hello world'));

$devLogger ->info('Only for the dev logger');

/* EOF */
```