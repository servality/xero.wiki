See [Expense Claims](https://developer.xero.com/documentation/api/expense-claims) at Xero Developer for more information.

see the [home](https://github.com/servality/xero/wiki) page for application setup.

#### Get All ExpenseClaims
```php
$xero->expenseClaims()->get();
```
#### Get Expense Claim by ID
```php
$expenseClaimId = '22069666-68f2-11e7-907b-a6006ad3dba0';

$xero->expenseClaims()->get($expenseClaimId);
```
#### Create
```php
$xml = '
    <ExpenseClaims>
        <ExpenseClaim>
          ...
        </ExpenseClaim>
    </ExpenseClaims>
';

$xero->expenseClaims()->create($xml)
```
#### Update
```php
$expenseClaimId = '22069666-68f2-11e7-907b-a6006ad3dba0';
$xml = '
    <ExpenseClaims>
        <ExpenseClaim>
          ...
        </ExpenseClaim>
    </ExpenseClaims>
';

$xero->expenseClaims()->update($expenseClaimId, $xml);
```

#### Request Parameters
* [ModifiedAfter](#modifiedAfter)
* [Where](#where)
* [Order](#order)
* [SummarizeErrors](#summarizeErrors)

##### ModifiedAfter <a id="modifiedAfter"></a>
```php
$xero->expenseClaims()->modifiedAfter('2017-03-28T12:00:00')->get();
```
##### Where <a id="where"></a>
```php
$xero->expenseClaims()->where('User.LastName=="smith"')->get();
```
##### Order <a id="order"></a>
```php
//Ascending
$xero->expenseClaims()->order('User.FirstName')->get();

//Descending
$xero->expenseClaims()->order('User.FirstName', 'DESC')->get();
```
##### SummarizeErrors <a id="summarizeErrors"></a>
```php
$xero->expenseClaims()->summarizeErrors()->create();
```