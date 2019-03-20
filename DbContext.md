FreeSql.DbContext 实现类似 EFCore 的使用方法，每个 DbContext 是以事务的方式存在，最终通过 SaveChanges 方法提交事务。

## 安装

> dotnet add package FreeSql.DbContext

## 如何使用

1、在 OnConfiguring 方法上配置与 IFreeSql 关联

```csharp
public class SongContext : DbContext {

    public DbSet<Song> Songs { get; set; }
    public DbSet<Song> Tags { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder builder) {
        builder.UseFreeSql(dbcontext_01.Startup.Fsql);
    }
}


public class Song {
    [Column(IsIdentity = true)]
    public int Id { get; set; }
    public DateTime? Create_time { get; set; }
    public bool? Is_deleted { get; set; }
    public string Title { get; set; }
    public string Url { get; set; }

    public virtual ICollection<Tag> Tags { get; set; }
}
public class Song_tag {
    public int Song_id { get; set; }
    public virtual Song Song { get; set; }

    public int Tag_id { get; set; }
    public virtual Tag Tag { get; set; }
}

public class Tag {
    [Column(IsIdentity = true)]
    public int Id { get; set; }
    public int? Parent_id { get; set; }
    public virtual Tag Parent { get; set; }

    public decimal? Ddd { get; set; }
    public string Name { get; set; }

    public virtual ICollection<Song> Songs { get; set; }
    public virtual ICollection<Tag> Tags { get; set; }
}
```

使用的时候与 EFCore 类似：

```csharp
long id = 0;

using (var ctx = new SongContext()) {

    id = await ctx.Songs.Insert(new Song { }).ExecuteIdentityAsync();
    var item = await ctx.Songs.Select.Where(a => a.Id == id).FirstAsync();

    throw new Exception("回滚，不提交事务");
}
```

2、注入方式使用

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddSingleton<IFreeSql>(Fsql);
    services.AddFreeDbContext<SongContext>(options => options.UseFreeSql(Fsql));
}
```

在 mvc 中获取：

```csharp
IFreeSql _orm;
public ValuesController(SongContext songContext) {
}
```

## 优先级

OnConfiguring > AddFreeDbContext

## 说明

- DbContext 内第一个添加、删除、或修改的操作，会开启事务，如果只做查询不会打开事务；
- DbContext 内所有操作，使用同一个事务；
- 可多次执行 SaveChanges 方法，执行完后事务销毁，直到下一次事务开启；
- 每个 DbContext 实例的事务是独立的；
- 事务支持异步方法；

## 参考资料

- [《分区、分表、分库》](https://github.com/2881099/FreeSql/wiki/%e5%88%86%e5%8c%ba%e5%88%86%e8%a1%a8)
- [《租户》](https://github.com/2881099/FreeSql/wiki/%e7%a7%9f%e6%88%b7)
- [《过滤器、全局过滤器》](https://github.com/2881099/FreeSql/wiki/%e8%bf%87%e6%bb%a4%e5%99%a8)
- [《UnitOfWork》](https://github.com/2881099/FreeSql/wiki/%e5%b7%a5%e4%bd%9c%e5%8d%95%e5%85%83)
