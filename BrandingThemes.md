## Branding Themes

See [Branding Themes](https://developer.xero.com/documentation/api/branding-themes) at Xero Developer for more information.

#### Setup
see all configuration options on the [home](https://github.com/servality/xero/wiki) page
```php
$config = [...];

$xero = new XeroApplication($config);
```
#### Get All Branding Themes
```php
$xero->accounts()->get();
```
#### Get Branding Theme by ID
```php
$xero->bankTransfers()->get('bc1421b8-68db-11e7-907b-a6006ad3dba0');
```