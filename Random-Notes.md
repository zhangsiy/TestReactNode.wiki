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