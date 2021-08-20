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

- [《Introduction to Codefirst Mode》](CodeFirst-Mode)
- [《CodeFirst Mode, Part 1: Entity Attributes》](Entity-Attributes)
- [《CodeFirst Mode, Part 2: FluentApi》](FluentApi-Mode)
- [《CodeFirst Mode, Part 3: Custom Attributes》](Custom-Attributes)
- [《CodeFirst Mode, Part 4: Type Mapping》](Type-Mapping)
- [《CodeFirst Mode, Part 5: Migration Structure》](Migration-Structure)
- [《CodeFirst Mode, Part 6: Entity Relationship》](Entity-Relationship)
