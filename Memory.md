## Fundamentals

* https://docs.microsoft.com/en-us/dotnet/standard/garbage-collection/fundamentals 

## Managed Vs Native Heap
* Managed heap: a heap managed by .Net Runtime + a GC
  * Higher level code ("new" from C#) receives a handle, as indirection to the address of the memory
* Allocation on native heap returns the pointer to the memory address. 
* https://stackoverflow.com/questions/30723155/what-is-the-difference-between-managed-heap-and-native-heap-in-c-sharp-applicati