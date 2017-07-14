## Bank Transactions

See [Bank Transactions](https://developer.xero.com/documentation/api/banktransactions) at Xero Developer for more information.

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
#### Get Bank Transaction by ID
```php
$bankTransactionsId = '3f82be0a-68d3-11e7-907b-a6006ad3dba0';

$xero->bankTransactions()->get($bankTransactionsId);
```
#### Create
```php
$bankTransactionId = '3f82be0a-68d3-11e7-907b-a6006ad3dba0';
$xml = '
    <BankTransactions>
        <BankTransaction>
            ...
        </BankTransaction>
    </BankTransactions>';

$xero->bankTransactions()->create($bankTransactionId, $xml);
```
#### Update
```php
$bankTransactionId = '3f82be0a-68d3-11e7-907b-a6006ad3dba0';
$xml = '
    <BankTransactions>
        <BankTransaction>
            ...
        </BankTransaction>
    </BankTransactions>
';

$xero->bankTransactions()->update($bankTransactionId, $xml);
```
#### Delete
```php
$bankTransactionId = '3f82be0a-68d3-11e7-907b-a6006ad3dba0';

$xero->bankTransactions()->delete('$bankTransactionId);
```
#### Archive
```php
$bankTransactionId = '3f82be0a-68d3-11e7-907b-a6006ad3dba0';
$xero->bankTransactions()->archive($bankTransactionId);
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