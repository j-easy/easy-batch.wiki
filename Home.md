# What is Easy Batch?

Welcome to the wiki of Easy Batch! Easy Batch is a framework that aims to simplify batch processing with Java. It's goal is to free you from boilerplate code for tedious tasks such as reading, writing, filtering, parsing, validating data and let you concentrate on your batch processing business logic.

The motivation behind the framework is to make your life easier. Easy Batch is a lightweight framework that you can configure easily with a fluent Java API and run in a standalone mode or embedded in an application server.

<div align="center">

<table>
	<thead>
	<tr>
		<th>Task</th>
		<th>You</th>
		<th>Easy Batch</th>
	</tr>
	</thead>
	<tbody>
	<tr>
		<td>Implement business logic</td>
		<td>x</td>
		<td></td>
	</tr>
	<tr>
		<td>Handle resources I/O</td>
		<td></td>
		<td>x</td>
	</tr>
	<tr>
		<td>Data filtering / validation</td>
		<td></td>
		<td>x</td>
	</tr>
	<tr>
		<td>Type conversion</td>
		<td></td>
		<td>x</td>
	</tr>
	<tr>
		<td>Objects marshalling / unmarshalling</td>
		<td></td>
		<td>x</td>
	</tr>
	<tr>
		<td>Transaction management</td>
		<td></td>
		<td>x</td>
	</tr>
	<tr>
		<td>Logging / Reporting</td>
		<td></td>
		<td>x</td>
	</tr>
	<tr>
		<td>Job Monitoring</td>
		<td></td>
		<td>x</td>
	</tr>
	</tbody>
</table>

</div>

# How does it work?

Easy Batch jobs are simple processing pipelines. Records are read in sequence from a data source, processed in pipeline and written in batches to a data sink:

[[images/batch-processing.png]]

Easy Batch provides the `Record` and `Batch` APIs to abstract data format and process records in a consistent way regardless of the data source/sink types.

# Show me the code!

Let's suppose you have some tweets represented by a `Tweet` class and you want to transform them from CSV to XML. Here is how to do it with Easy Batch:

```java
Path inputFile = Paths.get("tweets.csv");
Path outputFile = Paths.get("tweets.xml");
Job job = new JobBuilder()
         .reader(new FlatFileRecordReader(inputFile))
         .filter(new HeaderRecordFilter())
         .mapper(new DelimitedRecordMapper(Tweet.class, "id", "user", "message"))
         .marshaller(new XmlRecordMarshaller(Tweet.class))
         .writer(new FileRecordWriter(outputFile))
         .batchSize(10)
         .build();

JobExecutor jobExecutor = new JobExecutor();
JobReport report = jobExecutor.execute(job);
jobExecutor.shutdown();
```

Easy Batch makes your code declarative, intuitive, easy to read, understand, test and maintain.