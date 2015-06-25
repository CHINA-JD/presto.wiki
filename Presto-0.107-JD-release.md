# Presto-0.107-Jd release

## General Changes
   * 支持Join条件中隐式转换(已合到presto的master版本中)

   * 添加 system session 参数query_max_memory,动态设置query.max-memory参数值(已合到presto的master版本中)

   * 可定制参与SINGLE stage的节点，并可配置这些节点是否参与FIXED、SOURCE stage [详细功能请点我](https://github.com/CHINA-JD/presto/wiki/%E8%8A%82%E7%82%B9%E5%AE%9A%E5%88%B6%E5%8A%9F%E8%83%BD%E8%AF%B4%E6%98%8E)

   * Fix bug

     * [Fix IndexOutOfBoundsException in NodeScheduler #2974](https://github.com/facebook/presto/pull/2974)

     * [Fix exception during plan duplicate columns in order by clause #3018](https://github.com/facebook/presto/pull/3018)

     * [Remove unused field #3017](https://github.com/facebook/presto/pull/3017)

     * [Add missing the specified object prefix in PrioritizedSplitRunner.compareTo #2646](https://github.com/facebook/presto/pull/2646)

## Hive Changes

   * 更改Hive的存储格式为ORC

## Kafka Changes

   * Fix bug : [presto-0.100 could not fetch data from Kafka, error code is '6'](https://github.com/facebook/presto/issues/2704) 

## JDBC Changes
   * 重构PDBO功能模块

     * 将PDBO路由信息拆分为两个表

     * 多节点读取一个表时，支持分批次从数据库中读取数据

     * 支持Varchar、Date、TimeStamp类型字段的条件下推至数据库

     * 从SQL Server数据库读取数据时，默认增加nolock属性
