See [Manual Journals](https://developer.xero.com/documentation/api/manual-journals) at Xero Developer for more information.

see the [home](https://github.com/servality/xero/wiki) page for application setup.

#### Get All Manual Journals
```php
$xero->manualJournals()->get();
```
#### Get Manual Journal by ID
```php
$manualJournalId = '64ab6a0c-735e-11e7-8cf7-a6006ad3dba0';

$xero->manualJournals()->get($manualJournalId);
```
#### Create
```php
$xml = '
    <ManualJournal>
      ...
    </ManualJournal>
';

$xero->manualJournals()->create($xml)
```
#### Update
```php
$manualJournalId = '64ab6a0c-735e-11e7-8cf7-a6006ad3dba0';
$xml = '
    <ManualJournal>
      ...
    </ManualJournal>
';

$xero->manualJournals()->update($manualJournalId, $xml);
```
#### Request Parameters
* [ModifiedAfter](#modifiedAfter)
* [Where](#where)
* [Order](#order)
* [Page](#page)

##### ModifiedAfter <a id="modifiedAfter"></a>
```php
$xero->manualJournals()->modifiedAfter('2017-03-28T12:00:00')->get();
```
##### Where <a id="where"></a>
```php
$xero->manualJournals()->where('Status=="POSTED"')->get();
```
##### Order <a id="order"></a>
```php
//Ascending
$xero->manualJournals()->order('date')->get();

//Descending
$xero->manualJournals()->order('date', 'DESC')->get();
```
##### Page <a id="page"></a>
```php
$xero->manualJournals()->page(1)->get();
```