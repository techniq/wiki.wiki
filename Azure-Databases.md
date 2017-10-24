## SQL Server
- Basic (2GB max) available for $5/month
- Smallest Standard (250GB max) available for $15/month
- [The ongoing scourge that is SQL injection and Azure’s new SQL Database Threat Detection](https://www.troyhunt.com/the-ongoing-scourge-that-is-sql/)
- [Elastic queries](https://docs.microsoft.com/en-us/azure/sql-database/sql-database-elastic-query-overview)
- [Sync data](https://docs.microsoft.com/en-us/azure/sql-database/sql-database-get-started-sql-data-sync)
- [SQL Server Business Intelligence in Azure Virtual Machines](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/sqlclassic/virtual-machines-windows-classic-ps-sql-bi)

## MySQL
### Options 
- Azure Database for MySQL (currently preview)
  - Smallest Basic (50GB included) starts at $15/month
- MySQL in App

## Postgres
- Azure Database for Postgres (currently preview)
  - Smallest Basic (50GB included) starts at $15/month

## Cosmos DB
- Used to be called DocumentDB
- Supports SQL, MongoDB API, Azure Table API, and Gremlin (graph) API

## Azure Tables
- Key-value storage
- Indexes on `PartitionKey` and `RowKey` only
- Supports OData filtering but not ordering
  - Use `RowKey` to keep items sorted, such as in [reverse chronological](https://stackoverflow.com/questions/40593939/how-to-retrieve-latest-record-using-rowkey-or-timestamp-in-azure-table-storage)
    - C#: `DateTime.MaxValue.Ticks - DateTime.UtcNow.Ticks`
    - Javascript: `new Date(864e13).getTime() - new Date().getTime()`
      - `864e13` is the max javascript date
    - Values should also be left padded with `0`, but not really an issue for either implementation for a few hundred years
    - See also
      - [Using Numbers as Keys in Windows Azure](http://blog.smarx.com/posts/using-numbers-as-keys-in-windows-azure)
      - [Effective way of fetching diagnostics data from Windows Azure Diagnostics Table (Hint: Use PartitionKey)](http://gauravmantri.com/2012/02/17/effective-way-of-fetching-diagnostics-data-from-windows-azure-diagnostics-table-hint-use-partitionkey/)

### Use cases
- Caching
- Cheap storage

### Restrictions
- No column ordering

### Reference
- [Table Design Guide](https://docs.microsoft.com/en-us/azure/storage/storage-table-design-guide)

## MongoDB
- Run using a Bitnami image on a VM of your choice
- Use MongoDB Atlas hosting

## Redis

## [SQL Data Warehouse](https://azure.microsoft.com/en-us/services/sql-data-warehouse/)
- [What is Azure SQL Data Warehouse?](https://docs.microsoft.com/en-us/azure/sql-data-warehouse/sql-data-warehouse-overview-what-is)
### Videos
- [Overview of Azure SQL Data Warehouse](https://azure.microsoft.com/en-us/resources/videos/azurecon-2015-overview-of-azure-sql-data-warehouse/)

## Data Lake
- https://azure.microsoft.com/en-us/solutions/data-lake/

### Videos
- [Azure Data Lake: Making Big Data Easy](https://azure.microsoft.com/en-us/resources/videos/azure-data-lake-making-big-data-easy/)

## Comparisons
- [Pricing](https://docs.google.com/spreadsheets/d/10rxl9pz4AXRZ0VYEtCEsRuwHTs1CIf6iQCOxANwWXjI/edit#gid=394868504)