See [Items](https://developer.xero.com/documentation/api/items) at Xero Developer for more information.

see the [home](https://github.com/servality/xero/wiki) page for application setup.

#### Get All Items
```php
$xero->items()->get();
```
#### Get Item by ID
```php
$itemId = '3fd27838-68f5-11e7-907b-a6006ad3dba0';

$xero->items()->get($itemId);
```
#### Create
```php
$xml = '
    <Items>
      <Item>
        ...
      </Item>
    </Items>
';

$xero->items()->create($xml)
```
#### Update
```php
$itemId = '3fd27838-68f5-11e7-907b-a6006ad3dba0';
$xml = '
    <Items>
      <Item>
        ...
      </Item>
    </Items>
';

$xero->items()->update($itemId, $xml)
```
#### Request Parameters
* [ModifiedAfter](#modifiedAfter)
* [Where](#where)
* [Order](#order)
* [SummarizeErrors](#summarizeErrors)

##### ModifiedAfter <a id="modifiedAfter"></a>
```php
$xero->items()->modifiedAfter('2017-03-28T12:00:00')->get();
```
##### Where <a id="where"></a>
```php
$xero->items()->where('IsSold=="true"')->get();
```
##### Order <a id="order"></a>
```php
//Ascending
$xero->items()->order('Name')->get();

//Descending
$xero->items()->order('Name', 'DESC')->get();
```
##### SummarizeErrors <a id="summarizeErrors"></a>
```php
$xero->items()->summarizeErrors()->create();
```