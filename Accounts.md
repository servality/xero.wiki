## Accounts
#### Setup
see complete configuration options on the [home](https://github.com/servality/xero/wiki) page
```php
$config = [...];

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
#### Request Parameters
* [modifiedAfter](#modifiedAfter)
* [where](#where)
* [order](#order)
##### modifiedAfter <a id="modifiedAfter"></a>
```php
$xero->accounts()->modifiedAfter('')->get();
```
##### where <a id="where"></a>
```php
$xero->accounts()->where('Name.contains("pty")')->get();
```
##### order <a id="order"></a>
```php
//Ascending
$xero->accounts()->order('Name')->get();

//Descending
$xero->accounts()->order('Name', 'DESC')->get();
```