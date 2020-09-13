## 基础信息比较

| 功能项 | EFCore | SqlSugar | FreeSql |
| --- | --- | --- | --- |
| 出生时间 | 2015年(约) | 2014年(约) | 2018年12月 |
| 开源协议 | Apache-2.0 | Apache-2.0 | MIT |
| 单元测试数量 | 很多 | 无 | 5500+ |
| github star | 9.5k+ | 3.1k+ | 2.1k+ |
| github issues | 活跃 | 不活跃 | 活跃 |
| 支持平台 | .NETCore | .NET4.5+、.NETCore | .NET4.0+、.NETCore |
| 支持数据库 | 很多 | SqlServer/MySql/Sqlite/Oracle | 很多，并且行为一致 |
| 生命周期 | Scoped | Scoped | Singleton |
| 使用方式 | DbContext | SugarClient | IFreeSql、Repository |

FreeSql 支持 MySql/SqlServer/PostgreSQL/Oracle/Sqlite/Firebird/达梦/人大金仓/神舟通用/Access。

ORM 都有自已看家本领，本文主要按 FreeSql 提供的功能进行列举比较，如有冒犯请见谅，也欢迎向 FreeSql 提出功能建议。

由于比较的功能各 ORM 实现的深度、层次不一样，比如 EFCore 只支持 SqlServer 2012+，FreeSql 支持 SqlServer 2005+，因此很难彻底比较：

- 本文比较的功能 FreeSql 每种数据库基本都有提供，不像 EFCore 偏心偏科 SqlServer
- 本文只比较官方提供的功能（不包含第三方扩展）

## 整体功能比较

| 功能项 | EFCore | SqlSugar | FreeSql |
| --- | --- | --- | --- |
| CodeFirst 根据实体类型，创建表结构 | ✔ | ✔ | ✔ |
| CodeFirst 根据实体类型，对比表结构 | ✔ | - | ✔ |
| CodeFirst 根据实体类型注释，迁移表结构备注 | - | - | ✔ |
| CodeFirst FluentApi | ✔ | - | ✔ |
| CodeFirst FluentApi 语法兼容 EFCore | ✔ | - | ✔ |
| CodeFirst 实体特性兼容 EFCore | ✔ | - | ✔ |
| CodeFirst 自定义实体特性(Aop) | - | ✔ | ✔ |
| CodeFirst 类型转换映射(MapType) | ✔ | - | ✔ |
| DbFirst 根据数据库，生成实体类 | ✔ | ✔ | ✔ |
| 导航属性(OneToOne) | ✔ | - | ✔ |
| 导航属性(ManyToOne) | ✔ | - | ✔ |
| 导航属性(OneToMany) | ✔ | - | ✔ |
| 导航属性(ManyToMany) | - | - | ✔ |
| 导航属性(Parent) [父子关系的实体类](https://github.com/2881099/FreeSql/wiki/%e6%9f%a5%e8%af%a2%e7%88%b6%e5%ad%90%e5%85%b3%e7%b3%bb) | - | - | ✔ |
| 导航属性延时加载、贪婪加载、级联保存 | ✔ | - | ✔ |
| 自定义表达式树解析 | - | - | ✔ |
| 全局过滤器 | ✔ | - | ✔ |
| 事务 | ✔ | ✔ | ✔ |
| 读写分离 | - | ✔ | ✔ |
| 分表分库 | - | - | ✔ |
| 仓储 Repository | - | - | ✔ |
| 工作单元 UnitOfWork | - | - | ✔ |
| 工作单元管理器 UnitOfWorkManager | - | - | ✔ |
| DbContext 状态管理 | ✔ | - | ✔ |

## CRUD 功能比较

| 功能项 | EFCore | SqlSugar | FreeSql |
| --- | --- | --- | --- |
| 插入(单条) | ✔ | ✔ | ✔ | |
| 插入时，忽略/指定列 | - | ✔ | ✔ |
| 插入时，参数化 | ✔ | ✔ | ✔ |
| 插入时，无参数化 | - | - | ✔ |
| 插入时，获取对应的 SQL | - | ✔ | ✔ |
| 插入时，返回影响的行数 | - | ✔ | ✔ |
| 插入时，返回插入后的自增值 | ✔ | ✔ | ✔ |
| 插入时，返回插入后的记录 | - | - | ✔ |
| 插入时，统一审计属性值 | - | - | ✔ |
| 插入时，改变映射的表名 | - | ✔ | ✔ |
| 插入时，Insert Ignore Into | - | - | ✔ |
| 插入时，On Duplicate Key Update | - | - | ✔ |
| 插入时，On Conflict Do Update | - | - | ✔ |
| 批量插入 [性能测试结果](https://www.cnblogs.com/kellynic/p/10557882.html) | - | ✔ | ✔ | 
| 批量插入时，自动分批 [参考文档](https://github.com/dotnetcore/FreeSql/wiki/%E6%B7%BB%E5%8A%A0#2%E6%89%B9%E9%87%8F%E6%8F%92%E5%85%A5) | - | - | ✔ |
| 批量插入时，使用BulkCopy | - | - | ✔ |
| 更新(单条) | ✔ | ✔ | ✔ |
| 更新时，动态条件 | - | ✔ | ✔ |
| 更新时，根据实体对象更新 | - | ✔ | ✔ |
| 更新时，根据状态管理只更新有变化的属性 | ✔ | - | ✔ |
| 更新时，忽略/指定列 | - | ✔ | ✔ |
| 更新时，原子性 set num=num+1 | - | ✔ | ✔ |
| 更新时，指定条件 | - | ✔ | ✔ |
| 更新时，自动附加全局过滤器条件 | - | - | ✔ |
| 更新时，不需要先查询数据 | - | ✔ | ✔ |
| 更新时，使用乐观行锁 | ✔ | - | ✔ |
| 更新时，使用悲观锁 | - | - | ✔ |
| 更新时，返回影响的行数 | - | ✔ | ✔ |
| 更新时，返回插入后的记录 | - | - | ✔ |
| 批量更新 | - | - | ✔ |
| 删除(单条) | ✔ | ✔ | ✔ |
| 删除时，动态条件 | - | ✔ | ✔ |
| 删除时，指定条件 | - | ✔ | ✔ |
| 删除时，自动附加全局过滤器条件 | - | - | ✔ |
| 删除时，不需要先查询数据 | - | ✔ | ✔ |
| 删除时，返回影响的行数 | - | ✔ | ✔ |
| 删除时，返回插入后的记录 | - | - | ✔ |
| 级联保存 | ✔ | - | ✔ |
| 添加或更新 | - | ✔ | ✔ |
| 添加或更新，自动适配 merge into [参考文档](https://github.com/dotnetcore/FreeSql/wiki/%E6%B7%BB%E5%8A%A0%E6%88%96%E4%BF%AE%E6%94%B9) | - | - | ✔ |
| 批量编辑保存 [参考文档](https://github.com/dotnetcore/FreeSql/wiki/%E6%B7%BB%E5%8A%A0%E6%88%96%E4%BF%AE%E6%94%B9#3beginedit-%E6%89%B9%E9%87%8F%E7%BC%96%E8%BE%91) | ✔ | - | ✔ |
| 查询(单条) | ✔ | ✔ | ✔ |
| 查询时，动态条件 | - | ✔ | ✔ |
| 查询时，动态过滤条件 [参考文档](https://github.com/dotnetcore/FreeSql/wiki/%E6%9F%A5%E8%AF%A2#%E7%89%B9%E5%88%AB%E4%BB%8B%E7%BB%8D-wheredynamicfilter) | - ✔ | ✔ |
| 查询时，分页 | ✔ | ✔ | ✔ |
| 查询时，分页支持 SqlServer2008 | - | ✔ | ✔ |
