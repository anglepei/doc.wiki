##  第二章 开始入门
需要下载Tinkerpop项目下的GremLin控制台。

###  2.1 什么是Apache Tinkerpop?
Apache Tinkerpop是Apache项目基金会的一个顶级项目，是图计算框架。主页：http://tinkerpop.apache.org/

这个项目包含以下组件：
```
Gremlin
 图遍历(查询)语言
```
```
Gremlin Console
 一个处理本地和远程图的交互式shell
```
* http://tinkerpop.apache.org/docs/current/reference/#gremlin-console
```
Gremlin Server 
 允许通过HTTP/Web套接字连接远程图形
```
* http://tinkerpop.apache.org/docs/current/reference/#gremlin-server
```
TinkerGraph
 适合用来学习的一个小的内存图实现
```
* http://tinkerpop.apache.org/docs/current/reference/#tinkergraph-gremlin
```
Programming Interfaces
 Java实现的程序接口集
```
* http://tinkerpop.apache.org/javadocs/current/full/
```
Documentation
 一个用户指南、教程和API文档
```
* http://tinkerpop.apache.org/docs/current/
* http://tinkerpop.apache.org/docs/current/reference/

任何启用Tinkerpop的图数据库都可以使用Gremlin查询语言和响应的API进行访问。我们也可以使用Tinkerpop API来编写java语言的客户端代码来访问启用Tinkpop的图。本书大部分使用Gremlin控制台使用本地图进行工作。

第六章中，将看到Gremin Server和其他的支持Apache Tinkerpop3的环境。大部分Apache Tinkerpop是Java开发的，但也有许多其他语言(Python和Groovy)可用的绑定。 部分Tinkerpop本身是Groovy中开发的，最著名的是Gremin控制台，在向Console输入查询或通过REST API将它们发送到Gremlin服务器时，我们可以将Groovy语法与Gremlin一起使用。

这本书的示例主要是基于Apache Tinkerpop 3.3 、TinkerGraph图、Gremlin控制台以及一些支持Apache Tinkerpop 3 的图存储来展示的。

### 2.2 Gremlin 控制台
要学习本教程，您需要安装Gremlin控制台或访问启用TinkerPop3 / Gremlin的图形存储库，如TinkerGraph或JanusGraph。

#### 2.2.1 下载安装和运行控制台
下载gremlin zip包，并解压：http://tinkerpop.apache.org/ 
本书使用的Java版本1.8.0_131。
启动gremlin：
```
 $ ./gremlin.sh
\,,,/
           (o o)
  -----oOOo-(3)-oOOo-----
  plugin activated: tinkerpop.server
  plugin activated: tinkerpop.utilities
  plugin activated: tinkerpop.tinkergraph
  gremlin>
``` 
您可以通过键入help获取可用命令的列表。 请注意，控制台本身的所有命令都以冒号“：”作为前缀。
```
  gremlin>:help
```
大多数情况下，您将以交互模式运行Gremlin控制台。 但是，您也可以将文件的名称作为命令行参数传递，前面加上-e标志，Gremlin将执行该文件并退出。 例如，如果您有一个名为“mycode.groovy”的文件，您可以直接从命令行窗口或终端窗口执行它，如下所示：
```
$ gremlin -e mycode.groovy
```
如果只执行不退出：
```
$ gremlin -i mycode.groovy
```
您可以通过键入gremlin - help来获得有关Gremlin控制台的所有命令行选项的帮助。 你应该找回一些看起来像这样的帮助文字
```
$ gremlin --help
```
查看Gremlin版本：
```
  gremlin> Gremlin.version
```
#### 2.2.2 将控制台输出保存到文件
```
  gremlin>:record start mylog.txt
  gremlin>g.v().count()
  gremlin>:record stop 
``` 
打开/usr/install/janusgraph-0.2.0-hadoop2/mylog.txt：
```
// OPENED: Wed Apr 18 18:01:59 CST 2018
// RESULT: mylog.txt
g.V().count().next()
// RESULT: 608
:record stop
// CLOSED: Wed Apr 18 18:02:12 CST 2018
```
### 2.3 介绍TinkerGraph
在你打开一种图后，比如TinkerGraph，可以通过命令graph.features() 查看此图支持哪些功能。
TinkerGraph比较有用的一个用例是创建大图的子图并在本地使用它。TinkerGraph不支持janusgraph的事务和外部索引。在TinkerGraph中，顶点和边的UserSuppliedIds设置为true,表示指定生成顶点和边的ID值。大多数其他图形系统并非如此。

在Gremlin控制台中运行时，默认情况下应该启用对TinkerGraph的支持。 如果出于任何原因，使用不了，可以通过发出以下命令来启用它：
```
 gremlin>:plugin use tinkerpop.tinkergraph
```
一旦启用了TinkerGraph插件，您将需要关闭并重新加载Gremlin控制台。完成之后，您可以按如下方式从控制台创建一个新的TinkerGraph实例:
```
 gremlin>graph=TinkerGraph.open()
```
打开图遍历对象：
```
 gremlin>g=graph.traversal()
```

#### 2.4 介绍air-routes图

air-routes.graphml下载：
* https://github.com/krlawrence/ graph/tree/master/sample-data
两种场景的图形序列化格式：
```
GraphML和GraphJSON
```

```
GraphML被TinkerPop和许多其他工具所广泛认可，例如Gephi，一种用于可视化图形数据的流行开源工具。
```

```

  // Query the properties of vertex 3
  g.V(3).valueMap(true).unfold()
  id=3
  label=airport
  type=[airport]
  code=[AUS]
  icao=[KAUS]
  desc=[Austin Bergstrom International Airport]
  region=[US-TX]
  runways=[2]
  longest=[12250]
  elev=[542]
  country=[US]
  city=[Austin]
  lat=[30.1944999694824]
  lon=[-97.6698989868164]
```
```
   Air Routes Graph (v0.77, 2017-Oct-06) contains:
    3,374 airports
    43,400 routes
    237 countries (and dependent areas)
    7 continents
    3,619 total nodes
    50,148 total edges
  Additional observations:
    Longest route is between DOH and AKL (9,025 miles)
    Shortest route is between WRY and PPW (2 miles)
    Average route distance is 1,164.747 miles.
    Longest runway is 18,045ft (BPX)
    Shortest runway is 1,300ft (SAB)
    Furthest North is LYR (latitude: 78.2461013793945)
    Furthest South is USH (latitude: -54.8433)
    Furthest East is SVU (longitude: 179.341003418)
    Furthest West is TVU (longitude: -179.876998901)
    Closest to the Equator is MDK (latitude: 0.0226000007242)
    Closest to the Greenwich meridian is LDE (longitude: -0.006438999902457)
    Highest elevation is DCY (14,472 feet)
    Lowest elevation is GUW (-72 feet)
    Maximum airport node degree (routes in and out) is 544 (FRA)
    Country with the most airports: United States (579)
    Continent with the most airports: North America (978)
    Average degree (airport nodes) is 25.726
    Average degree (all nodes) is 25.856

```
按路线总数排序的前15个机场（进出）。 在图形术语中，这通常称为顶点度:
```
      POS   ID  CODE  TOTAL     DETAILS
       1    52   FRA  (544)  out:272 in:272
       2    70   AMS  (541)  out:269 in:272
       3   161   IST  (540)  out:270 in:270
       4    51   CDG  (524)  out:262 in:262
       5    80   MUC  (474)  out:237 in:237
       6    64   PEK  (469)  out:234 in:235
       7    18   ORD  (464)  out:232 in:232
       8     1   ATL  (464)  out:232 in:232
       9    58   DXB  (458)  out:229 in:229
      10     8   DFW  (442)  out:221 in:221
      11   102   DME  (428)  out:214 in:214
      12    67   PVG  (402)  out:201 in:201
      13    50   LGW  (400)  out:200 in:200
      14    13   LAX  (390)  out:195 in:195
      15    74   MAD  (384)  out:192 in:192
 
```
很多Gremlin查询语句都可以生成这种统计，可以参考脚本文件graph-stats.groovy：https://github.com/ krlawrence/graph/tree/master/sample-code

### 2.5 TinkerPop 3升级说明
介绍Tinkerpop 2 到 Tinkerpop 3的一些变化，TinkerPop 3至少需要Java 8 v45。 它不会在基于我的测试的早期版本的Java 8上运行。

#### 2.5.1 创建一个TinkerGraph TP2和TP3
```
 graph = new TinkerGraph()  // TinkerPop 2
 graph = TinkerGraph.open() // TinkerPop 3
```


#### 2.5.2 TP2和TP3分别加载图graphml文件

```
 graph.loadGraphML('air-routes.graphml') // TinkerPop 2
 graph.io(graphml()).readGraph('air-routes.graphml') // TinkerPop 3
```

#### 2.5.3 关于TinkerPop.sugar插件的一些话
可以从Gremlin控制台启用sugar支持：
```
:plugin use tinkerpop.sugar
```

* Gremlin控制台记住了重启之间启用了哪些插件。

在本书的当前修订版中，我尝试从示例中删除对TinkerPop.sugar插件的依赖。 通过不使用Sugar，本书中显示的查询应该非常容易地移植到其他启用TinkerPop 3的图形平台上。 由于TinkerPop的不断发展和新功能的定期添加，少数查询可能无法在3.2之前的TinkerPop版本上运行。
Tinkerpop.sugar插件允许一些查询以更简写或惰性的形式表达，通常会忽略对values（）的引用并舍弃括号。 例如：
```
 // With Sugar enabled
  g.V.hasLabel('airport').code
  // Without Sugar enabled
  g.V().hasLabel('airport').values('code')
```
Tinkerpop.suger插件可以简写一些查询，但还是建议写完整的查询，这样在图中允许更高效。
另外，由于TinkerPop 3引入了更改，使用Sugar将不会像使用正常的Gremlin语法那样具有表现性。

### 2.6 使用Gremlin控制台加载air-routes图
可以将air-routes图放到文件中，然后用:load命令加载并运行它，或者手动将每行输入控制台。
文件load-air-routes-graph.groovy中展示了下面使用的命令：https://github.com/ krlawrence/graph/tree/master/sample-data

```
这些命令创建一个内存TinkerGraph，它将使用LONG值表示顶点和边缘ID。 TinkerPop 3引入了遍历的概念，作为加载图的一部分，我们还设置了一个名为g的图遍历源，我们将在后面的图的查询中引用它。 可以通过设置max-iteration来控制Gremlin控制台显示的输出行数，默认100.
```
load-air-routes-graph.groovy：
```
  conf = new BaseConfiguration()
  conf.setProperty("gremlin.tinkergraph.vertexIdManager","LONG")
  conf.setProperty("gremlin.tinkergraph.edgeIdManager","LONG")
  graph = TinkerGraph.open(conf)
  graph.io(graphml()).readGraph('air-routes.graphml')
  g=graph.traversal()
  :set max-iteration 1000
```
如果没有指定上面的IDManager,默认使用的是字符串"3"而不是数字3.

加载上述文件：
```
gremlin>:load load-air-routes-graph.groovy
```
* 如果找不到文件，就加上绝对路径

```
gremlin> graph.toString()
==>tinkergraph[vertices:3619 edges:50148]
```


### 2.7 关闭一些Gremlin控制台的输出
有时候你执行查询将结果放入了一个变量中，不想看gremlin执行的所有步骤，可以在结尾加一个";[]"：
```
gremlin> a=g.V().has('code','AUS').out().toList();[]
```

### 2.8 关于索引和shcemas的一些话

有些图实现必须要有索引，需要先准备schemas和索引，才能使用图。这些图往往在进行全图搜索的时候必须是建了索引的字段。TinkerGraph也支持一些索引功能，后面第四章会介绍。使用TinkerGraph时，不需要提前定义shcema。 每个属性的类型都是在创建时导出的。 这是一个非常方便的功能，可以让我们提高工作效率并快速做一些实验。

在生成环境中，一些大图索引的创建和管理一般使用 Apache Solr or Apache Elastic Search。
对任何图数据库来说，创建索引是比较好的实现方式。































































