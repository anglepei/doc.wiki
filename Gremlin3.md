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

Gremlin中没有传统数据库join的概念，因为在图中该连接的已经连接，这是个核心概念，对很多场景来说，图库比传统数据库性能更好。

图形数据库通常是存储和建模网络的理想选择。 航线图是网络图的一个例子，社交网络当然是另一个很好的例子。 网络也可以使用关系型数据库进行建模，但是当您探索网络并提出诸如“谁是我朋友的朋友？”这样的问题时 在社交网络或“我可以从哪里乘坐最多两站？” 事情迅速变得复杂，并导致需要多个连接。

传统数据库再建一张行程表：
```
  SRC  DEST  DIST
  ---  ----  ----
  ATL  DFW   729
  ATL  FRA   4600
  AUS  DFW   190
  AUS  LHR   4901
  BOM  AGR   644
  BOM  LHR   4479
  CDG  DFW   4933
  CDG  FRA   278
  CDG  LHR   216
  DFW  FRA   5127
  DFW  LHR   4736
  LHR  BOM   4479
  LHR  FRA   406
  YYZ  FRA   3938
  YYZ  LHR   3544
```

查询从AUS到AGR,中间只停留两次：
SQL
```
    select a1.code,r1.dest,r2.dest,r3.dest from airports a1
    join routes r1 on a1.code=r1.src
    join routes r2 on r1.dest=r2.src
    join routes r3 on r2.dest=r3.src
    where a1.code='AUS' and r3.dest='AGR';
```
Gremlin
```
gremlin> g.V().has('code','AUS').out().out().out().has('code','AGR').path().by('code')
```
还可以使用Gremlin
```
gremlin> g.V().has('code','AUS').repeat(out()).times(3).has('code','AGR').path().by('code')
```
由此，对于非常连接的数据，图数据库提供了一种非常好的方式来存储这些数据，而Gremlin提供了一种很好且相当直观的方式来有效地遍历数据。

图数据库的顶点和边都有唯一的ID，可以是用户提供的ID，但更多的是你首次创建顶点或边的时候图形系统自动生成。


### 3.2 一些相对基础的Gremlin查询
图查询通常被称为遍历，遍历由指链接在一起的一步或多步(基本上是方法)组成。

```
g.V(): 查看图中所有顶点
g.E(): 查看图中所有边
has():
hasLabel():
```

```
 gremlin> g.V().hasLabel('airport').has('code','DFW')
 gremlin> g.V().has('airport','code','DFW')
```

next()步骤，结束图遍历，并将我们遍历的结果存到一个对象中，进而可以对这个对象进一步操作
```
 gremlin> g.V().has('airport','code','DFW').next().getClass()
 ==>class org.apache.tinkerpop.gremlin.tinkergraph.structure.TinkerVertex
 gremlin> g.V().has('airport','code','DFW').getClass().getMethods()
 ...
```
#### 3.2.1 从顶点获取它的属性值

我们可以对顶点和边的属性进行增、删、查操作
```
// What property values are stored in the DFW vertex?
 gremlin> g.V().has('airport','code','DFW').values()
 ==>US
 ==>DFW
 ==>13401
 ==>Dallas
 ==>607
 ==>KDFW
 ==>-97.0380020141602
 ==>airport
 ==>US-TX
 ==>7
 ==>32.896800994873
 ==>Dallas/Fort Worth International Airport
```
上面只获取了属性的值，而没有相关的key。

```
// Return just the city name property
gremlin> g.V().has('airport','code','DFW').values('city')
Dallas
// Return the 'runways' and 'icao' property values.
gremlin> g.V().has('airport','code','DFW').values('runways','icao')
KDFW
7
```
#### 3.2.2 给定顶点或边上是否存在特定的属性？

```
// Find all edges that have a 'dist' property
gremlin> g.E().has('dist')
// Find all vertices that have a 'region' property
gremlin> g.V().has('region')
// Find all the vertices that do not have a 'region' property
gremlin> g.V().hasNot('region')
// The above is shorthand for
gremlin> g.V().not(has('region'))
``` 

#### 3.3.3 统计

```
// How many airports are there in the graph?
gremlin> g.V().hasLabel('airport').count()
==>3374
```
```
// How many routes are there?
gremlin> g.V().hasLabel('airport').outE('route').count()
==>43400
```

#### 3.3.4 分组统计

```
// How many of each type of vertex are there?
gremlin> g.V().groupCount().by(label)
==>[continent:7,country:237,version:1,airport:3374]
```

可以得到同样结果：
```
// How many of each type of vertex are there?
gremlin> g.V().label().groupCount()
==>[continent:7,country:237,version:1,airport:3374]
```
也可得到同样结果：
```
// As above but using group()
gremlin> g.V().group().by(label).by(count())
==>[continent:7,country:237,version:1,airport:3374]
```
```
gremlin> g.V().hasLabel('country').group().by('code').by(out().count())
```
```
// How many airports are there in each continent?
gremlin> g.V().hasLabel('continent').group().by('code').by(out().count())
==>[EU:583,AS:932,NA:978,OC:284,AF:294,AN:0,SA:303]
```
```
// How many airports in there in France (having first counted all countries)
gremlin> g.V().hasLabel('airport').groupCount().by('country').select('FR')
==>59

// How many airports are there in France, Greece and Belgium respectively?
gremlin> g.V().hasLabel('airport').groupCount().by('country').select('FR','GR','BE')
==>[FR:58,GR:39,BE:5]
```

### 3.3 遍历整个图

使用Gremlin以这种方式遍历图很容易,有一些情况是你想要做的就是返回边或者作为查询结果的顶点和边的组合，Gremlin也允许这样做。我们将探索很多方法来修改在即将出现的章节中遍历图的方式。

下表中都是用Gremlin来遍历图的步骤，本书中都有用到。(*表示可以带个边lavel的参数)
```
out *
Outgoing adjacent vertices.
in *
Incoming adjacent vertices.
both *
Both incoming and outgoing adjacent vertices.
outE *
Outgoing incident edges.
inE *
Incoming incident edges.
bothE *
Both outgoing and incoming incident edges.
outV
Outgoing vertex.
inV
Incoming vertex.
otherV
The vertex that was not the vertex we came from.
```

#### 3.3.1 图遍历的简单示例
```
// Where can I fly to from Austin?
// fold将结果放到一个list里面
gremlin> g.V().has('airport','code','AUS').out().values('code').fold()
```
```
// Where can I fly to from Austin, with one stop on the way?
// 此查询结果不排除AUS
gremlin> g.V().has('airport','code','AUS').out('route').out('route').values('code')
```
```
// What routes come in to LCY?
g.V().has('airport','code','LCY').in('route').values('code')
```

```
 // Flights from London Heathrow (LHR) to airports in the USA
g.V().has('code','LHR').out('route').has('country','US').values('code')
```

#### 3.3.2 我访问过什么顶点和边？——介绍路径

by步骤跟着path后以循环方式处理,这里虽然我们的返回结果有三个，但是我们只需要两个by步骤，因为第一个和第三个是一样的取值(.by('code'))：
```
// 取自path中顶点、边、顶点的三个值：
g.V().has('airport','code','LCY').outE().inV().
        path().by('code').by('dist').by('code')
==>[LCY,636,NCE]
...
```

```

g.V().has('airport','code','LCY').out().limit(5).values('runways').
        path().by('code').by('code').by()
```
```
//取自path中三个顶点的code:
g.V().has('airport','code','AUS').out().out().path().by('code').limit(10)
[AUS,EWR,YYZ]
  [AUS,EWR,YVR]
  [AUS,EWR,LHR]
  [AUS,EWR,CDG]
  [AUS,EWR,FRA]
  [AUS,EWR,NRT]
  [AUS,EWR,DEL]
  [AUS,EWR,DUB]
  [AUS,EWR,HKG]
  [AUS,EWR,PEK]

g.V().has('airport','code','AUS').out().as('a').out().as('b').
        path().by('code').from('a').to('b').limit(10)
[EWR,YYZ]
  [EWR,YVR]
  [EWR,LHR]
  [EWR,CDG]
  [EWR,FRA]
  [EWR,NRT]
  [EWR,DEL]
  [EWR,DUB]
  [EWR,HKG]
  [EWR,PEK]

//获取跟上面一样结果
g.V().has('airport','code','AUS').out().as('a').out().
        path().by('code').from('a').limit(10)
```

```
 g.V().has('airport','code','AUS').out().out().out().
        path().by('code').limit(10)
  [AUS,EWR,YYZ,ATL]
  [AUS,EWR,YYZ,AUS]
  [AUS,EWR,YYZ,BNA]
  [AUS,EWR,YYZ,BOS]
  [AUS,EWR,YYZ,BWI]
  [AUS,EWR,YYZ,DCA]
  [AUS,EWR,YYZ,DFW]
  [AUS,EWR,YYZ,FLL]
  [AUS,EWR,YYZ,IAD]
  [AUS,EWR,YYZ,IAH]

//取自 a 到 b 的路径顶点code
g.V().has('airport','code','AUS').out().as('a').out().as('b').out().
        path().by('code').from('a').to('b').limit(10)
  [EWR,YYZ]
  [EWR,YYZ]
  [EWR,YYZ]
  [EWR,YYZ]
  [EWR,YYZ]
  [EWR,YYZ]
  [EWR,YYZ]
  [EWR,YYZ]
  [EWR,YYZ]
  [EWR,YYZ]

//取到 b 的路径顶点code
g.V().has('airport','code','AUS').out().out().as('b').out().
        path().by('code').to('b').limit(10)
  [AUS,EWR,YYZ]
  [AUS,EWR,YYZ]
  [AUS,EWR,YYZ]
  [AUS,EWR,YYZ]
  [AUS,EWR,YYZ]
  [AUS,EWR,YYZ]
  [AUS,EWR,YYZ]
  [AUS,EWR,YYZ]
  [AUS,EWR,YYZ]
  [AUS,EWR,YYZ]
```


```
//浅尝辄止的试下dedup去重
g.V().has('airport','code','AUS').as('a').out().out().as('b').out().
        path().by('code').to('b').limit(10).dedup()
  [AUS,EWR,YYZ]
```
#### 3.3.3 两点之间是否存在一条边？
```
g.V().has('code','AUS').out('route').has('code','DFW').hasNext()
true
g.V().has('code','AUS').out('route').has('code','SYD').hasNext()
false
```
#### 3.3.4 使用as、select和project来遍历

as步骤就是将一个遍历打个标签，后面还可以继续引用它。
```
g.V().has('code','DFW').as('from').out().
        has('region','US-CA').as('to').
        select('from','to')
```

尽管路path骤更加方便，但在某些情况下，在内存和CPU使用方面可能非常昂贵，因此使用as和select可以记住这些替代技术。

可以将一个遍历as为多个别名，后面用：
```
g.V().has('type','airport').limit(10).as('a','b','c').
        select('a','b','c').
          by('code').by('region').by(out().count())
```


```
g.V().has('type','airport').limit(10).
        project('a','b','c').
by('code').by('region').by(out().count())
```
```
g.V().has('type','airport').limit(10).
         project('IATA','Region','Routes').
by('code').by('region').by(out().count())
```

#### 3.3.5 使用多重的as步骤

```
// 后面一个a生效
g.V(1).as('a').V(2).as('a').select('a')
[2]
```

```
//多个a都可以取出来
g.V(1).as('a').V(2).as('a').select(first,'a')
v[1]
g.V(1).as('a').V(2).as('a').select(last,'a')
v[2]
g.V(1).as('a').V(2).as('a').select(all,'a')
[v[1],v[2]]
```

```
//only the second one is used because of the last keyword that is provided on the select step
g.V().has('code','AUS').as('a').
        out().as('a').limit(10).
        select(last,'a').by('code').fold()
[YYZ,LHR,FRA,MEX,PIT,PDX,CLT,CUN,MEM,CVG]
```

```
//select(all,'a')不能直接用by步骤，需要先unflod一下
g.V().has('code','AUS').as('a').
        out().as('a').limit(10).
        select(all,'a').unfold().values('code').fold()
  [AUS,AUS,AUS,AUS,AUS,AUS,AUS,AUS,AUS,AUS,
   YYZ,LHR,FRA,MEX,PIT,PDX,CLT,CUN,MEM,CVG]
```

#### 3.3.6 检查两点之间的边

```
g.V().has('code','MIA').outE().as('e').inV().has('code','DFW').select('e')
e[4127][16-route->8]
g.V().has('code','MIA').outE().as('e').
        inV().has('code','DFW').select('e').values('dist')
1120

//得到同样结果
g.V().has('code','MIA').inE().as('e').
        outV().has('code','DFW').select('e').values('dist')
1120
```
### 3.4 限制返回数量
```
// Only return the FIRST 20 results
g.V().hasLabel('airport').values('code').limit(20)
// Only return the LAST 20 results
g.V().hasLabel('airport').values('code').tail(20)
```
可以优化下
```
// Only return the FIRST 20 results
g.V().hasLabel('airport').limit(20).values('code')

// Only return the FIRST 20 results
g.V().hasLabel('airport').range(0,20).values('code')

```

限制查询时间最多10毫秒,即10秒内可以out多少次的结果：
```
// Limit the query to however much can be processed within 10 milliseconds
g.V().has('airport','code','AUS').
        repeat(timeLimit(10).out()).until(has('code','LHR')).path().by('code')
```

#### 3.4.1 获取某个范围的顶点
```
// Return the first two airport vertices found
g.V().hasLabel('airport').range(0,2)
v[1]
v[2]

// Return the fourth, fifth and sixth airport vertices found (zero based)
g.V().hasLabel('airport').range(3,6)
v[4]
v[5]
v[6]
```

-1表示直到list结尾
```
// Return all the remaining vertices starting at the 3500th one
g.V().range(3500,-1)
```
使用range的时候，TinkerGraph可能会按顺序返回，但其他的Graph就不一定了。

skip可以省略-1，这俩一个意思：
```
g.V().has('region','US-TX').skip(5).fold()
g.V().has('region','US-TX').range(5,-1).fold()
```

```
g.V().has('region','US-TX').fold()
[v[3],v[8],v[11],v[33],v[38],v[39],v[186],v[273],v[278],v[289],v[314],v[356],v[357],v[
358],v[361],v[368],v[370],v[390],v[394],v[404],v[405],v[423],v[426],v[428],v[1118],v[3
313]]
```
```
g.V().has('region','US-TX').fold().skip(local,3)[v[33],v[38],v[39],v[186],v[273],v[278],v[289],v[314],v[356],v[357],v[358],v[361],v[36
8],v[370],v[390],v[394],v[404],v[405],v[423],v[426],v[428],v[1118],v[3313]]
```
#### 3.4.2 去重-dedup

 dedup跟Groovy中的unique用法差不多。

```
g.V().has('region','GB-ENG').values('runways').fold()
[2,2,2,1,1,1,1,1,1,1,1,1,1,1,1,2,1,2,2,1,3,1,3,3,4,1,1]

g.V().has('region','GB-ENG').values('runways').dedup().fold()
[2,1,3,4]
```

可以指定去重的字段：
```
g.V().has('region','GB-ENG').dedup().by('runways').values('code','runways').fold()
[LHR,2,LCY,1,BLK,3,LEQ,4]
```

```
  g.V(3).as('a').V(4).as('c').both().as('b').limit(10).select('a','b','c')
  [a:v[3],b:v[1],c:v[4]]
  [a:v[3],b:v[3],c:v[4]]
  [a:v[3],b:v[5],c:v[4]]
  [a:v[3],b:v[6],c:v[4]]
  [a:v[3],b:v[7],c:v[4]]
  [a:v[3],b:v[8],c:v[4]]
  [a:v[3],b:v[9],c:v[4]]
  [a:v[3],b:v[10],c:v[4]]
  [a:v[3],b:v[11],c:v[4]]
  [a:v[3],b:v[12],c:v[4]]

  g.V(3).as('a').V(4).as('c').both().as('b').limit(10).dedup('a','c').select('a','b','c')
  [a:v[3],b:v[1],c:v[4]]
```


### 3.5 使用valueMap来探索顶点和边的属性

valueMap返回顶点或边的属性键值对，基本上Java中称为HasMap。
valueMap(true)多了个id和label返回。

```
// If you want the ID, label and a specific field like the region, you can do this
g.V().has('code','AUS').valueMap(true,'region')
[id:3,region:[US-TX],label:airport]
```

valueMap也可以结合select用：
```
// You can 'select' specific fields from a value map
g.V().has('code','AUS').valueMap().select('code','icao','desc')
[code:[AUS],icao:[KAUS],desc:[Austin Bergstrom International Airport]]
```

### 3.6 将查询结果分配给变量
```
// Store the properties for the AUS airport in the variable aus.
aus=g.V().has('code','AUS').valueMap().next()

// We can now refer to aus using key:value syntax
println "The AUS airport is located in " + aus['city'][0]
The AUS airport is located in Austin
```

```
verts=g.V().hasLabel('airport').next(3)
v[1]
v[2]
v[3]

Java:
verts.getClass()
class java.util.ArrayList
verts.get(1).getClass()
class org.apache.tinkerpop.gremlin.tinkergraph.structure.TinkerVertex
```

可以在Gremlin控制里查看都定义了哪些变量：
```
:show variables
```

#### 3.6.1 介绍toList, toSet, bulkSet and fill

```
// Create a list of runway counts in Texas
listr = g.V().has('airport','region','US-TX').values('runways').toList().join(',')
2,7,5,3,4,3,3,3,3,4,2,3,2,3,2,2,3,2,1,3,2,3,4,3,4,2
```
```
// Create a set of runway counts in Texas (no duplicates)
setr = g.V().has('airport','region','US-TX').values('runways').toSet().join(',')
1,2,3,4,5,7
```

```
// Create a list of runway counts in Texas (no duplicates)
g.V().has('airport','region','US-TX').values('runways').dedup().order().fold()
[1,2,3,4,5,7]
```
```
listr = g.V().has('airport','region','US-TX').values('runways').toList()
listr[1] 7
listr.size()
26
listr[1,3]
7
3
```
bulkSet和set之间的区别在于bulkSet是一个所谓的加权集合。 bulkSet存储每个值，但包括每种类型存在的数量。 我们来看几个例子。 首先我们可以检查bulkSet确实包含了所有的值。
```
setb= g.V().has('airport','region','US-TX').values('runways').toBulkSet().join(',')
2,2,2,2,2,2,2,2,7,5,3,3,3,3,3,3,3,3,3,3,3,4,4,4,4,1

setb= g.V().has('airport','region','US-TX').values('runways').toBulkSet()
// How many unique values are in the set?
setb.uniqueSize()
6
// How many total values are present?
setb.size()
26

setb.asBulk()
2=8
7=1
5=1
3=11
4=4
1=1
```

fill步骤会把结果存到一个事先定义的变量中
```
a = []
g.V().has('airport','region','US-TX').values('runways').fill(a)
a.size() 26
a[1,3] 
7
3
```
```
s = [] as Set
g.V().has('airport','region','US-TX').values('runways').fill(s)
println s
[2, 7, 5, 3, 4, 1]
```
### 3.7 使用IDS
请注意，从GraphML或GraphSON文件加载图形时提供的ID在许多情况下可能不会成为后端图形存储库在构建图形时实际使用的ID。
Tinkergraph将保留用户提供的ID，但大多数系统（如JanusGraph或IBM-Graph）都会生成它们自己的ID。 使用图遍历或使用TinkerPop API添加顶点和边时也是如此。

```
// What is the ID of the "DFW" vertex?
g.V().has('code','DFW').id()
8


// Simple lookup by ID
g.V().hasId(8).values('code')
DFW

// which is the same as this
g.V().has(id,8).values('code')
```

```
// vertices with an ID between 1 and 5 (note this is inclusive/exclusive)
g.V().hasId(between(1,6))
// Which is an alternate form of this
g.V().has(id,between(1,6))
// Find routes from the vertex with an ID of 6 to any vertex with an ID less than 46
g.V().hasId(6).out().has(id,lt(46)).path().by('code')
// Which is the same as
g.V().hasId(6).out().hasId(lt(46)).path().by('code')
```
```
// What is the code property for the vertex with an ID of 3?
g.V(3).values('code')
AUS
// As above but for all of the specified vertex IDs
g.V(3,6,8,15).values('code')
AUS
BWI
DFW
MCO

a=[3,6,8,15]
g.V(a).values('code')

```

### 3.8 使用标签

```
// What label does the LBB vertex have?
g.V().has('code','LBB').label()
// What airports are located in Australia?  Note that 'contains' is an
// edge label and 'country' is a vertex label.
g.V().hasLabel('country').has('code','AU').out('contains').values('code')
// We could also write this query as follows
g.V().has('country','code','AU').out().values('code')
```
在较大的图形部署中，索引技术（如Solr或ES）通常用于加速遍历图形，因此顶点标签通常不会被索引。
目前建议在遍历图时使用可被索引的实际顶点属性，而不是依赖顶点标签。 在处理性能可能成为问题的大型图表时，这一点尤其重要。


```
  // You can explicitly reference a vertex label using the label() method
  g.V().where(label().is(eq('airport'))).count()
  // Or using the label key word
  g.V().has(label,'airport').count()
  // But you would perhaps use the  hasLabel() method in this case instead
  g.V().hasLabel('airport').count()
  // How many non airport vertices are there?
  g.V().has(label,neq('airport')).count()
  g.V().where(label().is(neq('airport'))).count()
  // Again, it might be more natural to actually write this query like this:
g.V().not(hasLabel('airport')).count()
```

### 3.9 使用local步骤来确保我们得到想要的结果

调用mean步骤与将计数除以1基本相同。
```
 g.V().hasLabel('airport').out('route').count().mean()
 43400.0
```

每个机场往外去的路线的平均数
```
// Average number of outgoing routes from an airport.
g.V().hasLabel('airport').local(out('route').count()).mean()
12.863070539419088
```
去掉mean步骤：
```
  g.V().hasLabel('airport').local(out('route').count()).limit(10)
  232
  38
  59
  55
  129
  87
  93
  220
  141
  135
```

```
 //找出苏格兰的所有机场并排序
 g.V().has('region','GB-SCT').order().by('code').values('code','city').fold()
 [ABZ,Aberdeen,BEB,Balivanich,BRR,Eoligarry,CAL,Campbeltown,DND,Dundee,EDI,Edinburgh,EO
  I,Eday,FIE,Fair Isle,FOA,Foula,GLA,Glasgow,ILY,Port Ellen,INV,Inverness,KOI,Orkney
  Islands,LSI,Lerwick,LWK,Lerwick,NDY,Sanday,NRL,North Ronaldsay,PIK,Glasgow,PPW,Papa
  Westray,PSV,Papa Stour Island,SOY,Stronsay,SYY,Stornoway,TRE,Balemartine,WIC,Wick,WRY
  ,Westray]

// 使用local处理后：
g.V().has('region','GB-SCT').order().by('code').local(values('code','city').fold())
[ABZ,Aberdeen]
[BEB,Balivanich]
[BRR,Eoligarry]
[CAL,Campbeltown]
[DND,Dundee]
[EDI,Edinburgh]
[EOI,Eday]
[FIE,Fair Isle]
[FOA,Foula]
[GLA,Glasgow]
[ILY,Port Ellen]
[INV,Inverness]
[KOI,Orkney Islands]
...
```

### 3.10 基本的统计和数值操作

// 基本统计操作
```
count
Count how many of something exists.
sum
Sum (add up) a collection of values.
max
Find the maximum value in a collection of values.
min
Find the minimum value in a collection of values.
mean
Find the mean (average) value in a collection.
```

```
// How many routes are there from Austin?
g.V().has("airport","code","AUS").out().count()
// Sum of values - total runways of all airports
g.V().hasLabel('airport').values('runways').sum()
```

```
// Statistical mean (average) value - average number of runways per airport
g.V().hasLabel('airport').values('runways').mean()
// Average number of routes to and from an airport
g.V().hasLabel('airport').local(both('route').count()).mean()
```


```
//maximum value - longest runway
g.V().hasLabel('airport').values('longest').max()
// What is the biggest number of outgoing routes any airport has?
g.V().hasLabel('airport').local(out('route').count()).max()
//minimum value - shortest runway
g.V().hasLabel('airport').values('longest').min()
```
### 测试值和值范围

Steps that test values or ranges of values：
```
eq
Equal to
neq
Not equal to
gt
Greater than
gte
Greater than or equal to
lt
Less than
lte
Less than or equal to
inside
Inside a lower and upper bound, neither bound is included.
outside
Outside a lower and upper bound, neither bound is included.
between
Between two values inclusive/exclusive (upper bound is excluded)
within
Must match at least one of the values provided. Can be a range or a list
without
Must not match any of the values provided. Can be a range or a list
```

```
// Airports with at least 5 runways
g.V().has('runways',gte(5)).values('code','runways').fold()
[ATL,5,BOS,6,DFW,7,IAH,5,ORD,8,DEN,6,DTW,6,YYZ,5,AMS,6,SNN,5,MKE,5,MDW,5,GIS,5,HLZ,5,NPE,5,NSN,5,PPQ,5,TRG,5,UFA,5,KRP,5]
```
```
  // Airports with less than 3 runways
  g.V().has('runways',lt(3)).values('code','runways').fold()
  // How many airports have 3 runways?
  g.V().has('runways',eq(3)).count()
  // How many airports have anything but just 1 runway?
  g.V().has('runways',neq(1)).count()
```
```
  // Airports with greater than 3 but less than 6 runways.
  g.V().has('runways',inside(3,6)).values('code','runways')
  // Airports with less than  3 or more than 6 runways.
  g.V().has('runways',outside(3,6)).values('code','runways')
```
```
  // Airports with at least 3 but not more than 6 runways
  g.V().has('runways',within(3..6)).values('code','runways').limit(15)
  // Airports with 1,2 or 3 runways.
  g.V().has('runways',within(1,2,3)).values('code','runways').limit(15)
  // Airports with less than 3 or more than 6 runways.
  g.V().has('runways',without(3..6)).values('code','runways').limit(15)
```

```
// Airports with at least 5 runways but less than 8
g.V().has('runways',between(5,8)).values('code','runways').fold()
[ATL,5,BOS,6,DFW,7,IAH,5,DEN,6,DTW,6,YYZ,5,AMS,6,SNN,5,MKE,5,MDW,5,GIS,5,HLZ,5,NPE,5,NSN,5,PPQ,5,TRG,5,UFA,5,KRP,5]
```

下面用法都是得到同样结果：
```
  g.V().hasId(gt(0)).hasId(lte(46)).out().hasId(lte(46)).count()
  g.V().hasId(within(1..46)).out().hasId(lte(46)).count()
  g.V().hasId(within(1..46)).out().hasId(within(1L..46L)).count()
  g.V().hasId(between(1,47)).out().hasId(lte(46)).count()
  g.V().hasId(within(1..46)).out().hasId(between(1,47)).count()
  g.V().hasId(inside(0,47)).out().hasId(lte(46)).count()
```

within和without的多种参数形式：
```
  // Range of values (inclusive, inclusive)
  g.V().hasId(within(1..3))
  // Explicit set of values
  g.V().hasId(within(1,2,3))
  // List of values
  g.V().hasId(within([1,2,3]))
```






























