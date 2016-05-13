## Concepts
###  .Net Core Vs. Mono
* .Net Core
  * .NET Core 5 is a modular runtime and library implementation that includes a subset of the .NET Framework.
    * No UI Libraries, which are tight coupled with Windows
  * Supported on Windows, Mac and Linux.
  * Consists of a set of libraries, called “CoreFX”, and a small, optimized runtime, called “CoreCLR”.
  * Modular. Pull in, on demand, the needed subset of libraries to use.
  * Deployment leap: Enables bundling of .NET itself into your application deliverable, with no need for .NET to be present on the target machine(s)
  * .NET Core is open-source
  * ![](http://steveperkins.com/wp-content/uploads/2015/05/2577.DotNet2015.png-550x0.png)
* Mono
  * Open source alternative to .Net
  * Not Microsoft project
  * Using C# to write Mobil Apps 

### SqlServer Clustered Vs. Non-clustered Index
Quoted from MSDN
> 
* Clustered
  * Clustered indexes sort and store the data rows in the table or view based on their key values. These are the columns included in the index definition. There can be only one clustered index per table, because the data rows themselves can be sorted in only one order.
  * The only time the data rows in a table are stored in sorted order is when the table contains a clustered index. When a table has a clustered index, the table is called a clustered table. If a table has no clustered index, its data rows are stored in an unordered structure called a heap.
* Nonclustered
  * Nonclustered indexes have a structure separate from the data rows. A nonclustered index contains the nonclustered index key values and each key value entry has a pointer to the data row that contains the key value.
  * The pointer from an index row in a nonclustered index to a data row is called a row locator. The structure of the row locator depends on whether the data pages are stored in a heap or a clustered table. For a heap, a row locator is a pointer to the row. For a clustered table, the row locator is the clustered index key.
  * You can add nonkey columns to the leaf level of the nonclustered index to by-pass existing index key limits, 900 bytes and 16 key columns, and execute fully covered, indexed, queries. For more information, see Create Indexes with Included Columns.