A `RecordWriter` writes the payload of a record to a data sink. Easy Batch comes with common record writers to write data to a variety of data sinks:

* Databases
* Files
* JMS queues
* The standard output/error
* etc

Record writers write the payload of records to the data sink, except the `BlockingQueueRecordWriter` which writes the record itself (and not its payload) to the target queue.

Here is a table of built-in writers and how to use them:

|Data sink |Writer |Module
|-|-|-|
|Output stream|OutputStreamRecordWriter|easybatch-core
|Standard output|StandardOutputRecordWriter|easybatch-core
|Standard error|StandardErrorRecordWriter|easybatch-core
|File|FileRecordWriter|easybatch-core
|MsExcel File|MsExcelRecordWriter|easybatch-msexcel
|String|StringRecordWriter|easybatch-core
|Collection|CollectionRecordWriter|easybatch-core
|Relational database|JdbcRecordWriter|easybatch-jdbc
|Relational database|JpaRecordWriter|easybatch-jpa
|Relational database|HibernateRecordWriter|easybatch-hibernate
|MongoDB|MongoDBRecordWriter|easybatch-mongodb
|BlockingQueue|BlockingQueueRecordWriter|easybatch-core
|BlockingQueue|RoundRobinBlockingQueueRecordWriter|easybatch-core
|BlockingQueue|ContentBasedBlockingQueueRecordWriter|easybatch-core
|BlockingQueue|RandomBlockingQueueRecordWriter|easybatch-core
|Jms Queue|JmsQueueRecordWriter|easybatch-jms
|Jms Queue|RoundRobinJmsQueueRecordWriter|easybatch-jms
|Jms Queue|ContentBasedJmsQueueRecordWriter|easybatch-jms
|Jms Queue|RandomJmsQueueRecordWriter|easybatch-jms

### Considerations and hints

* The `JdbcRecordWriter` handles database transactions. A transaction will be created and committed/rolled back after each batch.

* The `JpaRecordWriter` expects a Java object as input and not a `Record`.
Make sure to map records to your domain object type before passing them to the `JpaRecordWriter`.
The `JpaRecordWriter` handles database transactions.
A transaction will be created and committed/rolled back after each batch.

* The `HibernateRecordWriter` expects a Java object as input and not a `Record`.
Make sure to map records to your domain object type before passing them to the `HibernateRecordWriter`.
This writer handles database transactions. A transaction will be created and committed/rolled back after each batch.

### Handling data writing failures

Sometimes, the data sink may be temporarily unavailable. In this case, the record writer will fail to write data and the job will be aborted.
The `RetryableRecordWriter` can be used to retry writing data using a delegate `RecordWriter` with a `RetryPolicy`.

```java
Job job = new JobBuilder()
    .writer(new RetryableRecordWriter(unreliableDataSinkWriter, new RetryPolicy(5, 1, SECONDS)))
    .build();
```

This will make the writer retries at most 5 times waiting one second between each attempt. If after 5 attempts the data sink is still unreachable, the job will be aborted.

### Performance notes

A `JdbcRecord` has a `java.sql.ResultSet` as payload. In a scenario where you have a master job that reads data from a relational database and dispatch them to workers,
the master job could have finished reading the data source and dispatched all records to worker queues,
while workers are still processing those records.
Hence, the master job will close the database connection and the dispatched JDBC records are no more usable since their payload depend on the connection that has been closed by the master job!

A solution to this problem is to make the master job map JDBC records to domain objects and dispatch those objects safely to workers.
You can find an example in the [fork/join tutorial](https://github.com/j-easy/easy-batch/easy-batch-tutorials/tree/master/src/main/java/org/easybatch/tutorials/advanced/parallel#processing-data-in-parallel-with-forkjoin-model).