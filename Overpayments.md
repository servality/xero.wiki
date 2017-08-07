See [Overpayments](https://developer.xero.com/documentation/api/overpayments) at Xero Developer for more information.

see the [home](https://github.com/servality/xero/wiki) page for application setup.

#### Get Overpayments
```php
$xero->overpayments()->get();
```

#### Allocate Overpayment
```php
$overpaymentId = 'c293218a-7360-11e7-8cf7-a6006ad3dba0';
$invoiceId =  '3fd27838-68f5-11e7-907b-a6006ad3dba0';
$appliedAmount = 100.00;

$xero->overpayments()->allocate($overpaymentId, $invoiceId, $appliedAmount);
```

#### Request Parameters
* [ModifiedAfter](#modifiedAfter)
* [Where](#where)
* [Order](#order)
* [Page](#page)
* [SummarizeErrors](#summarizeErrors)

##### ModifiedAfter <a id="modifiedAfter"></a>
```php
$xero->overpayments()->modifiedAfter('2017-03-28T12:00:00')->get();
```
##### Where <a id="where"></a>
```php
$xero->overpayments()->where('Status=="PAID"')->get();
```
##### Order <a id="order"></a>
```php
//Ascending
$xero->overpayments()->order('Contact.Name')->get();

//Descending
$xero->overpayments()->order('Contact.Name', 'DESC')->get();
```
##### Page <a id="page"></a>
```php
$xero->overpayments()->page(1)->get();
```
##### SummarizeErrors <a id="summarizeErrors"></a>
```php
$xero->overpayments()->summarizeErrors()->allocate( ... );
```