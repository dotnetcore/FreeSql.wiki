[中文](%e5%ae%89%e8%a3%85) | **English**

## Version

FreeSql is a `.NET Standard 2.0` library, which only supports applications of `.NET Framework 4.0`, `.NET Core` or higher.

## Install

```
dotnet add package FreeSql
dotnet add package FreeSql.DbContext
dotnet add package FreeSql.Provider.MySqlConnector
```

## Packages

| Package Name | Version | Description | NuGet|
|--------------|  ------- | --- | ------  |
| [FreeSql.Repository](Repository) | NETStandard2.0、net45、net40 | Common Repository + UoW |**[![NuGet](https://buildstats.info/nuget/FreeSql.Repository)](https://www.nuget.org/packages/FreeSql.Repository)** |
| FreeSql.Provider.MySql | NETStandard2.0、net45、net40 | Based on MySql.Data (Oracle official) |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.MySql)](https://www.nuget.org/packages/FreeSql.Provider.MySql)** |
| FreeSql.Provider.MySqlConnector | NETStandard2.0、net45 | Based on MySqlConnector |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.MySqlConnector)](https://www.nuget.org/packages/FreeSql.Provider.MySqlConnector)** |
| FreeSql.Provider.PostgreSQL | NETStandard2.0、net45 | Based on PostgreSQL 9.5+ |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.PostgreSQL)](https://www.nuget.org/packages/FreeSql.Provider.PostgreSQL)** |
| FreeSql.Provider.SqlServer | NETStandard2.0、net45、net40 | Support SqlServer 2005+, based on Microsoft.Data.SqlClient |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.SqlServer)](https://www.nuget.org/packages/FreeSql.Provider.SqlServer)** |
| FreeSql.Provider.SqlServerForSystem | NETStandard2.0、net45、net40 | Support SqlServer 2005+, based on Microsoft.Data.SqlClient |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.SqlServerForSystem)](https://www.nuget.org/packages/FreeSql.Provider.SqlServerForSystem)** |
| FreeSql.Provider.Sqlite | NETStandard2.0、net45、net40 | |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.Sqlite)](https://www.nuget.org/packages/FreeSql.Provider.Sqlite)** |
| FreeSql.Provider.Duckdb | NETStandard2.0 | Based on DuckDB.NET.Data.Full |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.Duckdb)](https://www.nuget.org/packages/FreeSql.Provider.Duckdb)** |
| FreeSql.Provider.ClickHouse | NETStandard2.1 | Based on ClickHouse.Client |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.ClickHouse)](https://www.nuget.org/packages/FreeSql.Provider.ClickHouse)** |
| FreeSql.Provider.QuestDb | NETStandard2.0 | Based on Npgsql 和 RestApi |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.QuestDb)](https://www.nuget.org/packages/FreeSql.Provider.QuestDb)** |
| FreeSql.Provider.Oracle | NETStandard2.0、net45、net40 |Oracle.ManagedDataAccess.Core |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.Oracle)](https://www.nuget.org/packages/FreeSql.Provider.Oracle)** |
| FreeSql.Provider.OracleOledb | NETStandard2.0、net45、net40 | Based on OLEDB. US7ASCII Chinese garbled code problem |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.OracleOledb)](https://www.nuget.org/packages/FreeSql.Provider.OracleOledb)** |
| FreeSql.Provider.Firebird | NETStandard2.0、net452 | FirebirdSql.Data.FirebirdClient|**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.Firebird)](https://www.nuget.org/packages/FreeSql.Provider.Firebird)** |
| FreeSql.Provider.MsAccess | NETStandard2.0、net45、net40 | |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.MsAccess)](https://www.nuget.org/packages/FreeSql.Provider.MsAccess)** |
| FreeSql.Provider.Dameng | NETStandard2.0、net45、net40 | Based on Dameng Database |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.Dameng)](https://www.nuget.org/packages/FreeSql.Provider.Dameng)** |
| FreeSql.Provider.ShenTong | NETStandard2.0、net45、net40 | Based on ShenTong Database |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.ShenTong)](https://www.nuget.org/packages/FreeSql.Provider.ShenTong)** |
| FreeSql.Provider.KingbaseES | NETStandard2.0、net461 | Based on KingbaseEs V008R003 |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.KingbaseES)](https://www.nuget.org/packages/FreeSql.Provider.KingbaseES)** |
| FreeSql.Provider.GBase | NETStandard2.0、net461 | Based on GBase |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.GBase)](https://www.nuget.org/packages/FreeSql.Provider.GBase)** |
| FreeSql.Provider.Xugu | NETStandard2.0、net461 | Based on Xugu |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.Xugu)](https://www.nuget.org/packages/FreeSql.Provider.Xugu)** |
| [FreeSql.Provider.Odbc](https://github.com/2881099/FreeSql/tree/master/Providers/FreeSql.Provider.Odbc) | NETStandard2.0、net45、net40 | Based on ODBC |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.Odbc)](https://www.nuget.org/packages/FreeSql.Provider.Odbc)** |
| [FreeSql.Provider.Custom](https://github.com/2881099/FreeSql/tree/master/Providers/FreeSql.Provider.Custom) | NETStandard2.0、net45、net40 | Custom database provider |**[![NuGet](https://buildstats.info/nuget/FreeSql.Provider.Custom)](https://www.nuget.org/packages/FreeSql.Provider.Custom)** |
| FreeSql.Extensions.LazyLoading | NETStandard2.0、net45、net40 | Lazy loading extensions |**[![NuGet](https://buildstats.info/nuget/FreeSql.Extensions.LazyLoading )](https://www.nuget.org/packages/FreeSql.Extensions.LazyLoading )** |
| FreeSql.Extensions.JsonMap | NETStandard2.0、net45、net40 | Json serialization extensions |**[![NuGet](https://buildstats.info/nuget/FreeSql.Extensions.JsonMap)](https://www.nuget.org/packages/FreeSql.Extensions.JsonMap)** |
| FreeSql.Extensions.Linq | NETStandard2.0、net45、net40 | LinqToSql IQueryable extensions |**[![NuGet](https://buildstats.info/nuget/FreeSql.Extensions.Linq )](https://www.nuget.org/packages/FreeSql.Extensions.Linq)** |
| FreeSql.Extensions.BaseEntity | NETStandard2.0 | |**[![NuGet](https://buildstats.info/nuget/FreeSql.Extensions.BaseEntity)](https://www.nuget.org/packages/FreeSql.Extensions.BaseEntity)** |
| FreeSql.Generator | NETCoreapp3.1 | Generate entity classes from the database. [How does it work?](https://www.cnblogs.com/igeekfan/p/freesql-generator.html) |**[![NuGet](https://buildstats.info/nuget/FreeSql.Generator )](https://www.nuget.org/packages/FreeSql.Generator )** |

## Guide

FreeSql supports basic CURD. In addition, it also supports creating models based on existing databases ([DbFirst](DbFirst)), and supports creating databases based on models ([CodeFirst](CodeFirst)).

#### Getting Started

- [《FreeSql 101, Part 1: Insert Data》](Insert-Data)
- [《FreeSql 101, Part 2: Delete Data》](Delete-Data)
- [《FreeSql 101, Part 3: Update Data》](Update-Data)
- [《FreeSql 101, Part 4: Query Data》](Query-Data)
- [《Repository Layer》](Repository-Layer)

#### Deep Learning

- [《Introduction to Codefirst Mode》](CodeFirst)
    - [《CodeFirst Mode, Part 1: Entity Attributes》](%E5%AE%9E%E4%BD%93%E7%89%B9%E6%80%A7)
    - [《CodeFirst Mode, Part 2: FluentApi》](FluentApi)
    - [《CodeFirst Mode, Part 3: Custom Attributes》](%e8%87%aa%e5%ae%9a%e4%b9%89%e7%89%b9%e6%80%a7)
    - [《CodeFirst Mode, Part 4: Type Mapping》](%e7%b1%bb%e5%9e%8b%e6%98%a0%e5%b0%84)
    - [《CodeFirst Mode, Part 5: Migration Structure》](CodeFirst#%e8%bf%81%e7%a7%bb%e7%bb%93%e6%9e%84)
- [《Introduction to DbFirst Mode》](DbFirst)

#### Advanced

- [《Database Transaction》](%e4%ba%8b%e5%8a%a1)
- [《Using Read/Write Separation》](%e8%af%bb%e5%86%99%e5%88%86%e7%a6%bb)
- [《Sharding Tables and Database》](%e5%88%86%e8%a1%a8%e5%88%86%e5%ba%93)
- [《Tenant》](%e7%a7%9f%e6%88%b7)
- [《Return Data》](Return-Data)
- [《FreeSql Optimization: Lazy Loading》](Lazy-Loading)
- [《FreeSql Optimization: Greed Loading》](Greed-Loading)
- [《Expression Function》](%e8%a1%a8%e8%be%be%e5%bc%8f%e5%87%bd%e6%95%b0)
- [《AOP》](AOP)