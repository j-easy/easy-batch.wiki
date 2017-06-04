# What is Easy Batch?

Welcome to the Easy Batch wiki! Easy Batch is a framework that aims to simplify batch processing with Java. It's goal is to free you from boilerplate code for tedious tasks such as reading, writing, filtering, parsing, validating data and let you concentrate on your batch processing business logic.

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
		<td>Job Monitoring / Scheduling</td>
		<td></td>
		<td>x</td>
	</tr>
	</tbody>
</table>

</div>

# How does it work?

Easy Batch jobs are simple processing pipelines. Records are read in sequence from a data source, processed in pipeline and written in batches to a data sink:

![batch-process](http://www.easybatch.org/img/eb/batch-processing.png)

Easy Batch provides the `Record` and `Batch` APIs to abstract data format and process records in a consistent way regardless of the data source/sink types.

# Show me the code!

Let's suppose you have to deal with tweets represented by a Tweet class. Here is an example:

```java
Job job = JobBuilder.aNewJob()
    .named("transform tweets")
    .reader(new FlatFileRecordReader("tweets.csv"))
    .filter(new HeaderRecordFilter())
    .mapper(new DelimitedRecordMapper(Tweet.class))
    .marshaller(new XmlRecordMarshaller(Tweet.class))
    .writer(new FileRecordWriter("tweets.xml"))
    .batchSize(10)
    .build();

JobReport report = new JobExecutor().execute(job);
```

Can you guess what does this example do? Easy, isn't it?

This is what Easy Batch is all about! Making your code declarative, intuitive, easy to read, understand, test and maintain.

# Acknowledgments

* YOURKIT : Many thanks to [YourKit, LLC](https://www.yourkit.com/) for providing a free license of [YourKit Java Profiler](https://www.yourkit.com/java/profiler/index.jsp) to kindly support the development of Easy Batch.

![yourkit](http://www.easybatch.org/img/logo/yourkit-logo.png)


* JETBRAINS : Many thanks to [JetBrains](https://www.jetbrains.com/) for providing a free license of [IntelliJ IDEA](https://www.jetbrains.com/idea/) to kindly support the development of Easy Batch.

![intellijidea](http://www.easybatch.org/img/logo/intellijidea-logo.png)

* TRAVIS CI : Many thanks to [Travis CI](https://travis-ci.org/) for providing a free continuous integration service for open source projects.

![travisci](http://www.easybatch.org/img/logo/travisci-logo.png)