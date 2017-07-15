See [Journals](https://developer.xero.com/documentation/api/journals) at Xero Developer for more information.

see the [home](https://github.com/servality/xero/wiki) page for application setup.

#### Get All Journals
```php
$xero->journals()->get();
```
#### Get Journal by ID
```php
$journalId = '81608876-68fa-11e7-907b-a6006ad3dba0';

$xero->journals()->get($journalId);
```

#### Request Parameters
* [ModifiedAfter](#modifiedAfter)
* [Offset](#offset)
* [PaymentsOnly](#paymentsOnly)

##### ModifiedAfter <a id="modifiedAfter"></a>
```php
$xero->journals()->modifiedAfter('2017-03-28T12:00:00')->get();
```
##### Offset <a id="offset"></a>
```php
$xero->journals()->offset(100)->get();
```
##### PaymentsOnly <a id="offset"></a>
```php
$xero->journals()->paymentsOnly()->get();
```