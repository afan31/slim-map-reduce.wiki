MapReduce is a programming model for processing large amounts of data in a parallel and distributed fashion. It is useful for large, long-running jobs that cannot be handled within the scope of a single request, tasks like:

* Analyzing application logs
* Aggregating related data from external sources
* Transforming data from one format to another
* Exporting data for external analysis

With the slim-map-reduce MapReduce libraries, your code can run efficiently and scale efficiently. The code takes care of the details of partitioning the input data, scheduling execution across a set of machines, handling failures, and reading/writing to the Amazon S3 platform.