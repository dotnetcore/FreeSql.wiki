Ado 是 IFreeSql 下重要的对象之一，它包括所有对 SQL 操作的封装，类似 SqlHelper。

## 快速使用

1、查询 SQL 返回实体

```c#
//返回多条记录
List<T> list = fsql.Ado.Query<T>("select * from t1");

//返回单条记录
T item = fsql.Ado.QuerySingle("select * from t1 where id=@id", new { id = 1 });

//返回多个结果集
var result = fsql.Ado.Query<T1, T2>("select * from t1; select * from t2");
List<T1> list1 = result.Item1;
List<T2> list2 = result.Item2;
```

Ado 下面所有参数 object parms 都可以接受匿名对象，或者字典：

- new { id = 1, name = "xx" }
- new Dictionary\<string, object\> { ["id"] = 1, ["name"] = "xx" }

2、检测连接

```c#
bool isok = fsql.Ado.ExecuteConnectTest();
```

3、SqlHelper

fsql.Ado 还提供了 ExecuteReader、ExecuteDataSet、ExecuteDataTable、ExecuteNonQuery、ExecuteScalar 方法，使用起来等传统 SqlHelper 几乎一样。

---

4、CommandFluent

fsql.Ado 重载方法太多的情况下，建议使用 CommandFluent，例如存储过程：

```c#
DbParameter p2 = null;
fsql.Ado.CommandFluent("dbo.GetICMaxNum")
    .CommandType(CommandType.StoredProcedure)
    .CommandTimeout(60)

    .WithParameter("TableName", "tb1")
    .WithParameter("FInterID", null, p =>
    {
        p2 = p; //Output 参数
        p.DbType = DbType.Int32;
        p.Direction = ParameterDirection.Output;
    })
    .ExecuteNonQuery(); //提供 SqlHelper 的各种方式执行

Console.WriteLine(p2.Value);
```