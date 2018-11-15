```php
        $writer = new \Zend\Log\Writer\Stream(BP . '/var/log/es-queries.log');
        $logger = new \Zend\Log\Logger();
        $logger->addWriter($writer);
        $logger->info('--- SEARCH ---');
        $logger->info($index);
        $logger->info(json_encode($body));
```