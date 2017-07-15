See [Invoices](https://developer.xero.com/documentation/api/invoices) at Xero Developer for more information.


#### Request Parameters
* [ModifiedAfter](#modifiedAfter)
* [Where](#where)
* [Order](#order)
* [Page](#page)
* [Ids](#ids)
* [InvoiceNumbers](#invoiceNumbers)
* [ContactIDs](#contactIDs)
* [Statuses](#statuses)
* [SummarizeErrors](#summarizeErrors)

##### ModifiedAfter <a id="modifiedAfter"></a>
```php
$xero->invoices()->modifiedAfter('2017-03-28T12:00:00')->get();
```
##### Where <a id="where"></a>
```php
$xero->invoices()->where('Name.contains("pty")')->get();
```
##### Order <a id="order"></a>
```php
//Ascending
$xero->invoices()->order('Name')->get();

//Descending
$xero->invoices()->order('Name', 'DESC')->get();
```
##### Page <a id="page"></a>
```php
$xero->invoices()->page(1)->get();
```
##### Ids <a id="ids"></a>
```php
$ids = '3fd27838-68f5-11e7-907b-a6006ad3dba0, 3fd27c48-68f5-11e7-907b-a6006ad3dba0'

$xero->invoices()->ids($ids)->get();
```
##### InvoiceNumbers <a id="invoiceNumbers"></a>
```php
$inoiceNumbers = '';

$xero->invoices()->InvoiceNumbers($inoiceNumbers)->get();
```
##### ContactIDs <a id="contactIDsF"></a>
```php

```
##### Statuses <a id="statuses"></a>
```php

```
##### SummarizeErrors <a id="summarizeErrors"></a>
```php
$xero->invoices()->summarizeErrors()->create();
```