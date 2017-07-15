See [Contacts](https://developer.xero.com/documentation/api/contacts) at Xero Developer for more information.

see the [home](https://github.com/servality/xero/wiki) page for application setup.

#### Get All Contacts
```php
$xero->contacts()->get();
```
#### Get Contact by ID
```php
$contactId = '7f01ac80-bd2a-4aad-acaa-80b4b606ae49';

$xero->contacts()->get($contactId);
```
#### Create
```php
$xml = '
    <Contacts>
      <Contact>
        ...
      </Contact>
    </Contacts>
';

$xero->contacts()->create($xml)
```
#### Update
```php
$contactId = '7f01ac80-bd2a-4aad-acaa-80b4b606ae49';
$xml = '
    <Contacts>
      <Contact>
        ...
      </Contact>
    </Contacts>
';

$xero->contacts()->update($contactId, $xml);
```

#### Request Parameters
* [ModifiedAfter](#modifiedAfter)
* [Where](#where)
* [Order](#order)
* [Page](#page)
* [Ids](#ids)
* [IncludeArchived](#includeArchived)
* [SummarizeErrors](#summarizeErrors)

##### ModifiedAfter <a id="modifiedAfter"></a>
```php
$xero->contacts()->modifiedAfter('2017-03-28T12:00:00')->get();
```
##### Where <a id="where"></a>
```php
$xero->contacts()->where('Name.contains("pty")')->get();
```
##### Order <a id="order"></a>
```php
//Ascending
$xero->contacts()->order('Name')->get();

//Descending
$xero->contacts()->order('Name', 'DESC')->get();
```
##### Page <a id="page"></a>
```php
$xero->contacts()->page(1)->get();
```
##### Ids <a id="ids"></a>
```php
$ids = '595eed82-68e5-11e7-907b-a6006ad3dba0, 595ef016-68e5-11e7-907b-a6006ad3dba0'

$xero->contacts()->ids($ids)->get();
```
##### IncludeArchived <a id="includeArchived"></a>
```php
$xero->contacts()->includeArchived()->get();
```
##### SummarizeErrors <a id="summarizeErrors"></a>
```php
$xero->contacts()->summarizeErrors()->create();
```