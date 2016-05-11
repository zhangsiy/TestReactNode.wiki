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