The `DataService` class is used as a way to quickly load and edit data. It provides a good basic functionality to do so.

### [ping](infusionsoft-php-sdk/blob/master/Infusionsoft/DataService.php#L4)

```php
DataService::ping();
// => return true or FALSE if our current connection settings respond correctly.
```

### [addCustomField](infusionsoft-php-sdk/blob/master/Infusionsoft/DataService.php#L9)

```php
addCustomField(Infusionsoft_Base &$object, string $displayName, Type $dataType, $groupId);
// => return id of added field
```
### [delete](infusionsoft-php-sdk/blob/master/Infusionsoft/DataService.php#L24)
Delete the data. Be careful with this, as the object containing this data's data will be removed by _reference._

```php
delete(Infusionsoft_Base &$object, int $id);
```