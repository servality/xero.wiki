See [Invoices](https://developer.xero.com/documentation/api/invoices) at Xero Developer for more information.

see the [home](https://github.com/servality/xero/wiki) page for application setup.

#### Get All Invoices
```php
$xero->invoices()->get();
```
#### Get Invoice by ID
```php
$invoiceId = '3fd27838-68f5-11e7-907b-a6006ad3dba0';

$xero->invoices()->get($invoiceId);
```
#### Create
```php
$xml = '
    <Invoices>
      <Invoice>
        ...
      </Invoice>
    </Invoices>
';

$xero->invoices()->create($xml)
```
#### Update
```php
$invoiceId = '3fd27838-68f5-11e7-907b-a6006ad3dba0';
$xml = '
    <Invoices>
      <Invoice>
        ...
      </Invoice>
    </Invoices>
';

$xero->invoices()->update($invoiceId, $xml);
```
#### Delete
```php
$invoiceId = '3fd27838-68f5-11e7-907b-a6006ad3dba0';

$xero->invoices()->delete($invoiceId);
```
#### Void
```php
$invoiceId = '3fd27838-68f5-11e7-907b-a6006ad3dba0';

$xero->invoices()->void($invoiceId);
```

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
$xero->invoices()->where('Type=="ACCREC"')->get();
```
##### Order <a id="order"></a>
```php
//Ascending
$xero->invoices()->order('Contact.Name')->get();

//Descending
$xero->invoices()->order('Contact.Name', 'DESC')->get();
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
$inoiceNumbers = 'INV00546,INV00547';

$xero->invoices()->InvoiceNumbers($inoiceNumbers)->get();
```
##### ContactIDs <a id="contactIDs"></a>
```php
$invoiceIds = 'f62023dc-68f6-11e7-907b-a6006ad3dba0,f6202a4e-68f6-11e7-907b-a6006ad3dba0';

$xero->invoices()->invoiceIds($invoiceIds)->get();
```
##### Statuses <a id="statuses"></a>
```php
$statuses = 'DRAFT,SUBMITTED';

$xero->invoices()->statuses($statuses)->get();
```
##### SummarizeErrors <a id="summarizeErrors"></a>
```php
$xero->invoices()->summarizeErrors()->create();
```