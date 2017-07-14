## Bank Transactions
#### Setup
see complete configuration options on the[home](https://github.com/servality/xero/wiki)page
```php
$config = [...];

$xero = new XeroApplication($config);
```
#### Get All Bank Transactions
```php
$xero->bankTransactions()->get();
```
#### Get Account by ID
```php
$xero->bankTransactions()->get('3f82be0a-68d3-11e7-907b-a6006ad3dba0');
```
#### Create
```php
$xml = '
<BankTransactions>
    <BankTransaction>
        ...
    </BankTransaction>
</BankTransactions>
'

$xero->bankTransactions()->create('3f82be0a-68d3-11e7-907b-a6006ad3dba0', $xml);
```
#### Update
```php
$xml = '
<BankTransactions>
    <BankTransaction>
        ...
    </BankTransaction>
</BankTransactions>
'

$xero->bankTransactions()->update('3f82be0a-68d3-11e7-907b-a6006ad3dba0', $xml);
```
#### Delete
```php
$xero->bankTransactions()->delete('3f82be0a-68d3-11e7-907b-a6006ad3dba0');
```
#### Archive
```php
$xero->bankTransactions()->archive('3f82be0a-68d3-11e7-907b-a6006ad3dba0');
```
#### Request Parameters
* [modifiedAfter](#modifiedAfter)
* [where](#where)
* [order](#order)
* [page](#page)
* [summarizeErrors](#summarizeErrors)

##### modifiedAfter <a id="modifiedAfter"></a>
```php
$xero->bankTransactions()->modifiedAfter('')->get();
```
##### where <a id="where"></a>
```php
$xero->bankTransactions()->where('name.contains("pty")')->get();
```
##### order <a id="order"></a>
```php
//Ascending
$xero->bankTransactions()->order('name')->get();

//Descending
$xero->bankTransactions()->order('name', 'DESC')->get();
```
##### Page <a id="page"></a>
```php
$xero->bankTransactions()->page(1)->get();
```
##### summarizeErrors <a id="summarizeErrors"></a>
```php
$xero->bankTransactions()->summarizeErrors()->get();
```