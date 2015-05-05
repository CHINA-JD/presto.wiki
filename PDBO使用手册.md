#概述
Presto处理MySQL数据的模式为每个stage只有一个presto work node处理一个task，也就是说每个Presto work node只处理一个MySQL表，那么导致的结果就是当表的数据量巨大时，Presto效率低下甚至有可能导致查询失败。
	PDBO (Presto for Database Optimizer)是专门针对Presto连接RDBMS数据源开发的功能，可以对多个数据源进行交互查询，主要包含以下几个功能点：
* 支持多个节点读取单表，并能持续智能优化查询性能
* 支持MySQL/SQL Server/Oracle数据源
* 支持where条件 push down到RDBMS
* 支持分库分表
* 支持表数据缓存

其中多个节点读取单表包含了动态步长的计算功能，动态步长优化是针对大表的读取的一种处理模式，是为了消除对表进行切分时各个数据段处理的数据稀疏不均导致数据倾斜的问题。动态步长功能需设置PDBO规则配置表的相关信息来配合使用。
