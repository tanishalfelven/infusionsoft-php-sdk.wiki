The `DataService` class is used as a way to quickly load and edit data. It provides a good basic functionality to do so.

### [ping](../blob/master/Infusionsoft/DataService.php#L4)

```php
DataService::ping();
// => return true or FALSE if our current connection settings respond correctly.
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