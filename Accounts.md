## Accounts
#### Setup
```php
$config = [...]; //see configuration options on main page

$xero = new XeroApplication($config);
```
#### Get Requests
##### Get All Accounts
```php
$xero->accounts()->get();
```
##### Get Account by ID
```php
$xero->accounts()->get('c993a9f3-29aa-487f-8914-fcff5b0bb9ac');
```
#### Get Request Query Options
##### Available methods
* modifiedAfter
* where
* order
###### modifiedAfter
```php
$xero->accounts()->modifiedAfter('')->get();
```
###### where
```php
$xero->accounts()->where('name.contains("pty")')->get();
```
###### order
```php
//Ascending
$xero->accounts()->order('name')->get();

//Descending
$xero->accounts()->order('name', 'DESC')->get();
```
#### Create
```php
$xml = '
<Accounts>
    <Account>
        ...
    </Account>
</Accounts>
'

$xero->accounts()->create($xml);
```
#### Update
```php
$xml = '
<Accounts>
    <Account>
        ...
    </Account>
</Accounts>
'

$xero->accounts()->update('c993a9f3-29aa-487f-8914-fcff5b0bb9ac', $xml);
```
#### Delete
```php
$xero->accounts()->delete('c993a9f3-29aa-487f-8914-fcff5b0bb9ac');
```
#### Archive
```php
$xero->accounts()->archive('c993a9f3-29aa-487f-8914-fcff5b0bb9ac');
```