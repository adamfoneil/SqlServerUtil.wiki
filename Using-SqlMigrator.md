Use the `SqlMigrator<T>` class to copy data row-by-row within or across databases. The `T` generic argument specifies your identity column type. Support types are `int`, `long`, and `Guid`. `SqlMigrator` is intended for cloning or *deep copy* operations over related tables where you need to preserve relationships on copied rows as well as execute transformations on individual records. To get started, create a `migrator` object like this. (This example assumes a fictional `GetConnection` method that opens a `SqlConnection` in your app.)

```csharp
using (var cn = GetConnection())
{
    var migrator = await SqlMigrator<int>.InitializeAsync(cn);

    // now you're ready to migrate
}
```
This will create a schema in your database called `migrate` and a table called `KeyMap_int` that tracks the identity values of every record the `migrator` processes. This is how `SqlMigrator` ensures that it handles every record exactly once, and how it maps the source and generated identity values on each row processed.

There are two main methods to know about: [CopySelfAsync](https://github.com/adamosoftware/SqlIntegration/blob/master/SqlIntegration.Library/SqlMigrator.cs#L97) and [CopyAcrossAsync](https://github.com/adamosoftware/SqlIntegration/blob/master/SqlIntegration.Library/SqlMigrator.cs#L227). `CopySelf` operates on a single connection, used for cloning data within a database. `CopyAcross` does the same thing but to a second connection. Both methods call a lower-level implementation method [CopyRowsAsync](https://github.com/adamosoftware/SqlIntegration/blob/master/SqlIntegration.Library/SqlMigrator.cs#L118) that accepts a `DataTable` argument of source data.

Let's walk through an example where you need to copy select rows from three related tables. We start with the top-most table. This is adapted from an [existing integration test](https://github.com/adamosoftware/SqlIntegration/blob/master/Testing/SqlMigratorTest.cs#L42), re-written slightly to be slightly more concise.
```csharp
await migrator.CopySelfAsync(cn, "dbo", "Parent", "Id", 
    "[Id]=@id", new { id }, 
    onEachRow: (cmd, row) =>
    {
        cmd["Name"] = row["Name"].ToString() + " - copy";
    });
```