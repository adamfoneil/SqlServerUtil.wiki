Use the `SqlMigrator<T>` class to copy data row-by-row within or across databases. The `T` generic argument specifies your identity column type. Support types are `int`, `long`, and `Guid`. `SqlMigrator` is intended for cloning or *deep copy* operations over related tables where you need to preserve relationships on copied rows as well as execute transformations on individual records. To get started, create a `migrator` object like this. (This example assumes a fictional `GetConnection` method that opens a `SqlConnection` in your app.)

```csharp
using (var cn = GetConnection())
{
    var migrator = await SqlMigrator<int>.InitializeAsync(cn);

    // now you're ready to migrate
}
```
This will create a schema in your database called `migrate` and a table called `KeyMap_int` that tracks the identity values of every record the `migrator` processes.