##  第一章 介绍

这本书还在进行中，如果你不想读tinkerpop参考文档来熟悉tinkerpop各种特征和gremlin用法，那么可以跟着我，从入门到高级主题，以我独特的经历呈现。本书介绍的是图数据库入门和gremlin查询语句

###  1.1 为什么写这本书

起初我是基于图数据库开发，会记录一系列笔记，提示和技巧，尤其是对于tinkerpop janusgraph 和 gremlin查询，可参考文档太少，在自己使用过程中，慢慢笔记积累成一本书了，在同事的鼓励下，开放了示例源代码和这本书。

###  1.2 欢迎反馈

欢迎任何形式的反馈，并且可以在https://github.com/krlawrence/graph 开个主题讨论。

###  1.3 一些感谢语

###  1.4 这本书写的关于什么？

这本书介绍关于Apache Tinkerpop 3 gremlin 图查询和遍历，通过一个真实世界的图数据示例来说明。
air-routes.graphml这个文件是一个包含43400条航线和3373个机场之间的世界航空公司航线网络模型。
这个文件可以被加载到gremlin控制台使用tinkerpop进行修改。

这本书的示例现在都使用了Apache Tinkerpop 3.3进行了测试，这个版本有些重大的更新，也使用了Apache Tinkerpop 3.3.1进行测试。

TinkerGraph是一个内存图，不会有任何自动保存在磁盘里。他是Apache Tinkerpop 3 下载的一部分。本教程的目的是让那些很少或者没有图方面知识的人快速使用gremlin控制台和air-routes图。本书后面，将会使用janusgraph、Apache Cassandra、Gremlin Server和Apache Elastic Search等技术来构建可扩展的和持久化的图存储，并且还使用gremlin查询来遍历。我将给出独立的Java和Groovy应用程序的实例以及使用gremlin控制台，还有几个Ruby的实例。

在本书的前几章，主要关注如何使用gremlin展示不同类型的查询。这些不同的查询会返回很多输出，这里只选择几种输出，更深入的介绍可以参考4，5，6章。
```
这本书的章节组成：
```
```
第一章 介绍
首先回顾了为什么我们对图库感兴趣，并讨论图的一些好用例。提供了本书参考的实例程序和其他附加材料的引用。
```
```
第二章 开始
介绍了Apache TinkerPop的几个组件，并介绍了air-routes.graphml文件，这些文件将用作本书中大部分示例所基于的图形。
```
```
第三章 编写gremlin查询
本章开始使用gremlin图遍历和查询语言来查询air-routes图。我比较使用传统关系数据库来创建air-routes图，研究sql和gremlin的相似和不同之处。本章的剩余部分，我介绍了几个关键的gremlin方法，他们通常被称为"steps"。
```
```
第四章 高级查询
在本章，我开始讨论如何使用图遍历和查询语言来查询air-routes图。并使用传统关系数据库创建air-routes图，比较传统sql和gremlin的相似和不同之处。在本章的剩余部分，我将结束几个关键的gremlin方法，他们通常被称为"steps"。
```
```
第五章 各种查询和生成的结果
在本章，我将重点放在使用之前章节中介绍的内容来编写具有更真实世界感受的查询。 本章提供了更多来自运行查询的输出示例。 我也开始讨论诸如分析距离，路线分布和撰写地理空间查询等主题。
```
```
第六章 控制台和tinkerpop之外
在本章，我开始将焦点扩展到除使用Gremlin控制台和TinkerGraph之外的概念。 我首先看看如何编写独立的Java和Groovy应用程序，它们可以与图形一起工作。 然后我介绍JanusGraph，并对其功能进行相当详细的介绍，例如对事务，模式和索引的支持。 我还为后端持久性存储和索引探讨各种技术选择，并介绍Gremlin服务器。
```
```
第七章 通用gremlin序列号格式
在本章，讨论了一些常见的Graph序列化文件格式，以及如何在启用TinkerPop 3的图表中使用它们的内容。
```
```
第八章 延伸阅读
我最后提供了几个有用网站的链接，您可以在这里找到本书涵盖的许多主题和技术的工具和文档。
```
###  1.5 介绍本书的源代码、示例程序和数据

所有与这个项目相关的工作都在github上执行。下面提供了一个找到关键组件的列表。本书中的示例使用了一个称为air- routes.graphml的示例图，其中包含基于3,370多个机场之间的世界航空公司航线网络的图表。示例图形数据，相当多的示例代码和一些更大的演示应用程序都可以在承载书籍手稿的相同GitHub位置上找到。您还可以在同一个GitHub位置以各种格式（HTML，PDF，DocBook / XML，MOBI和EPUB）查找本书的发行版。示例程序包括独立的Java，Groovy和Ruby示例以及可以从Gremlin控制台运行的许多示例。从独立程序和Gremlin控制台中使用Gremlin有一些区别。示例程序演示了这些差异中的几个。示例应用程序区域包含一个完整的示例HTML和JavaScript应用程序，可让您以可视方式浏览航线图。 GitHub项目的主页包含一个README.md文件以帮助您浏览网站。以下是本书附带的各种资源的链接。

程序仓库：
* https://github.com/krlawrence/graph

以Asciidoc格式预订手稿:
* https://github.com/krlawrence/graph/tree/master/book

最新的PDF和HTML快照：
这些文件会定期更新
* http://kelvinlawrence.net/book/Gremlin-Graph-Guide.pdf
* http://kelvinlawrence.net/book/Gremlin-Graph-Guide.html

官方图书以多种格式发布
官方版本包括Asciidoc，HTML，PDF，ePub，MOBI和DocBook版本以及所有样本和其他材料的快照。我的目标是每月发布一次正式版本，提供足够的新材料以证明其正确性。电子书和MOBI版本确实是用电子阅读器阅读的设备，因此所有源代码突出显示都使用白色背景，以便于在单色设备上阅读。如果可能的话，我建议使用PDF版本，因为它有页码。如果您喜欢将本书作为网页阅读，那么请务必使用HTML版本。你将不会得到任何分页或页码。可以使用Linux系统上的Yelp等工具读取DocBook格式，但主要包括这些格式，以便人们可以使用它来生成其他格式，这些格式我还没有提供。 MOBI和ePub版本目前存在问题，导致链接出现错误的文字。除此之外，他们应该可以工作，尽管您可能需要更改您在设备上使用的字体大小以使其更易于阅读。
* https://github.com/krlawrence/graph/releases

示例数据：
* https://github.com/krlawrence/graph/tree/master/sample-data

示例代码：
* https://github.com/krlawrence/graph/tree/master/sample-code

示例程序：
* https://github.com/krlawrence/graph/tree/master/demos

变更历史：
* https://github.com/krlawrence/graph/blob/master/ChangeHistory.md

###  1.6 图数据库是什么？我需要关注什么？

本书主要是为了使用Gremlin查询语言来处理图数据库和相关技术的教程。相比于已经存在各种传统数据库和NoSQL数据库的情况下，图数据库也很重要。本书主要讨论属性图。图的三个基本构建块，顶点、边和属性。
如果某件事看起来像一张图，那么我们可以这样建模。图数据库和算法也有很多优秀的商业应用，比如推荐系统、预测犯罪和欺诈检测。
图算法既可以是计算密集型的，也可以是内存密集型。

###  1.7 关于术语的一个词 
图中的顶点和节点是同义词，但是tinkerpop文档多数使用顶点，所以我除了少数例外也都使用顶点。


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













































































