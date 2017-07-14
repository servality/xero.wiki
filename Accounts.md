## Accounts

See [Accounts](https://developer.xero.com/documentation/api/accounts) at Xero Developer for more information.

#### Setup
see all configuration options on the [home](https://github.com/servality/xero/wiki) page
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
$accountId = 'c993a9f3-29aa-487f-8914-fcff5b0bb9ac';

$xero->accounts()->get($accountId);
```
#### Create
```php
$xml = '
    <Accounts>
        <Account>
            ...
        </Account>
    </Accounts>
';

$xero->accounts()->create($xml);
```
#### Update
```php
$accountId = 'c993a9f3-29aa-487f-8914-fcff5b0bb9ac';
$xml = '
    <Accounts>
        <Account>
            ...
        </Account>
    </Accounts>
';

$xero->accounts()->update($accountId, $xml);
```
#### Delete
```php
$accountId = 'c993a9f3-29aa-487f-8914-fcff5b0bb9ac';

$xero->accounts()->delete($accountId);
```
#### Archive
```php
$accountId = 'c993a9f3-29aa-487f-8914-fcff5b0bb9ac';

$xero->accounts()->archive($accountId);
```
#### Request Parameters
* [ModifiedAfter](#modifiedAfter)
* [Where](#where)
* [Order](#order)
##### ModifiedAfter <a id="modifiedAfter"></a>
```php
$xero->accounts()->modifiedAfter('2017-03-28T12:00:00')->get();
```
##### Where <a id="where"></a>
```php
$xero->accounts()->where('Name.contains("ANZ")')->get();
```
##### Order <a id="order"></a>
```php
//Ascending
$xero->accounts()->order('Name')->get();

//Descending
$xero->accounts()->order('Name', 'DESC')->get();
```