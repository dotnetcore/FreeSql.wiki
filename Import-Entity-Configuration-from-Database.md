[中文](%e5%af%bc%e5%85%a5%e6%95%b0%e6%8d%ae%e5%ba%93%e7%89%b9%e6%80%a7) | **English**

This situation can be solved: the database is "with primary key + self-increment", but the entity is not configured with the corresponding attributes.

Import primary key and self-increment information from the database, apply DbFirst mode, no need to set `[Column(IsPrimary)]` or ConfigEntity on the entity type:

```csharp
fsql.CodeFirst.IsConfigEntityFromDbFirst = true;
```

This function is currently available for mysql/sqlserver/postgresql/oracle.

> Enabling this function will increase the first execution time (the time consumption is related to the number of tables)

## Priority

Database configuration> Entity Attribute> FluentApi> Aop (custom entity attribute)

## Reference

- [《Introduction to Codefirst Mode》](CodeFirst)
- [《CodeFirst Mode, Part 1: Entity Attributes》](%E5%AE%9E%E4%BD%93%E7%89%B9%E6%80%A7)
- [《CodeFirst Mode, Part 2: FluentApi》](FluentApi)
- [《CodeFirst Mode, Part 3: Custom Attributes》](%e8%87%aa%e5%ae%9a%e4%b9%89%e7%89%b9%e6%80%a7)
- [《CodeFirst Mode, Part 4: Type Mapping》](%e7%b1%bb%e5%9e%8b%e6%98%a0%e5%b0%84)
- [《CodeFirst Mode, Part 5: Migration Structure》](CodeFirst#%e8%bf%81%e7%a7%bb%e7%bb%93%e6%9e%84)
- [《CodeFirst Mode, Part 6: Entity Relationship》](Entity-Relationship)
