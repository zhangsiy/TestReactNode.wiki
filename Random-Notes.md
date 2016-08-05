## .Net
### MVC.Net 6
* WebAPI
  * POST/PUT requires [FromBody], whether it is simple or complex type
  * Plain text and JSON are the only 2 default formatter supported. Other formatters have to be explicitly configured.
```python
     services.Configure<MvcOptions>(options =>
     {
         options.AddXmlDataContractSerializerFormatter();
     });
```
* Dependency Injection/IoC Container
  * Built-in support. Register services in "ConfigureServices" methon in StartUp class.
  * Support 3 life-time specs: transient (initialized every time), scoped (per request), singleton (per process)
  * How to reference: [From Scott Allen's Blog](http://odetocode.com/blogs/scott/archive/2016/02/18/avoiding-the-service-locator-pattern-in-asp-net-core.aspx) 

## Visual Studio
* Keyboard shortcuts
  * Ctrl + , => navigate to (symbols)
  * Ctrl + D => Quick Watch
  * Ctrl + F10 => Run to cursor
* Debugging Tools
  * When seeing a variable tooltip, use the magnifying icon to select the right viewer for things like XML, etc.
  * "locals" window shows all local variables, "autos" window shows variables involved in the last executed line and the line about to run.
  * "Quick Watch" can display expressions not just variables 
  * Immediate Window
    * use "?" as the prefix for queries. E.g. ?x to display value of 'x' and ?x+5 to evaluate 'x+5' or even something more complicated
  * Break points
    * Conditional: Hangover the break point and select "settings", select "condition" to setup condition expression
    * Trace: Hangover the break point and select "settings", select "action" to setup what to do about context at this break point (such as log a bunch of variables)
  * Run to cursor
    * Place your cursor and run up to the line