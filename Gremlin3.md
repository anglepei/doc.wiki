## 第三章 写一些Gremlin查询
在本章我们会些一些简单的Gremlin查询，和SQL相比较的一些异同。也会深入介绍一些高级查询的概念。

### 3.1 介绍Gremlin

Gremlin是Tinkerpop提供用来操作属性图的遍历和查询语言。它可以用在任何启用了Tinkerpop的图存储。

#### 3.1.1 Gremlin和SQL的快速流量

传统数据库存储airports到单独一张表：
```
 ID   CODE  ICAO  CITY             COUNTRY
  ---  ----  ----  ---------------  ----------
  1    ATL   KATL
  3    AUS   KAUS
  8    DFW   KDFW
  47   YYZ   CYYZ  Toronto          CA
  49   LHR   EGLL  London           UK
  51   CDG   LFPG  Paris            FR
  52   FRA   EDDF  Frankfurt        DE
  55   SYD   YSSY  Sydney           AU
```

统计每个国家的airport SQL:
```
select country,count(country) from airports group by country;
```

Gremlin：
```
gremlin> g.V().hasLabel('airport').groupCount().by('country')
```


















































