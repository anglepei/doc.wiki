# 第一章 介绍

这本书还在进行中，如果你不想读tinkerpop参考文档来熟悉tinkerpop各种特征和gremlin用法，那么可以跟着作者，从入门到高级主题，以作者独特的经历呈现。
本书介绍的是图形数据库入门和gremlin查询语句

## 1.1 为什么写这本书

起初是作者基于图数据库开发，会记录一系列笔记，提示和技巧，尤其是对于tinkerpop janusgraph 和 gremlin查询，可参考文档太少，作者在自己使用过程中，慢慢笔记积累成一本书了，在同事的鼓励下，开发了示例源代码和这本书。

## 1.2 欢迎反馈

欢迎任何形式的反馈，并且可以在https://github.com/krlawrence/ graph开个主题讨论。

## 1.3 一些感谢语

## 1.4 这本书写的关于什么？

这本书介绍关于Apache Tinkerpop 3 gremlin 图查询和遍历，通过一个真实世界的图数据示例来说明。
air-routes.graphml这个文件是一个包含43400条航线和3373个机场之间的世界航空公司航线网络模型。
这个文件可以被加载到gremlin控制台使用tinkerpop进行修改。

这本书的示例现在都使用了Apache Tinkerpop 3.3进行了测试，这个版本有些重大的更新，也使用了Apache Tinkerpop 3.3.1进行测试。

TinkerGraph是一个内存图，不会有任何自动保存在磁盘里。他是Apache Tinkerpop 3 下载的一部分。本教程的目的是让那些很少或者没有图方面知识的人快速使用gremlin控制台和air-routes图。本书后面，将会使用janusgraph、Apache Cassandra、Gremlin Server和Apache Elastic Search等技术来构建可扩展的和持久化的图存储，并且还使用gremlin查询来遍历。作者将给出独立的Java和Groovy应用程序的实例以及使用gremlin控制台，还有几个Ruby的实例。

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





