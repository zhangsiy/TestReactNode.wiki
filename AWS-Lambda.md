### General
* Server-less
* No administration
* Only thing to consider is memory allocation to functions

### .Net Core
* Why?
  * Corss-platform
  * Performance: Memory
  * Open source
* How?
  * Use Core CLI to publish to a folder
  * Zip up and upload to AWS 

#### Funcitons
* Can be static or instance method
  * Must have a default constructor for instance method
* Can take 0 or 1 params
  * `public void FunctionHanlder()`
  * `public void FunctionHandler(S3Event event)`
* Can take optional ILambdaContext
* must be async, returns a Task
* No generic functions: no IDictionary<T> MyFunction()
* Function executes in response to events: S3, Kenisis, SNS, etc.

#### Invocation
* API Gateway
  * Authentication
  * Versioning
  * Monitoring

#### Project with Visual Studio
* VS AWS toolkit has templates
* VS support upload to Lambda directly
* Can also manage the expected environment variables and all knobs in VS, too.

#### Project with Command line
* Use Yeoman to generate project template
  * `npm install -g yo`
  * `npm install -g generator-aws-lambda-dotnet`
  * `yo aws-lambda-dotnet`
* Use package restore to get AWS toolkit package
* `dotnet lambda <command> <args>`

### Serverless Application
* Use serverless template to specify all the configurations needed
  * also specifies the configurations of the functions

### Further Integration with Web API
* AWS API Gateway Proxy Integration to foward all requests to a Lambda Function
* Have the Lambda function to convert how requests and responses are represented between API Gateways and ASP.Net Core
* "Amazon.Lambda.AspNetCoreServer" Nuget Package

#### Operations
* Make normal Web API .Net Core project
  * Only change is to replace the entry point of the program: Main function
* Add dependency to "Amazon.Lambda.AspNetCoreServer" Nuget Package
* Add a new class "LambdaFunction" to extend "APIGatewayProxyFunction"
  * Init function to take the non-iis specific part of the host building
  * and `.UseAPIGateway()`  
* Then needs to add "Amazon.Lambda.Tools" dependency as type "build" to allow AWS to know this is intended for Lambda deployment
* Also add "Amazon.Lambda.Tools" to "tools" section
* Now this can be published to Lambda
* Then need to add API Gateway as the front-end, using the Serverless-Template
  * Add the template
  * Put in the Lambda function handler

### Resources
* https://www.youtube.com/watch?v=Ymn6WGCSjE4