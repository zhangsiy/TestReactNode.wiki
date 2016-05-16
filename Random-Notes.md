## .Net
### MVC.Net 6
* WebAPI
  * POST/PUT requires [FromBody], whether it is simple or complex type
  * Plain text and JSON are the only 2 default formatter supported. Other formatters have to be explicitly configured.
    ```
     services.Configure<MvcOptions>(options =>
     {
         options.AddXmlDataContractSerializerFormatter();
     });
    ```