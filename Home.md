## FreeSql

[![Member project of .NET Core Community](https://img.shields.io/badge/member%20project%20of-NCC-9e20c9.svg)](https://github.com/dotnetcore)
[![nuget](https://img.shields.io/nuget/v/FreeSql.svg?style=flat-square)](https://www.nuget.org/packages/FreeSql) 
[![stats](https://img.shields.io/nuget/dt/FreeSql.svg?style=flat-square)](https://www.nuget.org/stats/packages/FreeSql?groupby=Version)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/dotnetcore/FreeSql/blob/master/LICENSE)

[中文](%E9%A6%96%E9%A1%B5) | **English**

[![Stargazers over time](https://starchart.cc/dotnetcore/FreeSql.svg)](https://starchart.cc/dotnetcore/FreeSql)

``FreeSql``是功能强大的 .NET ORM，支持 .NetFramework 4.0+、.NetCore 2.1+、Xamarin 等支持 NetStandard 所有运行平台。
- QQ群：4336577(已满)、8578575(在线)、52508226(在线)

- 欢迎微信关注 **dotNET搬砖队**，分享.NET Core+FreeSql相关技术栈

![分享.NET Core+FreeSql相关技术](https://pic.downk.cc/item/5f80867d1cd1bbb86bc67041.jpg)

## 特性

- [x] 支持 CodeFirst 迁移；
- [x] 支持 DbFirst 从数据库导入实体类，支持三种模板生成器；
- [x] 采用 ExpressionTree 高性能读取数据；
- [x] 支持深入的类型映射，比如pgsql的数组类型，堪称匠心制作；
- [x] 支持丰富的表达式函数；
- [x] 支持导航属性查询，和延时加载；
- [x] 支持同步/异步数据库操作方法，丰富多彩的链式查询方法；
- [x] 支持读写分离、分表分库，租户设计；
- [x] 支持多种数据库，MySql/SqlServer/PostgreSQL/Oracle/Sqlite/Firebird/达梦/神通/人大金仓/翰高/华为GaussDB/MsAccess；

## 学习指南

FreeSql 除了支持基本的增删查改功能外，还支持基于现有数据库创建模型（[DbFirst](DbFirst)），和支持基于模型创建数据库（[CodeFirst](CodeFirst))。

#### 基础

- [《学习FreeSql之一：添加数据》](%e6%b7%bb%e5%8a%a0)
- [《学习FreeSql之二：删除数据》](%e5%88%a0%e9%99%a4)
- [《学习FreeSql之三：修改数据》](%e4%bf%ae%e6%94%b9)
- [《学习FreeSql之四：查询数据》](%e6%9f%a5%e8%af%a2)
- [《仓储层Repository》](Repository)

#### 进阶

- [《CodeFirst模式开发介绍》](CodeFirst)
    - [《CodeFirst模式之一：实体特性》](%e5%ae%9e%e4%bd%93%e7%89%b9%e6%80%a7)
    - [《CodeFirst模式之二：FluentApi》](FluentApi)
    - [《CodeFirst模式之三：自定义特性》](%e8%87%aa%e5%ae%9a%e4%b9%89%e7%89%b9%e6%80%a7)
    - [《CodeFirst模式之四：类型映射》](%e7%b1%bb%e5%9e%8b%e6%98%a0%e5%b0%84)
    - [《CodeFirst模式之五：迁移结构》](CodeFirst#%e8%bf%81%e7%a7%bb%e7%bb%93%e6%9e%84)
- [《DbFirst模式开发介绍》](DbFirst)

#### 高级

- [《数据库事务》](%e4%ba%8b%e5%8a%a1)
- [《使用读写分离》](%e8%af%bb%e5%86%99%e5%88%86%e7%a6%bb)
- [《分表、分库》](%e5%88%86%e8%a1%a8%e5%88%86%e5%ba%93)
- [《租户》](%e7%a7%9f%e6%88%b7)
- [《返回数据》](%e8%bf%94%e5%9b%9e%e6%95%b0%e6%8d%ae)
- [《优化之：延时加载》](%e5%bb%b6%e6%97%b6%e5%8a%a0%e8%bd%bd)
- [《优化之：贪婪加载》](%e8%b4%aa%e5%a9%aa%e5%8a%a0%e8%bd%bd)
- [《Expression 表达式函数》](%e8%a1%a8%e8%be%be%e5%bc%8f%e5%87%bd%e6%95%b0)
- [《ADO》](ADO)
- [《AOP》](AOP)