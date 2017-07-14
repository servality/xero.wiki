## Contact Groups

See [Contact Groups](https://developer.xero.com/documentation/api/contactgroups) at Xero Developer for more information.

#### Setup
see all configuration options on the [home](https://github.com/servality/xero/wiki) page
```php
$config = [...];

$xero = new XeroApplication($config);
```

#### Get all Contact Groups
```php
$xero->contactGroups()->get();
```
#### Get contact Group by ID
```php
$contactGroupId = '12c6b7c2-68dd-11e7-907b-a6006ad3dba0';

$xero->contactGroups()->get($contactGroupId);
```
#### Create
```php
$xml = '
    <ContactGroups>
      <ContactGroup>
        <Name>Group Name</Name>
      </ContactGroup>
    </ContactGroups>
';

$xero->contactGroups()->get($xml);
```
#### Update
```php
$contactGroupId = '12c6b7c2-68dd-11e7-907b-a6006ad3dba0';

$xml = '
    <ContactGroups>
      <ContactGroup>
        <Name>New Group Name</Name>
      </ContactGroup>
    </ContactGroups>
';

$xero->contactGroups()->update($contactGroupId, $xml);
```
#### Add Contacts
```php
$contactGroupId = '12c6b7c2-68dd-11e7-907b-a6006ad3dba0';

$contacts = '
    <Contacts>
      <Contact>
        <ContactID>7f01ac80-bd2a-4aad-acaa-80b4b606ae49</ContactID>
      </Contact>
    </Contacts>
';

$xero->contactGroups()->addContacts($contactGroupId, $contacts);
```
#### Remove Contact from Group
```php
$contactGroupId = '12c6b7c2-68dd-11e7-907b-a6006ad3dba0';
$contactId = '7f01ac80-bd2a-4aad-acaa-80b4b606ae49';

$xero->contactGroups()->removeContact($contactGroupId, $contactId);
```
#### Remove All Contacts from Group
```php
$contactGroupId = '12c6b7c2-68dd-11e7-907b-a6006ad3dba0';

$xero->contactGroups()->removeAllContacts($contactGroupId);
```

#### Request Parameters
* [Where](#where)
* [Order](#order)

##### Where <a id="where"></a>
```php
$xero->accounts()->where('Name=="Group A"')->get();
```
##### Order <a id="order"></a>
```php
//Ascending
$xero->contactGroups()->order('Name')->get();

//Descending
$xero->contactGroups()->order('Name', 'DESC')->get();
```