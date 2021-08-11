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

## 参考资料

- [《多表查询》](%e5%a4%9a%e8%a1%a8%e6%9f%a5%e8%af%a2)
- [《返回数据》](%e8%bf%94%e5%9b%9e%e6%95%b0%e6%8d%ae)
- [《LinqToSql》](LinqToSql)
- [《仓储层Repository》](Repository)
- [《过滤器、全局过滤器》](%e8%bf%87%e6%bb%a4%e5%99%a8)
- [《优化之：延时加载》](%e5%bb%b6%e6%97%b6%e5%8a%a0%e8%bd%bd)
- [《优化之：贪婪加载》](%e8%b4%aa%e5%a9%aa%e5%8a%a0%e8%bd%bd)
- [《Expression 表达式函数》](%e8%a1%a8%e8%be%be%e5%bc%8f%e5%87%bd%e6%95%b0)
- [《性能》](%e6%80%a7%e8%83%bd)
- [《租户》](%e7%a7%9f%e6%88%b7)
- [《分表、分库》](%e5%88%86%e8%a1%a8%e5%88%86%e5%ba%93)
