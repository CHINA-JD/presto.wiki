# Presto中文论坛

 Presto中文社区[http://prestodb-china.com/](http://prestodb-china.com/)

# Presto京东版本

 * 相关改造的使用手册[请点击](http://prestodb-china.com/bbs/forum.php?mod=viewthread&tid=8&extra=page%3D1)

 * Presto京东版本添加的DDL-DML操作示例请参考[Presto DDL-DML示例]
(https://github.com/CHINA-JD/presto/wiki/Presto-DDL-DML%E7%A4%BA%E4%BE%8B)

 * PDBO使用手册请参考[PDBO使用手册](https://github.com/CHINA-JD/presto/wiki/PDBO%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C)

 * Presto参数说明请参考[Presto参数说明](https://github.com/CHINA-JD/presto/wiki/Presto%E5%8F%82%E6%95%B0%E8%AF%B4%E6%98%8E)

## General Changes
   * where条件和join连接条件中支持varchar到bigint和double的隐式转换

   * 动态加载catalog

   * 支持drop table(view) if exists语法(已合到presto的master版本中)

   * 支持create table [IF NOT EXISTS] tableName (columnDef)语法

   * 添加 system session 参数task_writor_count,动态设置task.writer-count参数值(已合到presto的master版本中)

## Hive Changes
   * 支持insert [overwrite/into] table [partition] query 语法

   * 支持create table动态分区

   * 将hive connector执行insert/create table时的默认存储格式为ORC

## JDBC Changes
   * 新增HBase/SQL Server/Oracle plugin

   * Presto for Database Optimizer(PDBO)

     * 支持多个节点读取一个表

     * 支持where条件下发到数据库中执行

     * 支持MySQL分库分表

     * 支持表数据缓存

     * 支持表切分时动态步长计算
