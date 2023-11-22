[中文](%E5%88%86%E9%A1%B5%E6%9F%A5%E8%AF%A2) | **English**

```csharp
static IFreeSql fsql = new FreeSql.FreeSqlBuilder()
    .UseConnectionString(FreeSql.DataType.MySql, connectionString)
    .Build(); //Be sure to define as singleton mode

class Topic {
    [Column(IsIdentity = true)]
    public int Id { get; set; }
    public string Title { get; set; }
    public int Clicks { get; set; }
    public DateTime CreateTime { get; set; }

    public int CategoryId { get; set; }
}
```

## 20 data per page, query page 1

```csharp
var list = fsql.Select<Topic>()
    .Where(a => a.Id > 10)
    .Count(out var total) //Total number of records
    .Page(1, 20)
    .Tolist();
```

> Count(out var total) is a synchronous method, because out does not support asynchrony. If you mind, you can execute it separately as follows:

```csharp
var select = fsql.Select<Topic>()
    .Where(a => a.Id > 10);
var total = await select.CountAsync();
var list = await select.Page(1, 20).ToListAsync();
```

## Optimization

For the previous versions of `SqlServer 2012`, use `row_number` for pagination;

For `SqlServer 2012+` version, using the latest `fetch next rows` pagination;

## API

| Methods | Return | Parameters | Description |
| ------------- | - | - | - |
| ToSql | string | | Return the SQL statement to be executed |
| ToList | List\<T1\> | | Execute SQL query, and return the records of all the fields of the `T1` entity. If there are navigation properties, they will be queried and returned together. If the record does not exist, a list with `Count` of `0` will be returned. |
| ToList\<T\> | List\<T\> | Lambda | Execute SQL query, and return the record of the specified fields. If the record does not exist, a list with `Count` of `0` will be returned. |
| ToList\<T\> | List\<T\> | string field | Execute SQL query, and return the record of the specified fields of the parameters, and receive it as a tuple or basic type (`int`, `string`, `long`). If the record does not exist, a list with `Count` of `0` will be returned. |
| 【Pagination】 |
| Count | long | | Number of records queried |
| Count | \<this\> | out long | The number of records to be queried, returned in the form of parameter with `out` |
| Skip | \<this\> | int offset | Query the number of rows shifted backward |
| Offset | \<this\> | int offset | Query the number of rows shifted backward |
| Limit | \<this\> | int limit | Number of query data |
| Take | \<this\> | int limit | Number of query data |
| Page | \<this\> | int pageIndex, int pageSize | Pagination |

## Reference

- [《Query from Multi Tables》](Query-from-Multi-Tables)
- [《Return Data》](Return-Data)
- [《LinqToSql》](Linq-to-Sql)
- [《Repository Layer》](Repository-Layer)
- [《Filters and Global Filters》](Filters-and-Global-Filters)
- [《FreeSql Optimization: Lazy Loading》](Lazy-Loading)
- [《FreeSql Optimization: Greed Loading》](Greed-Loading)
- [《Expression Function》](%e8%a1%a8%e8%be%be%e5%bc%8f%e5%87%bd%e6%95%b0)
- [《Performance》](Performance)
- [《Tenant》](%e7%a7%9f%e6%88%b7)
- [《Sharding Tables and Database》](%e5%88%86%e8%a1%a8%e5%88%86%e5%ba%93)
