The `DataService` class is used as a way to quickly load and edit data. It provides a good basic functionality to do so.

### [ping](../blob/master/Infusionsoft/DataService.php#L4)

```php
DataService::ping();
// => return true or false if our current connection settings respond correctly.
```

### [addCustomField](../blob/master/Infusionsoft/DataService.php#L9)
Add a custom field to the given Object Type. Warning: This sets the Tab/Header through the $groupId, but they have to already exist before `addCustomField` is called. This method should almost never be used in code, as it is much easier to explicitly add the custom field through the UI.

```php
addCustomField(Infusionsoft_Base &$object, string $displayName, Type $dataType, int $groupId);
// => return id of added field
```
### [delete](../blob/master/Infusionsoft/DataService.php#L24)
Delete the data. Be careful with this, as the object containing this data's data will be removed by _reference._

```php
delete(Infusionsoft_Base &$object, int $id);
```

### [findByField](../blob/master/Infusionsoft/DataService.php#L36)
Find Infusionsoft Objects by a given field.

```php
findByField(Infusionsoft_Base $object, string $field, $value);
// => return an object or array of objects with the given field and value.
```

### [query](../blob/master/Infusionsoft/DataService.php#L117)

This is the most common way to query for data, as it is so versatile. Using the given parameters any piece of data from Infusionsoft should be able to queried for. [Here](https://developer.infusionsoft.com/docs/table-schema/) you can find a reference of all Infusionsoft_Base objects (Each table is represented in the SDK as a subclass of Infusionsoft_Base) along with field references to each object.

```php
query(Infusionsoft_Base $object, array $queryData);
// => return an object or array of objects that represents the Infusionsoft record queried for
// Query data is structured as an associative array
$queryData = array(
    'FirstName' => 'tanishalfelven',
    'Email'     => 'halfelven@test.com',
);
```