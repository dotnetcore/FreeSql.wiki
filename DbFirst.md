FreeSql 支持 DbFirst 的开发模式，即先有数据库再有项目，这种传统的开发模式永远不会过时，适合老项目仍然在维护，或者数据库重构成本过高的项目。关系型数据库有许多成熟的运维和开发类配套工具，例如我们所关注的ER图工具 PowerDesigner，使用它可以更直观的查看表之间的关系。除了FreeSql作者同时在维护超过十年的[代码生成器dotnetGen](https://github.com/2881099/dotnetGen_postgresql)项目，它是一款支持超快速开发且高度可控的解决方案，作者非常喜欢 DbFirst 的开发模式，因此在 FreeSql for DbFirst 功能上会有不错的支持。

DbFirst 提供了不同数据库的表结构查询适配，配合模板生成器实现从数据库导入模型到c#代码中。

```csharp
static IFreeSql fsql = new FreeSql.FreeSqlBuilder()
    .UseConnectionString(FreeSql.DataType.MySql, "Data Source=127.0.0.1;Port=3306;User ID=root;Password=root;Initial Catalog=cccddd;Charset=utf8;SslMode=none;Max pool size=10")
    .Build(); //请务必定义成 Singleton 单例模式
```

### 获取所有数据库

```csharp
var t1 = fsql.DbFirst.GetDatabases();
//返回字符串数组, ["cccddd", "test"]
```

### 获取指定数据库的表信息

```csharp
var t2 = fsql.DbFirst.GetTablesByDatabase(fsql.DbFirst.GetDatabases()[0]);
//返回包括表、列详情、主键、唯一键、索引、外键、备注等等
```

## 安装 dotnet-tool 生成实体类（推荐使用）

> dotnet tool install -g FreeSql.Generator

新建目录，在地址栏输入 cmd 快速打开命令窗口，输入命令：

> FreeSql.Generator --help

命令行工具生成实体类极大好处，后续再次生成覆盖操作等于一键完成，并且支持 Mac/Linux 平台。

## 安装 Winform 生成器（停止更新）

源码地址：[https://github.com/2881099/FreeSql.Tools](https://github.com/2881099/FreeSql.Tools)
> 作者：[mypeng1985](https://github.com/mypeng1985) 开发了两个版本

![image](https://user-images.githubusercontent.com/16286519/76141354-4790e980-609e-11ea-869b-bb2c6980d98f.png)

![image](https://user-images.githubusercontent.com/16286519/58793525-e0cf3300-8628-11e9-8959-d2efed685843.png)

## 参考资料

* [《CodeFirst模式开发介绍》](https://github.com/2881099/FreeSql/wiki/CodeFirst)
    * [《CodeFirst模式之一：实体特性》](https://github.com/2881099/FreeSql/wiki/%e5%ae%9e%e4%bd%93%e7%89%b9%e6%80%a7)
    * [《CodeFirst模式之二：FluentApi》](https://github.com/2881099/FreeSql/wiki/FluentApi)
    * [《CodeFirst模式之三：自定义特性》](https://github.com/2881099/FreeSql/wiki/%e8%87%aa%e5%ae%9a%e4%b9%89%e7%89%b9%e6%80%a7)
    * [《CodeFirst模式之四：类型映射》](https://github.com/2881099/FreeSql/wiki/%e7%b1%bb%e5%9e%8b%e6%98%a0%e5%b0%84)
    * [《CodeFirst模式之五：迁移结构》](https://github.com/2881099/FreeSql/wiki/CodeFirst#%e8%bf%81%e7%a7%bb%e7%bb%93%e6%9e%84)