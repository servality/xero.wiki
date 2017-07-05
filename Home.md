## Xero PHP Wrapper
### Installation
```bash
composer require servality/xero
```

### Basic Usage
```php
$config = [

]

$xero = new XeroApplication($config);

$xero->invoices()->get(); //return all invoices
```

### Query Options
Query options can be chained and must be followed by a get method.
```php
$xero = new XeroApplication([...]);

$xero->contacts()-where()->page()->get();
```