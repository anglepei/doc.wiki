 ## 一个单机版的janusgraph+hbase+phoenix搭建过程，主要是开发人员线下搭建，方便自测
### 1. 下载与安装
下载hbase
hbase-1.3.1-bin.tar.gz
解压

下载对应版本phenix
apache-phoenix-4.13.0-HBase-1.3-bin.tar.gz
解压 

下载对应版本janusgraph
janusgraph-0.2.0-hadoop2.zip
解压

三个都解压在/usr/install目录下：
```
hbase-1.3.1-bin 
apache-phoenix-4.13.0-HBase-1.3-bin
janusgraph-0.2.0-hadoop2
```


### 2. hbase启动

* 将phoenix下的一个jar包移到hbase的lib下面：
```
cp apache-phoenix-4.13.0-HBase-1.3-bin/phoenix-4.13.0-HBase-1.3-server.jar hbase-1.3.1-bin /lib
```
* hbase启动要有一个zk,在/hbase-1.3.1/conf/hbase-env.sh中，打开这个文件，找到
```
#export HBASE_MANAGES_ZK=true
```
把注释去掉，代表启用hbase自带zk。

* 修改/hbase-1.3.1/conf/hbase-site.xml文件，长这样：
```
<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
    <!-- hbase存储数据的目录，不手动配置的话，默认是放到/tmp下，机器重启就丢失了 -->
    <property>
        <name>hbase.rootdir</name>
        <value>file:///Users/liupei/Desktop/tools/hbase-1.3.1/hbaseroot</value>
    </property>
    <!-- 程序中连接的时候，一直超时，我就加了这个配置，也不知道hbase自带的zk默认超时时间是多少 -->
    <property>
        <name>zookeeper.session.timeout</name>
        <value>120000</value>
    </property>
    <!-- 这个好像是为了解决phoenix连接有个啥报错的 -->
    <property>
        <name>hbase.regionserver.wal.codec</name>
        <value>org.apache.hadoop.hbase.regionserver.wal.IndexedWALEditCodec</value>
    </property>
</configuration>
```
* 启动hbase:
```
cd /hbase-1.3.1
./bin/start-hbase.sh
```

### 3. phoenix连接
 hbase服务启动以后，就可以连接phoenix了。
 * phoenix建表，并导入数据，可以通过这种方式：
```
 cd apache-phoenix-4.13.0-HBase-1.3-bin
 ./bin/psql.py localhost:2181 examples/WEB_STAT.sql examples/WEB_STAT.csv 
```
 执行成功，提示；
```
 no rows upserted
 Time: 1.621 sec(s)

 csv columns from database.
 CSV Upsert complete. 39 rows upserted
 Time: 0.199 sec(s)

 WEB_STAT.sql:
 CREATE TABLE IF NOT EXISTS WEB_STAT (
     HOST CHAR(2) NOT NULL,
     DOMAIN VARCHAR NOT NULL,
     FEATURE VARCHAR NOT NULL,
     DATE DATE NOT NULL,
     USAGE.CORE BIGINT,
     USAGE.DB BIGINT,
     STATS.ACTIVE_VISITOR INTEGER
     CONSTRAINT PK PRIMARY KEY (HOST, DOMAIN, FEATURE, DATE)
 );

 WEB_STAT.csv:
 NA,Salesforce.com,Login,2013-01-01 01:01:01,35,42,10
 EU,Salesforce.com,Reports,2013-01-02 12:02:01,25,11,2
 EU,Salesforce.com,Reports,2013-01-02 14:32:01,125,131,42
 NA,Apple.com,Login,2013-01-01 01:01:01,35,22,40
 ...
```
 这里examples下的WEB_STAT.sql WEB_STAT.csv都是phoenix自带的实例，这样数据表建好，数据也导入了，可以通过phoenix连接来查询：
 ```
 ./bin/sqlline.py
```
 连接成功，提示：
```
 226/226 (100%) Done
 Done
 sqlline version 1.2.0
 0: jdbc:phoenix:localhost:2181:/hbase>
``` 
 查询：
```
 0: jdbc:phoenix:localhost:2181:/hbase> select * from web_stat;
 +-------+-----------------+------------+--------------------------+-------+-------+-----------------+
 | HOST  |     DOMAIN      |  FEATURE   |           DATE           | CORE  |  DB   | ACTIVE_VISITOR  |
 +-------+-----------------+------------+--------------------------+-------+-------+-----------------+
 | EU    | Apple.com       | Mac        | 2013-01-01 01:01:01.000  | 35    | 22    | 34              |
 | EU    | Apple.com       | Store      | 2013-01-03 01:01:01.000  | 345   | 722   | 170             |
 | EU    | Google.com      | Analytics  | 2013-01-13 08:06:01.000  | 25    | 2     | 6               |
 | EU    | Google.com      | Search     | 2013-01-09 01:01:01.000  | 395   | 922   | 190             |
 ....
 ```
 也可以在命令行直接插入数据：
```
 0: jdbc:phoenix:localhost:2181:/hbase> upsert into 
 WEB_STAT(HOST,DOMAIN,FEATURE,DATE,USAGE.CORE,USAGE.DB,STATS.ACTIVE_VISITOR) values('NA','Salesforce.com','Dashboard','2013-
 01-11 01:01:01',335,32,30);
 1 row affected (0.083 seconds)
 ```
 这里phoenix命令行操作介绍完了。
 
 * phoenix在程序中的如何连接呢？
 跟mysql差不多，长这样：
```
 <?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xmlns:tx="http://www.springframework.org/schema/tx"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
						http://www.springframework.org/schema/beans/spring-beans.xsd
       					http://www.springframework.org/schema/aop
                        http://www.springframework.org/schema/aop/spring-aop.xsd
                        http://www.springframework.org/schema/tx
                        http://www.springframework.org/schema/tx/spring-tx.xsd"
       default-autowire="byName">

    <bean id="phoenixDataSource" class="com.alibaba.druid.pool.DruidDataSource"
          init-method="init" destroy-method="close">
        <!-- 基本属性 url、user、password -->
        <property name="driverClassName" value="org.apache.phoenix.jdbc.PhoenixDriver"/>
        <property name="url" value="jdbc:phoenix:10.xx.xx.xxx:2181"/>
        <property name="username" value=""/>
        <property name="password" value=""/>
        <property name="defaultAutoCommit" value="false"/>

        <!-- 配置初始化大小、最小、最大 -->
        <property name="initialSize" value="3"/>
        <property name="minIdle" value="1"/>
        <property name="maxActive" value="5"/>

        <!-- 配置获取连接等待超时的时间 -->
        <property name="maxWait" value="60000"/>

        <!-- 配置间隔多久才进行一次检测，检测需要关闭的空闲连接，单位是毫秒 -->
        <property name="timeBetweenEvictionRunsMillis" value="60000"/>

        <!-- 配置一个连接在池中最小生存的时间，单位是毫秒 -->
        <property name="minEvictableIdleTimeMillis" value="300000"/>

        <!-- 配置连接超时 5s -->
        <property name="loginTimeout" value="5"/>
        <!-- 配置查询超时 300s -->
        <property name="queryTimeout" value="300"/>

        <!--<property name="validationQuery" value="SELECT 'x'" /> -->
        <property name="testWhileIdle" value="true"/>
        <property name="testOnBorrow" value="false"/>
        <property name="testOnReturn" value="false"/>

        <!-- 打开PSCache，并且指定每个连接上PSCache的大小 -->
        <property name="poolPreparedStatements" value="true"/>
        <property name="maxPoolPreparedStatementPerConnectionSize" value="20"/>

        <!-- 配置监控统计拦截的filters -->
        <property name="filters" value="stat,slf4j"/>

        <property name="proxyFilters">
            <list>
                <ref bean="stat-filter"/>
            </list>
        </property>
    </bean>


    <bean id="phoenixSqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
        <property name="configLocation"
                  value="classpath:phoenix-sqlmap-config.xml"/>
        <property name="mapperLocations">
            <list>
                <value>classpath*:mybatis/phoenix/WebStat*.xml</value>
            </list>
        </property>
        <property name="typeAliasesPackage" value="test.dao.object"/>
        <property name="dataSource" ref="phoenixDataSource"/>
    </bean>

    <bean name="phoenixMapperScannerConfigurer" class="org.mybatis.spring.mapper.MapperScannerConfigurer">
        <property name="basePackage" value="test.dao.phoenix"/>
        <property name="sqlSessionFactoryBeanName" value="phoenixSqlSessionFactory"/>
    </bean>

</beans>
```
### 4. janusgraph的gremlinServer服务搭建
* 修改/janusgraph-0.2.0-hadoop2/conf/janusgraph-hbase.properties配置文件，长这样：

```
# JanusGraph configuration sample: HBase
#
# This file connects to HBase using a Zookeeper quorum
# (storage.hostname) consisting solely of localhost.  Zookeeper and
# the HBase services must already be running and available before
# starting JanusGraph with this file.

gremlin.graph=org.janusgraph.core.JanusGraphFactory

# The primary persistence provider used by JanusGraph.  This is required. 
# It should be set one of JanusGraph's built-in shorthand names for its
# standard storage backends (shorthands: berkeleyje, cassandrathrift,
# cassandra, astyanax, embeddedcassandra, cql, hbase, inmemory) or to the
# full package and classname of a custom/third-party StoreManager
# implementation.
#
# Default:    (no default value)
# Data Type:  String
# Mutability: LOCAL
storage.backend=hbase
storage.hbase.table=janusgraph3
# The hostname or comma-separated list of hostnames of storage backend
# servers.  This is only applicable to some storage backends, such as
# cassandra and hbase.
#
# Default:    127.0.0.1
# Data Type:  class java.lang.String[]
# Mutability: LOCAL
storage.hostname=127.0.0.1

# Whether to enable JanusGraph's database-level cache, which is shared
# across all transactions. Enabling this option speeds up traversals by
# holding hot graph elements in memory, but also increases the likelihood
# of reading stale data.  Disabling it forces each transaction to
# independently fetch graph elements from storage before reading/writing
# them.
#
# Default:    false
# Data Type:  Boolean
# Mutability: MASKABLE
cache.db-cache = true

# How long, in milliseconds, database-level cache will keep entries after
# flushing them.  This option is only useful on distributed storage
# backends that are capable of acknowledging writes without necessarily
# making them immediately visible.
#
# Default:    50
# Data Type:  Integer
# Mutability: GLOBAL_OFFLINE
#
# Settings with mutability GLOBAL_OFFLINE are centrally managed in
# JanusGraph's storage backend.  After starting the database for the first
# time, this file's copy of this setting is ignored.  Use JanusGraph's
# Management System to read or modify this value after bootstrapping.
cache.db-cache-clean-wait = 20

# Default expiration time, in milliseconds, for entries in the
# database-level cache. Entries are evicted when they reach this age even
# if the cache has room to spare. Set to 0 to disable expiration (cache
# entries live forever or until memory pressure triggers eviction when set
# to 0).
#
# Default:    10000
# Data Type:  Long
# Mutability: GLOBAL_OFFLINE
#
# Settings with mutability GLOBAL_OFFLINE are centrally managed in
# JanusGraph's storage backend.  After starting the database for the first
# time, this file's copy of this setting is ignored.  Use JanusGraph's
# Management System to read or modify this value after bootstrapping.
cache.db-cache-time = 180000

# Size of JanusGraph's database level cache.  Values between 0 and 1 are
# interpreted as a percentage of VM heap, while larger values are
# interpreted as an absolute size in bytes.
#
# Default:    0.3
# Data Type:  Double
# Mutability: MASKABLE
cache.db-cache-size = 0.5
```
这个文件里面需要添加
```gremlin.graph=org.janusgraph.core.JanusGraphFactory```
还有下面这行如果不添加，默认janusgraph的表名就是janusgraph:
```
storage.hbase.table=janusgraph3
```
接着将这个文件拷贝到``janusgraph-0.2.0-hadoop2/conf/gremlin-server``目录下，并修改此目录下的gremlin-server.yaml文件，长这样：
```
host: 0.0.0.0
port: 8183
scriptEvaluationTimeout: 30000
channelizer: org.apache.tinkerpop.gremlin.server.channel.WebSocketChannelizer
graphs: {
  graph: conf/gremlin-server/janusgraph-hbase.properties
}
plugins:
  - janusgraph.imports
scriptEngines: {
  gremlin-groovy: {
    imports: [java.lang.Math],
    staticImports: [java.lang.Math.PI],
    scripts: [scripts/empty-sample.groovy]}}
serializers:
  - { className: org.apache.tinkerpop.gremlin.driver.ser.GryoMessageSerializerV1d0, config: { ioRegistries: [org.janusgraph.graphdb.tinkerpop.JanusGraphIoRegistry] }}
  - { className: org.apache.tinkerpop.gremlin.driver.ser.GryoLiteMessageSerializerV1d0, config: {ioRegistries: [org.janusgraph.graphdb.tinkerpop.JanusGraphIoRegistry] }}
  - { className: org.apache.tinkerpop.gremlin.driver.ser.GryoMessageSerializerV1d0, config: { serializeResultToString: true }}
  - { className: org.apache.tinkerpop.gremlin.driver.ser.GraphSONMessageSerializerGremlinV1d0, config: { ioRegistries: [org.janusgraph.graphdb.tinkerpop.JanusGraphIoRegistryV1d0] }}
  - { className: org.apache.tinkerpop.gremlin.driver.ser.GraphSONMessageSerializerGremlinV2d0, config: { ioRegistries: [org.janusgraph.graphdb.tinkerpop.JanusGraphIoRegistry] }}
  - { className: org.apache.tinkerpop.gremlin.driver.ser.GraphSONMessageSerializerV1d0, config: { ioRegistries: [org.janusgraph.graphdb.tinkerpop.JanusGraphIoRegistryV1d0] }}
processors:
  - { className: org.apache.tinkerpop.gremlin.server.op.session.SessionOpProcessor, config: { sessionTimeout: 28800000 }}
  - { className: org.apache.tinkerpop.gremlin.server.op.traversal.TraversalOpProcessor, config: { cacheExpirationTime: 600000, cacheMaxSize: 1000 }}
metrics: {
  consoleReporter: {enabled: true, interval: 180000},
  csvReporter: {enabled: true, interval: 180000, fileName: /tmp/gremlin-server-metrics.csv},
  jmxReporter: {enabled: true},
  slf4jReporter: {enabled: true, interval: 180000},
  gangliaReporter: {enabled: false, interval: 180000, addressingMode: MULTICAST},
  graphiteReporter: {enabled: false, interval: 180000}}
maxInitialLineLength: 4096
maxHeaderSize: 8192
maxChunkSize: 8192
maxContentLength: 65536
maxAccumulationBufferComponents: 1024
resultIterationBatchSize: 64
writeBufferLowWaterMark: 32768
writeBufferHighWaterMark: 65536
```
主要是这行  
```
graph: conf/gremlin-server/janusgraph-hbase.properties
```
这个文件就是你之前配置。

* 启动gremlinServer服务：
```
cd janusgraph-0.2.0-hadoop2
nohup ./bin/gremlin-server.sh conf/gremlin-server/gremlin-server.yaml &
```
这个会把启动日志打印到nohup.out文件中，启动成功，最后一行日志长这样：
```
7533 [gremlin-server-boss-1] INFO  org.apache.tinkerpop.gremlin.server.GremlinServer  - Channel started at port 8182.
```
然后可以在程序里连接gremlinServer

### 5. janusgraph的命令行如何连接呢？
```
cd janusgraph-0.2.0-hadoop2
./bin/gremlin.sh
```

连接成功，命令行会输出：

```
plugin activated: tinkerpop.hadoop
plugin activated: tinkerpop.spark
plugin activated: tinkerpop.tinkergraph
gremlin> 
```
继续执行：

```
gremlin> graph=JanusGraphFactory.open('/usr/install/janusgraph-0.2.0-hadoop2/conf/gremlin-server/janusgraph-hbase.properties')
==>standardjanusgraph[hbase:[127.0.0.1]]
gremlin> g=graph.traversal()
==>graphtraversalsource[standardjanusgraph[hbase:[127.0.0.1]], standard]
gremlin> g.V().limit(1)
17:29:17 WARN  org.janusgraph.graphdb.transaction.StandardJanusGraphTx  - Query requires iterating over all vertices [()]. For better performance, use indexes
==>v[41250816]
```
就这样，结束。
