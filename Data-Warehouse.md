## Star Schemas
- [Understanding Star Schemas](http://gkmc.utah.edu/ebis_class/2003s/Oracle/DMB26/A73318/schemas.htm)

### Videos
- [Star Schema Foundations](https://app.pluralsight.com/library/courses/star-schema-foundations/table-of-contents)

## Data Normalization
- [Database Normalization Explained in Simple English](https://www.essentialsql.com/get-ready-to-learn-sql-database-normalization-explained-in-simple-english/)

## Azure Data Warehouse
## Modeling
- Data Types
  - Use the smallest data type which will support your data
  - Avoid defining all character columns to a large default length
  - Define columns as VARCHAR rather than NVARCHAR if you don't need Unicode
  - Goal is not to not only to save space but also move data as efficiently as possible
- Good Hash Key
  - Distributes evenly
  - Used for grouping
  - Used as join condition
  - Is not updated
  - Has more than 60 distinct values
- Lower granularity (week, month) can perform better depending on how much data you have
  - Example
    - 60 distributions x 365 partitions = 21900 data buckets
    - 21900 data buckets x ideal segment size (1M rows) = 21,900,000,000 rows
- Keys
  - Clustered Columnstore
    - Default table type
    - High compression ratio
    - Ideally segments of 1M rows
    - No secondary indexes
  - Heap
    - No index on the data
    - Fast load
    - No compression
    - Allows secondary indexes
  - Clustered B-Tree
    - Sorted index on the data
    - Fast singleton looup
    - No compression
    - Allows secondary indexes
- Fact tables
  - Large ones are better as Columnstores
  - Distributed through Hash key as much as possible as long as it is even
  - Partitioned only if the table is large enough to fill up each segment
- Dimension tables
  - Can be hash distributed or Round-Robin if there's no clear candidate join key
  - Columnstore for large dimensions
  - Heap or Clustered index for small dimensions
  - Add secondary indexes for alternate join columns
  - Partitioning is not recommended

### Articles
- [Handling data encoding issues while loading data to SQL Data Warehouse](https://azure.microsoft.com/en-us/blog/handling-data-encoding-issues-while-loading-data-to-sql-data-warehouse/?wt.mc_id=AID627566_QSG_SCL_183837)

### Videos
- [Azure SQL Data Warehouse: First Look](https://app.pluralsight.com/library/courses/azure-sql-data-warehouse-first-look/table-of-contents)
- [Azure Data Lake and Azure Data Warehouse: Applying Modern Practices to Your App](https://azure.microsoft.com/en-us/resources/videos/build-2016-azure-data-lake-and-azure-data-warehouse-applying-modern-practices-to-your-app/)

## Hadoop
- [Marketers ask: What can Hadoop do that my data warehouse can’t?](http://blogs.sas.com/content/customeranalytics/2015/07/10/marketers-ask-what-can-hadoop-do-that-my-data-warehouse-cant/)
- [Marketers ask: Why do we need Hadoop if we’re not doing big data?](http://blogs.sas.com/content/customeranalytics/2015/07/24/marketers-ask-why-do-we-need-hadoop-if-were-not-doing-big-data/)
- [Marketers Ask: Isn’t a Data Lake Just the Data Warehouse Revisited?](https://www.linkedin.com/pulse/marketers-ask-isnt-data-lake-just-warehouse-revisited-tamara-dull)

### Videos
- [HDInsight Deep Dive: Storm, HBase, and Hive](https://app.pluralsight.com/library/courses/hdinsight-deep-dive-storm-hbase-hive/table-of-contents)
- [SQL on Hadoop - Analyzing Big Data with Hive](https://app.pluralsight.com/library/courses/sql-hadoop-analyzing-big-data-hive/table-of-contents)
- [Getting Started with Hive for Relational Database Developers](https://app.pluralsight.com/library/courses/hive-relational-database-developers-getting-started/table-of-contents)

## Azure Data Lake
### Data Lake Store
- [Data Lake Store](https://azure.microsoft.com/en-us/services/data-lake-store/)
- [Comparing Azure Data Lake Store and Azure Blob Storage](https://docs.microsoft.com/en-us/azure/data-lake-store/data-lake-store-comparison-with-blob-storage)
- [Azure data lake is a Hadoop File System compatible with HDFS™ that works with the Hadoop ecosystem. What does this mean?](https://www.quora.com/Azure-data-lake-is-a-Hadoop-File-System-compatible-with-HDFS%E2%84%A2-that-works-with-the-Hadoop-ecosystem-What-does-this-mean)

### Data Lake Analytics
- [Data Lake Analytics](https://azure.microsoft.com/en-us/services/data-lake-analytics/)
- [Using Azure Analysis Services with Azure Data Lake Store](https://azure.microsoft.com/en-us/blog/using-azure-analysis-services-with-azure-data-lake-storage/)