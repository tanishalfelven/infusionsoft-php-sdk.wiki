# Beginning to load data from Infusionsoft

Loading data from Infusionsoft is simple once you have [initialized and setup the sdk,](../blob/master/README.md) but, where to begin?

## Loading a [Contact](../blob/master/Infusionsoft/Generated/Contact.php)

Contacts are one of the many different objects available to load. Almost all loaded data will be an instance of `Infusionsoft_Base` making loading consistent by object ID. Every data load should be surrounded by a try/catch to ensure minimal losses of data throughout your own programs.

```php
$contact = new Infusionsoft_Contact($contactId);
```
This will fetch the `Contact` from Infusionsoft that is currently identified by `$contactId` and return it as an object, `Infusionsoft_Contact`.

To query Infusionsoft by a different field, use the [`DataService::query`](../blob/master/Infusionsoft/DataService.php#L117):

```php
DataService::query(Infusionsoft_Base $object, Array $queryData, int $limit = 1000, int $page = 0, $returnFields = false)
    // => Array of Infusionsoft_Base when a query succeeds.
```
#### Example:
```php
// Find all Contacts with first name 'Jon' in Controller.php
$contacts = DataService::query(new $Infusionsoft_Contact, array('FirstName' => 'Jon'));
// We could also optionally order our data by using the queryWithOrderBy
$contacts = DataService::queryWithOrderBy(new $Infusionsoft_Contact, array('FirstName' => 'Jon'), array('DateCreated' => 'DESC'));

// Inside of view.php we can display all of the contact names with something like
<?php foreach ($contacts as $contact) { ?>
    <p>
        <?= $contact->FirstName ?>
    </p>
<?php } ?>
```

### Loading a Contacts Data

So, we've loaded our contact but how do we use it? Well to begin, all contact data can now be referenced directly through our object! 

[Check out a reference of all Infusionsoft fields.](https://developer.infusionsoft.com/docs/table-schema/) (Click the table to expand all of the objects fields.)

#### Example
```php
$contact->id; // Note that any field will work here, including custom fields specific to your application!
$contact->FirstName;
$tagIds = explode(',', $contact->Groups); // This will create an array of all of the tag (group) ids
```

### Loading all Contacts with a given tag

In Infusionsoft, Tags (originally Group), are a good way to organize objects. To quickly pull all contacts with a common tag we could potentially use the [findByField](https://github.com/tanishalfelven/infusionsoft-php-sdk/wiki/DataService-Reference#findbyfield) - but the problem with this is that tags are stored in Infusionsoft as a string - if you try to use this method then it will get all contacts with ONLY the given tag. If they have another tag, this method will fail because the string is actually an array, delimited by commas. To get past this, we can use the `Infusionsoft_ContactGroupAssign`.

#### Example
```php
$tagId = 5;
$tagAssignedContacts = Infusionsoft_DataService::query(new Infusionsoft_ContactGroupAssign(), array('GroupId' => $tagId));
// $tagAssignedContacts now has a reference to all Contacts with the given $tagId
```