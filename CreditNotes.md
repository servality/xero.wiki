See [Credit Notes](https://developer.xero.com/documentation/api/credit-notes) at Xero Developer for more information.

see the [home](https://github.com/servality/xero/wiki) page for application setup.

#### Get All Credit Notes
```php
$xero->creditNotes()->get();
```
#### Get Credit Note by ID
```php
$xero->CreditNotes()->get('7e080362-68ea-11e7-907b-a6006ad3dba0');
```
#### Create
```php
$xml = '
    <CreditNote>
        ...
    </CreditNote>
';

$xero->CreditNotes()->create($xml);
```
#### Update
```php
$xml = '
    <CreditNote>
        ...
    </CreditNote>
';
$creditNoteId = '7e080362-68ea-11e7-907b-a6006ad3dba0';

$xero->CreditNotes()->update($creditNoteId, $xml);
```
#### Allocate
```php
$creditNoteId = '7e080362-68ea-11e7-907b-a6006ad3dba0';
$invoiceIdentifier = '250c4ba0-68eb-11e7-907b-a6006ad3dba0';
$appliedAmount = '104.50';

$xero->CreditNotes()->allocate($creditNoteId, $invoiceIdentifier. $appliedAmount);
```

#### Request Parameters
* [ModifiedAfter](#modifiedAfter)
* [Where](#where)
* [Order](#order)
* [Page](#page)
##### ModifiedAfter <a id="modifiedAfter"></a>
```php
$xero->creditNotes()->modifiedAfter('2017-03-28T12:00:00')->get();
```
##### Where <a id="where"></a>
```php
$xero->creditNotes()->where('Type=="ACCPAYCREDIT")')->get();
```
##### Order <a id="order"></a>
```php
//Ascending
$xero->creditNotes()->order('Date')->get();

//Descending
$xero->creditNotes()->order('Date', 'DESC')->get();
```
##### Page <a id="page"></a>
```php
$xero->bankTransactions()->page(1)->get();
```