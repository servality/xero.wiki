See [Linked Transactions](https://developer.xero.com/documentation/api/linked-transactions) at Xero Developer for more information.

see the [home](https://github.com/servality/xero/wiki) page for application setup.

#### Get All Linked Transactions
```php
$xero->linkedTransactions()->get();
```
#### Get Linked Transaction by ID
```php
$linkedTransactionId = '34d71260-68fd-11e7-907b-a6006ad3dba0';

$xero->linkedTransactions()->get($linkedTransactionId);
```
#### Create
```php
$sourceTransactionID = '62eb587c-68fe-11e7-907b-a6006ad3dba0';
$sourceLineItemID = '62eb5b10-68fe-11e7-907b-a6006ad3dba0';
$contactID = '62eb5ef8-68fe-11e7-907b-a6006ad3dba0';
$targetTransactionID = '62eb5ff2-68fe-11e7-907b-a6006ad3dba0';
$targetLineItemID = '62eb60ba-68fe-11e7-907b-a6006ad3dba0';

$xero->linkedTransactions->create(
    $sourceTransactionID,
    $sourceLineItemID,
    $contactID = null,  //Not Required
    $targetTransactionID,  //Not Required
    $targetLineItemID  //Not Required
);
```
#### Update
```php
$linkedTransactionId = '34d71260-68fd-11e7-907b-a6006ad3dba0';
$xml = '
    <LinkedTransaction>
    ...
    </LinkedTransaction>
';

$xero->linkedTransactions()->update($linkedTransactionId, $xml);
```
#### Delete
```php
$linkedTransactionId = '34d71260-68fd-11e7-907b-a6006ad3dba0';

$xero->linkedTransactions()->delete($linkedTransactionId);
```

#### Request Parameters
* [Page](#page)
* [SourceTransactionId](#sourceTransactionId)
* [ContactId](#contactId)
* [ContactIdAndStatus](#contactIdAndStatus)
* [TargetTransactionId](#targetTransactionID)
* [SummarizeErrors](#summarizeErrors)

##### Page <a id="page"></a>
```php
$xero->linkedTransactions()->page(1)->get();
```
##### SourceTransactionId <a id="sourceTransactionId"></a>
```php
$sourceTransactionID = '62eb587c-68fe-11e7-907b-a6006ad3dba0';

$xero->linkedTransactions()->sourceTransactionId($sourceTransactionID)->get();
```
##### ContactId <a id="contactId"></a>
```php
$contactID = '62eb5ef8-68fe-11e7-907b-a6006ad3dba0';

$xero->linkedTransactions()->contactId($contactID)->get();
```
##### ContactIdAndStatus <a id="contactIdAndStatus"></a>
```php
$contactID = '62eb5ef8-68fe-11e7-907b-a6006ad3dba0';
$status = 'BILLED'

$xero->linkedTransactions()->contactIdAndStatus($contactID, $status)->get();
```
##### TargetTransactionId <a id="targetTransactionID"></a>
```php
$targetTransactionID = '62eb5ff2-68fe-11e7-907b-a6006ad3dba0';

$xero->linkedTransactions()->targetTransactionID($targetTransactionID)->get();
```
##### SummarizeErrors <a id="summarizeErrors"></a>
```php
$xero->items()->summarizeErrors()->create();
```