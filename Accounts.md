## Accounts
#### Setup
```php
$config = [...]; //see configuration options on main page

$xero = new XeroApplication($config);
```
#### Get All Accounts
```php
$xero->accounts()->get();
```
#### Get Account by ID
```php
$xero->accounts()->get('c993a9f3-29aa-487f-8914-fcff5b0bb9ac');
```
### Query Options
#### Available methods
* modifiedAfter
* where
* order
##### modifiedAfter
```php
$xero->accounts()->modifiedAfter('')->get();
```
##### where
```php
$xero->accounts()->where('name.contains("pty")')->get();
```
##### order
```php
//Ascending
$xero->accounts()->order('name')->get();

//Descending
$xero->accounts()->order('name', 'DESC')->get();
```