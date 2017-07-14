## Bank Transfers

See [Bank Transfers](https://developer.xero.com/documentation/api/bank-transfers) at Xero Developer for more information.

#### Setup
see all configuration options on the [home](https://github.com/servality/xero/wiki) page
```php
$config = [...];

$xero = new XeroApplication($config);
```
#### Get All Bank Transfers
```php
$xero->bankTransfers()->get();
```
#### Get Bank Transfer by ID
```php
$xero->bankTransfers()->get('aa4d8d38-68d7-11e7-907b-a6006ad3dba0');
```
#### Create
```php
$xml = '
    <BankTransfers>
        <BankTransfer>
            ...
        </BankTransfer\>
    </BankTransfer\s>
';

$xero->bankTransfers()->create('aa4d8d38-68d7-11e7-907b-a6006ad3dba0', $xml);
```
#### Request Parameters
* [ModifiedAfter](#modifiedAfter)
* [Where](#where)
* [Order](#order)
* [SummarizeErrors](#summarizeErrors)

##### ModifiedAfter <a id="modifiedAfter"></a>
```php
$xero->bankTransfers()->modifiedAfter('2017-03-28T12:00:00')->get();
```
##### Where <a id="where"></a>
```php
$xero->bankTransfers()->where('Type=="SPEND")')->get();
```
##### Order <a id="order"></a>
```php
//Ascending
$xero->bankTransfers()->order('Total')->get();

//Descending
$xero->bankTransfers()->order('Total', 'DESC')->get();
```
##### SummarizeErrors <a id="summarizeErrors"></a>
```php
$xero->bankTransfers()->summarizeErrors()->create();
```