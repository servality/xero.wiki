See [Employees](https://developer.xero.com/documentation/api/employees) at Xero Developer for more information.

see the [home](https://github.com/servality/xero/wiki) page for application setup.

#### Get All Employees
```php
$xero->employees()->get();
```
#### Get Employee by ID
```php
$employeeId = '22069666-68f2-11e7-907b-a6006ad3dba0';

$xero->employees()->get($employeeId);
```
#### Create
```php
$xml = '
    <Employees>
        <Employee>
          ...
        </Employee>
    </Employees>
';

$xero->employees()->create($xml)
```
#### Update
```php
$employeeId = '22069666-68f2-11e7-907b-a6006ad3dba0';
$xml = '
    <Employees>
        <Employee>
          ...
        </Employee>
    </Employees>
';

$xero->employees()->update($employeeId, $xml);
```

#### Request Parameters
* [ModifiedAfter](#modifiedAfter)
* [Where](#where)
* [Order](#order)
* [SummarizeErrors](#summarizeErrors)

##### ModifiedAfter <a id="modifiedAfter"></a>
```php
$xero->employees()->modifiedAfter('2017-03-28T12:00:00')->get();
```
##### Where <a id="where"></a>
```php
$xero->employees()->where('FirstName=="James"')->get();
```
##### Order <a id="order"></a>
```php
//Ascending
$xero->employees()->order('LastName')->get();

//Descending
$xero->employees()->order('LastName', 'DESC')->get();
```
##### SummarizeErrors <a id="summarizeErrors"></a>
```php
$xero->employees()->summarizeErrors()->create();
```