## DynamoDb

* Core Component documentation
  * [AWS Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html)
* Keys
  * Partition Attribute/Key goes into the hash function to determine physical partition a record lands on
  * Range/Sort Attribute/Key, if specified, would be used to sort records that landed in the same partition
  * If range key specified, than the primary/unique key is the composite key of Partition Attribute + Range Attribute
* Index
  * Global Secondary Index
    * 0 to 5 
    * An index with a partition key and sort key that can be different from those on the table
    * Every one of these belong to a table, called "base table"
    * Query would be against the index on the table specified
    * Select the set of attributes to project/copy to the index from base table when the GSI is created
    * DynamoDB would manage the synchronization between base table and the indexes
   