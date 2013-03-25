```json
{
    "dev": {
        "debug": {
            "type": "file",
            "logfilepath": "${site_root}logs/debug.log",
            "pattern": "[%LEVEL%] %TIMESTAMP%@%CLASSNAME% - %MESSAGE%",
            "log_level": "debug",
            "email_level": "",
            "email_address": "error@example.com",
            "maxfilesize": 0
        },

       "other": {
            "type": "file",
            "logfilepath": "${site_root}logs/other.log",
            "pattern": "[%LEVEL%] %TIMESTAMP%@%CLASSNAME% - %MESSAGE%",
            "log_level": "info,warn,error,fatal",
            "email_level": "",
            "email_address": "error@example.com",
            "maxfilesize": 0
        }
    }
}
```

```php
<?php

$broadcastLogger = FrameworkLoggerFactory::getLogger($this);
$debugLogger = FrameworkLoggerFactory::getLogger($this, 'debug');

$broadcastLogger->info('A message to log');
$broadcastLogger->error('An exception occured', new Exception('Hello world'));

$debugLogger->debug('Only for the debug logger', array($devLogger));

/* EOF */
```