FreeSql是一个功能强大的NETStandard库，用于对象关系映射程序(O/RM)，以便于开发人员能够使用 .NETStandard 对象来处理数据库，不必经常编写大部分数据访问代码。

## 特性

- [x] 支持 CodeFirst 迁移；
- [x] 支持 DbFirst 从数据库导入实体类，支持三种模板生成器；
- [x] 采用 ExpressionTree 高性能读取数据；
- [x] 支持深入的类型映射，比如pgsql的数组类型，堪称匠心制作；
- [x] 支持丰富的表达式函数；
- [x] 支持导航属性查询，和延时加载；
- [x] 支持同步/异步数据库操作方法，丰富多彩的链式查询方法；
- [x] 支持读写分离、分表分库，租户设计；
- [x] 支持多种数据库，MySql/SqlServer/PostgreSQL/Oracle/Sqlite/达梦；

* [FreeSql入门](https://github.com/2881099/FreeSql/wiki/FreeSql%e5%85%a5%e9%97%a8)
* [安装](https://github.com/2881099/FreeSql/wiki/%e5%ae%89%e8%a3%85)
* CURD(增删查改)
    * [添加](https://github.com/2881099/FreeSql/wiki/%e6%b7%bb%e5%8a%a0)
        * [单条添加](https://github.com/2881099/FreeSql/wiki/%e6%b7%bb%e5%8a%a0#%e6%8f%92%e5%85%a5)
        * [批量添加](https://github.com/2881099/FreeSql/wiki/%e6%b7%bb%e5%8a%a0#%e6%89%b9%e9%87%8f%e6%8f%92%e5%85%a5)
    * [删除](https://github.com/2881099/FreeSql/wiki/%e5%88%a0%e9%99%a4)
    * [修改](https://github.com/2881099/FreeSql/wiki/%e4%bf%ae%e6%94%b9)
        * [保存](https://github.com/2881099/FreeSql/wiki/%e4%bf%ae%e6%94%b9#%e4%bf%9d%e5%ad%98%e5%ae%9e%e4%bd%93)
        * [批量保存](https://github.com/2881099/FreeSql/wiki/%e4%bf%ae%e6%94%b9#%e6%89%b9%e9%87%8f%e4%bf%9d%e5%ad%98)
        * [更新指定的列](https://github.com/2881099/FreeSql/wiki/%e4%bf%ae%e6%94%b9#%e6%9b%b4%e6%96%b0%e6%8c%87%e5%ae%9a%e5%88%97)
        * [忽略](https://github.com/2881099/FreeSql/wiki/%e4%bf%ae%e6%94%b9#%e4%bf%9d%e5%ad%98%e5%ae%9e%e4%bd%93%ef%bc%8c%e5%bf%bd%e7%95%a5%e4%b8%80%e4%ba%9b%e5%88%97)
    * [添加或修改](https://github.com/2881099/FreeSql/wiki/%e6%b7%bb%e5%8a%a0%e6%88%96%e4%bf%ae%e6%94%b9)
    * [查询](https://github.com/2881099/FreeSql/wiki/%e6%9f%a5%e8%af%a2)
        * [分页](https://github.com/2881099/FreeSql/wiki/%e5%88%86%e9%a1%b5%e6%9f%a5%e8%af%a2)
        * [单表](https://github.com/2881099/FreeSql/wiki/%e5%8d%95%e8%a1%a8%e6%9f%a5%e8%af%a2)
        * [多表](https://github.com/2881099/FreeSql/wiki/%e5%a4%9a%e8%a1%a8%e6%9f%a5%e8%af%a2)
        * [利用导航属性](https://github.com/2881099/FreeSql/wiki/%e5%88%a9%e7%94%a8%e5%af%bc%e8%88%aa%e5%b1%9e%e6%80%a7)
        * [分组聚合](https://github.com/2881099/FreeSql/wiki/%e5%88%86%e7%bb%84%e8%81%9a%e5%90%88%e6%9f%a5%e8%af%a2)
        * [返回数据！！](https://github.com/2881099/FreeSql/wiki/%e8%bf%94%e5%9b%9e%e6%95%b0%e6%8d%ae)
        * [延时加载](https://github.com/2881099/FreeSql/wiki/%e5%bb%b6%e6%97%b6%e5%8a%a0%e8%bd%bd)
        * [贪婪加载！！](https://github.com/2881099/FreeSql/wiki/%e8%b4%aa%e5%a9%aa%e5%8a%a0%e8%bd%bd)
        * [LinqToSql](https://github.com/2881099/FreeSql/wiki/LinqToSql)
    * [仓储层Repository](https://github.com/2881099/FreeSql/wiki/Repository)
        * [过滤器](https://github.com/2881099/FreeSql/wiki/%e8%bf%87%e6%bb%a4%e5%99%a8)
        * [UnitOfWork](https://github.com/2881099/FreeSql/wiki/%e5%b7%a5%e4%bd%9c%e5%8d%95%e5%85%83)
        * [联级保存](https://github.com/2881099/FreeSql/wiki/%e8%81%94%e7%ba%a7%e4%bf%9d%e5%ad%98)
    * [DbContext](https://github.com/2881099/FreeSql/wiki/DbContext)
* [CodeFirst](https://github.com/2881099/FreeSql/wiki/CodeFirst)
    * [实体特性！！](https://github.com/2881099/FreeSql/wiki/%e5%ae%9e%e4%bd%93%e7%89%b9%e6%80%a7)
    * [外部配置实体](https://github.com/2881099/FreeSql/wiki/FluentApi)
    * [自定义特性](https://github.com/2881099/FreeSql/wiki/%e8%87%aa%e5%ae%9a%e4%b9%89%e7%89%b9%e6%80%a7)
    * [类型映射](https://github.com/2881099/FreeSql/wiki/%e7%b1%bb%e5%9e%8b%e6%98%a0%e5%b0%84)
    * [导航配置！！](https://github.com/2881099/FreeSql/wiki/%e5%ae%9e%e4%bd%93%e5%85%b3%e7%b3%bb)
    * [迁移结构](https://github.com/2881099/FreeSql/wiki/CodeFirst#%e8%bf%81%e7%a7%bb%e7%bb%93%e6%9e%84)
* [DbFirst](https://github.com/2881099/FreeSql/wiki/DbFirst)
    * [生成器](https://github.com/2881099/FreeSql.Tools)
* [表达式函数](https://github.com/2881099/FreeSql/wiki/%e8%a1%a8%e8%be%be%e5%bc%8f%e5%87%bd%e6%95%b0)
    * [字符串](https://github.com/2881099/FreeSql/wiki/%e8%a1%a8%e8%be%be%e5%bc%8f%e5%87%bd%e6%95%b0#%e5%ad%97%e7%ac%a6%e4%b8%b2)
    * [日期/时间](https://github.com/2881099/FreeSql/wiki/%e8%a1%a8%e8%be%be%e5%bc%8f%e5%87%bd%e6%95%b0#%e6%97%a5%e6%9c%9f)
    * [其他](https://github.com/2881099/FreeSql/wiki/%e8%a1%a8%e8%be%be%e5%bc%8f%e5%87%bd%e6%95%b0#%e8%a1%a8%e8%be%be%e5%bc%8f%e5%87%bd%e6%95%b0%e5%85%a8%e8%a7%88)
    * [自定义函数](https://github.com/2881099/FreeSql/wiki/%e8%a1%a8%e8%be%be%e5%bc%8f%e5%87%bd%e6%95%b0#%E8%87%AA%E5%AE%9A%E4%B9%89%E8%A1%A8%E8%BE%BE%E5%BC%8F%E5%87%BD%E6%95%B0v01123)
* [事务](https://github.com/2881099/FreeSql/wiki/%e4%ba%8b%e5%8a%a1)
* [AOP！！](https://github.com/2881099/FreeSql/wiki/AOP)
* [读写分离](https://github.com/2881099/FreeSql/wiki/%e8%af%bb%e5%86%99%e5%88%86%e7%a6%bb)
* [分区分表](https://github.com/2881099/FreeSql/wiki/%e5%88%86%e5%8c%ba%e5%88%86%e8%a1%a8)
* [租户](https://github.com/2881099/FreeSql/wiki/%e7%a7%9f%e6%88%b7)
* [性能](https://github.com/2881099/FreeSql/wiki/%e6%80%a7%e8%83%bd)
* [*你不知道的功能！！*](https://github.com/2881099/FreeSql/wiki/%E9%AA%9A%E6%93%8D%E4%BD%9C)
* [API参考](https://github.com/2881099/FreeSql/wiki/API)

## 使用指南

* FreeSql有什么特色功能
* Dapper比较
* EntityFramework比较

## 学习与交流

* [常见问题](https://github.com/2881099/FreeSql/wiki/%e5%b8%b8%e8%a7%81%e9%97%ae%e9%a2%98)
* [提交Issue](https://github.com/2881099/FreeSql/issues/new)

## 信息

* [更新日志](https://github.com/2881099/FreeSql/wiki/%e6%9b%b4%e6%96%b0%e6%97%a5%e5%bf%97)
