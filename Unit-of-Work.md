[中文](%e5%b7%a5%e4%bd%9c%e5%8d%95%e5%85%83) | **English**

Unit of work can put multiple repositories into one unit for internal management and execution, and finally execute all operations through `Commit`. Unit of work internally uses database transactions.

```csharp
static IFreeSql fsql = new FreeSql.FreeSqlBuilder()
    .UseConnectionString(FreeSql.DataType.MySql, connectionString)
    //Automatically synchronize the entity structure to the database.
    .UseAutoSyncStructure(true) 
    //Be sure to define as singleton mode
    .Build(); 
```

## Usage

```csharp
using (var uow = fsql.CreateUnitOfWork())
{
  var songRepo = fsql.GetRepository<Song>();
  var userRepo = fsql.GetRepository<User>();
  songRepo.UnitOfWork = uow; //Manually bind unit of work
  userRepo.UnitOfWork = uow;

  songRepo.Insert(new Song());
  userRepo.Update(...);

  uow.Orm.Insert(new Song()).ExecuteAffrows();
  //Note: uow.Orm and fsql are both IFreeSql
  //uow.Orm CRUD and uow are the same transaction (understood as temporary IFreeSql)
  //fsql CRUD and uow are not in the same transaction

  uow.Commit();
}
```

Reference: [Use TransactionalAttribute + UnitOfWorkManager in ASP.NET Core to achieve multiple transaction propagation](DI-UnitOfWorkManager)

## External Transaction

```csharp
// Scenario: An open Connection and Transaction already exist
using (var conn = new Microsoft.Data.SqlClient.SqlConnection("..."))
{
    conn.Open();
    using (var tran = conn.BeginTransaction())
    {
        // 1. Native/Dapper operation
        // command.Transaction = tran;
        // command.ExecuteNonQuery();

        // 2. Bridging to FreeSql
        // Create an adapter using extension methods, passing in the existing tran
        using (var uow = fsql.CreateUnitOfWork(tran)) 
        {
            // Repositories or Orms obtained under this uow will use the passed-in tran
            var repo = uow.GetRepository<MyEntity>();
            repo.Insert(new MyEntity { Name = "FreeSql Insert" });
            
            // Or directly use Orm
            uow.Orm.Insert(new MyEntity { Name = "Direct Orm Insert" }).ExecuteAffrows();

            // The Commit here only triggers FreeSql events, it does not commit the physical transaction
            uow.Commit(); 
        }

        // 3. The actual commit is controlled by the outermost layer
        tran.Commit();
    }
}
```

## Interface Definition

The `uow.GetOrBeginTransaction()` method can get the transaction object.

```csharp
public interface IUnitOfWork : IDisposable
{
  /// <summary>
  /// The object Select/Delete/Insert/Update/InsertOrUpdate is consistent with the unit of work transaction and can be omitted to pass WithTransaction
  /// </summary>
  IFreeSql Orm { get; }

  /// <summary>
  /// Open the transaction, or return to the opened transaction
  /// </summary>
  /// <param name="isCreate">If the transaction is not opened, then open</param>
  /// <returns></returns>
  DbTransaction GetOrBeginTransaction(bool isCreate = true);

  IsolationLevel? IsolationLevel { get; set; }

  void Commit();

  void Rollback();

  /// <summary>
  /// Entity change tracking within the unit of work
  /// </summary>
  DbContext.EntityChangeReport EntityChangeReport { get; }
}
```

## Entity Changing Event

Global Settings:

```csharp
fsql.SetDbContextOptions(opt => {
  opt.OnEntityChange = report => {
    Console.WriteLine(report);
  };
});
```

Individual Settings:

```csharp
var uow = fsql.CreateUnitOfWork();
uow.OnEntityChange = report => {
  Console.WriteLine(report);
};
```

The parameter `report` is a list collection, and the type of the collection elements is defined as follows:

```csharp
public class ChangeInfo {
  public object Object { get; set; }
  public EntityChangeType Type { get; set; }
  /// <summary>
  /// When Type = Update, get the object before the update
  /// </summary>
  public object BeforeObject { get; set; }
}
public enum EntityChangeType { Insert, Update, Delete, SqlRaw }
```

| Type of Change | Description |
| -- | -- |
| Insert | The entity object is inserted |
| Update | The entity object is updated |
| Delete | The entity object is deleted |
| SqlRaw | SQL statement executed |

SqlRaw currently has two special features:
- When the navigation properties are updated in the many-to-many cascade, delete the relevant data in the intermediate table.
- The common repository `BaseRepository` has a Delete method, and the parameter is an expression, not an entity.

```csharp
int Delete(Expression<Func<TEntity, bool>> predicate);
```

`DbContext.SaveChanges` or Repository's Insert/Update/Delete method of the entity, or `UnitOfWork.Commit` operation will trigger this event at most once.

## Reference

- [《Tenant》](%e7%a7%9f%e6%88%b7)
- [《Using Read/Write Separation》](%e8%af%bb%e5%86%99%e5%88%86%e7%a6%bb)
- [《Sharding Tables and Database》](%e5%88%86%e8%a1%a8%e5%88%86%e5%ba%93)
- [《Repository Layer》](Repository-Layer)
- [《Filters and Global Filters》](Filters-and-Global-Filters)
- [《AOP》](AOP)
- [《DbContext》](Batabase-Context)