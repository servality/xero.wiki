## Bank Transactions

See [Bank Transaction](https://developer.xero.com/documentation/api/banktransactions) at Xero Developer for more information.

#### Setup
see all configuration options on the [home](https://github.com/servality/xero/wiki) page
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
    </BankTransactions>';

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
';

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
* [ModifiedAfter](#modifiedAfter)
* [Where](#where)
* [Order](#order)
* [Page](#page)
* [SummarizeErrors](#summarizeErrors)

##### ModifiedAfter <a id="modifiedAfter"></a>
```php
$xero->bankTransactions()->modifiedAfter('2017-03-28T12:00:00')->get();
```
##### Where <a id="where"></a>
```php
$xero->bankTransactions()->where('Type=="SPEND")')->get();
```
##### Order <a id="order"></a>
```php
//Ascending
$xero->bankTransactions()->order('Total')->get();

//Descending
$xero->bankTransactions()->order('Total', 'DESC')->get();
```
##### Page <a id="page"></a>
```php
$xero->bankTransactions()->page(1)->get();
```
##### SummarizeErrors <a id="summarizeErrors"></a>
```php
$xero->bankTransactions()->summarizeErrors()->create();
```