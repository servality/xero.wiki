See [Currencies](https://developer.xero.com/documentation/api/currencies) at Xero Developer for more information.

#### Get Currencies
```php
$xero->accounts()->get();
```

#### Request Parameters
* [Where](#where)
* [Order](#order)

##### Where <a id="where"></a>
```php
$xero->currencies()->where('Code=="USD"')->get();
```
##### Order <a id="order"></a>
```php
//Ascending
$xero->currencies()->order('Code')->get();

//Descending
$xero->currencies()->order('Code', 'DESC')->get();
```