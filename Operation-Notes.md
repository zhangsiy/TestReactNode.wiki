[.Net](#net)
[Java](#java)
[AWS](#aws)
[Mobile](#mobile)

## <a name="net"></a>.Net
### ASP.Net Core running on Linux
* In rc2 and beyond (RTM), no more DNX and DNVM, and everything goes from the single tool set, .Net CLI.
* Self-host via [Kestrel](https://docs.asp.net/en/latest/fundamentals/servers.html#kestrel)
  * But should have reverse proxy put in front. i.e. IIS or Nginx nnm
* Install .Net Core
  * https://www.microsoft.com/net/core
* Develop with VS Code on Linux/Mac
  * https://docs.asp.net/en/latest/tutorials/your-first-mac-aspnet.html

### ASP.Net Core Development ###
* Ensure bower is installed
* Configure Swagger
  * https://github.com/domaindrivendev/Ahoy for basic setup
  * https://github.com/domaindrivendev/Ahoy/blob/master/test/WebSites/Basic/Startup.cs for configuration to use generated comment XML
* Config NLog
  * http://stackoverflow.com/questions/34679727/use-nlog-in-asp-net-5-application
* Convert between Core and non Core
  * Mostly just convert the project.json file.
* Use "appsettings.json" for custom application settings
  * Use StartUp's DI hook to bind and provide the strong typed settings
  * http://developer.telerik.com/featured/new-configuration-model-asp-net-core/
* Setup cache control in responses
  * https://docs.asp.net/en/latest/performance/caching/response.html
  * Configure the "CacheProfile" lists in Startup's ConfigureServices' AddMvc
  * Add attribute on Controllers and or Actions to use specified profiles
    * [ResponseCache(CacheProfileName = "Default")]

### Asp.Net 5 with Auth0
* [Auth0 Sample Project](https://github.com/auth0/auth0-aspnetcore/tree/master/examples) 

### Deploy via ElasticBeanStalk
* http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/dotnet-core-tutorial.html
  * dotnet publish -o output_folder
  * Zip up the content of the publish_folder to xyz.zip
  * Place a "aws-windows-deployment-manifest.json" file side by side with xyz.zip
  * Zip up the 2 files into another abc.zip
  * Use abc.zip for upload to deploy 

### Deploy via Docker (on AWS EC2 Container Service)
* Setup Docker 
  * Ubuntu: https://docs.docker.com/engine/installation/linux/ubuntulinux/ 
* Configure Docker for the project
  * https://stormpath.com/blog/tutorial-deploy-asp-net-core-on-linux-with-docker 
* Setting up a docker repository on AWS EC2 Container Service
  * As simple as hopping on the dashboard just create it by giving a name
* Setting up AWS CLI
  * http://docs.aws.amazon.com/cli/latest/userguide/installing.html
* Build Docker Image
  * use 'docker build -t <repo_name> -f <./path/to/Dockerfile>'. Run at root of the code package 
* Follow AWS Container Service push commands to push to the repo created above
  * This can be viewed on the AWS dashboard of your repo
* Now with the Docker image in the private AWS repo, proceed with configuring the cluster
  * First setup "Tasks" about how to use what image(s)
  * Then setup "Services" to run tasks defined.
  * Full steps here: http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_GetStarted.html
  * Another walk-through: https://aws.amazon.com/getting-started/tutorials/deploy-docker-containers/
  * Spin up EC2 Containter instances
    * Note have to find "ecs-optimized" AMIs from the "Community AMIs", and choose the AMI per the region you are in
    * Note have to setup an IAM role (can name "ecsInstanceRole"), with "AmazonEC2ContainerServiceforEC2Role" policy
    * Note step 10 from the AWS documentation below, to setup "user data" to designate the target cluster by cluster name, or the system will be attached to "Default" cluster
    * http://docs.aws.amazon.com/AmazonECS/latest/developerguide/launch_container_instance.html
    * Also see http://stackoverflow.com/questions/36523282/aws-ecs-error-when-running-task-no-container-instances-were-found-in-your-clust

### Hookup S3 storage

### Place CloudFront CDN
* Make sure all the default TTL configurations make sense
* Set origin to the Web Service's DNS
* Use ngrok tool to expose local host to publish, and hook up CDN to that for quick debugging on things like cache control headers.

### Setup search via ElasticSearch

### Proxy to ElasticSearch from the Web API
* First you might want to guard the ElasticSearch Domain with IAM access control
* With IAM key and secret text, could use the below package to create ES (NEST) client that signs every request with signature V4.
  * https://github.com/bcuff/elasticsearch-net-aws  

### Setup ElastiCache 

### Spin up a AWS Lambda function

### Hookup Authentication via Auth0

### Try out C# 6.0 features

### Try out Gulp

### ETL from Postgres to MongoDB

### Setup Nginx as reverse proxy for Kestrel
* http://druss.co/2015/06/asp-net-5-kestrel-nginx-web-server-on-linux/

### Try out bi-directional communication via SignalR

***

## <a name="java"></a>Java
### Replicate the above with Spring Boot

*** 

## <a name="aws"></a>AWS

### EC2 for Locust
* Setup instance on Console
* Download pem key file
* Associate a public IP to the instance
* Change permission of the key file
  * $path = ".\[KEY_FILE_NAME.pem]"
  * icacls.exe $path /reset
  * icacls.exe $path /GRANT:R "$($env:USERNAME):(R)"
  * icacls.exe $path /inheritance:r
* Now should be able to SSH
* Setup Python
  * sudo apt-get update
  * sudo apt-get install python3.7
  * sudo apt install python-pip
* Setup Virtual Env
  * virtualenv venv
  * source venv/bin/activate
* Setup locust in virtual env
  * pip install locustio
* Expose port (8089) for Locust dashboard
  * Edit security group's outbound rule to add a Custom TCP rule for the port

### AWS CLI
* Require Python and pip
* "aws configuration" setup user credential and region
* Edit "~/.aws/credentials" to setup a profile to use
```python
   [adminuser]
   aws_access_key_id = adminuser access key ID
   aws_secret_access_key = adminuser secret access key
   region = aws-region
```

### AWS Lambda
* Lambda functions themselves cannot be invoked as Rest endpoints. This is achieved via AWS API Gateway.
* Setup steps:
  * Tutorial: http://docs.aws.amazon.com/lambda/latest/dg/with-on-demand-https-example.html 
  * Code the function
    * Need to implement the "handler" function, which takes in an "event" as argument, that is expected for user to pass in the operation and target data for the function to know what and how to execute.
  * Create function code package
    * Need to zip
  * Need to have a IAM role that allows Lambda and any resource access (E.g. DynamoDB)
  * Can then create the Lambda function with AWS Console
  * Then use the Console to test the function
  ** Make sure the test payload matches the expectation of the "event" in the function

### AWS API Gateway
* This is to setup the "interface"/"gateway" to map external needs (e.g. Restful resource operations) to internal representations (e.g. Lambda Functions or any other facility, such as serve as a HTTP proxy)
* Setup steps:
  * Tutorial: http://docs.aws.amazon.com/lambda/latest/dg/with-on-demand-https-example-configure-event-source.html
  * Use the AWS console to create the API 
  * Then create a resource (in case of Rest API)
  * Now create methods on the resource
  * For Lambda integration
    * Select Lambda type, and enter the corresponding Lambda function name
  * For now the method defaults to not have any authorization, and in production, this needs to be configured: key pair or AWS role based.
  * Set both the API response and integration response content type to application/json
  * Now deploy the new API by choosing deploy from the Actions menu
    * Select the correct stage to deploy to
* Main use cases and benefits:
  * You might want to enable your application to integrate with very specific functionality that an AWS service provides, without the need to manage access keys and secret keys that AWS APIs require.
  * There may be application-specific restrictions you’d like to place on the API calls being made to AWS services that you would not be able to enforce if clients integrated with the AWS APIs directly.
  * You may get additional value out of using a different HTTP method from the method that is used by the AWS service. For example, creating a GET request as a proxy in front of an AWS API that requires an HTTP POST so that the response will be cached.
  * You can accomplish the above things without having to introduce a server-side application component that you need to manage or that could introduce increased latency. Even a lightweight Lambda function that calls a single AWS service API is code that you do not need to create or maintain if you use API Gateway directly as an AWS service proxy.
* Useful articles:
  * https://aws.amazon.com/blogs/compute/using-amazon-api-gateway-as-a-proxy-for-dynamodb/
  * http://docs.aws.amazon.com/apigateway/latest/developerguide/integrating-api-with-aws-services-s3.html
* Useful use cases in the near future:
  * Create Restful proxy to S3
* Authentication
  * Use API Key
    * http://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-api-keys.html
    * Once API key is created and associated with the resource/stage, add to request header a "x-api-key" field with the API Key. 
  * Use IAM roles/users
    * http://docs.aws.amazon.com/apigateway/latest/developerguide/permissions.html
  * Use Custom authorization
    * [How does custom authorization work](http://docs.aws.amazon.com/apigateway/latest/developerguide/use-custom-authorizer.html)
    * [Auth0 for AWS API Gateway](https://auth0.com/docs/integrations/aws-api-gateway/part-1)   

### CloudFront
* Cache Policy
  * Default to 24 hours, but respect cache controls in origin's response header
  * [CloudFront Expiration Policy](http://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Expiration.html#ExpirationDownloadDist) 
* With S3
  * Update on S3 object does not automatically trigger invalidation on CloudFront
  * There are ways to do this, but invalidation costs money
  * 2 Options:
    * Somehow set cache control headers to all objects on bucket. This benefits browsers also, but there does not seem to be an official way (3rd party has tools) to do it. 
    * Do not allow mutate of S3 objects, always create new, and better versioned, objects, where possible. 

### Programmatically spin up and manage Lambda functions
* Setup Lambda function
  * Need a role to be defined, that can access Lambda and the source to trigger the function (such as S3), and any other AWS access needed (such as if you want Lambda to publish an event to SNS, the role needs access to SNS)
* Create a subscription to the SNS topic, such as another Lambda or an end point or a SQS queue to allow async processing of the lambda output.
  * Sample code to publish to SNS from Lambda: http://stackoverflow.com/questions/31484868/can-you-publish-a-message-to-an-sns-topic-using-an-aws-lambda-function-backed-by
* AWS SDK for Asp.Net Core
  * Require to configure credentials via profile files
    *  C:\Users\{username}\.aws\credentials
  * The proposed solution to use the extension package "AWSSDK.Extensions.NETCore.Setup" does not work when targeting 4.5.2
  * Have to read the configuration section out and construct
    * StoredProfileAWSCredentials as AWSCredentials object needed
    * RegisonEndpoint as aws endpoint object needed
  * Then Can use those to fulfill the constructors such as AmazonS3Client
* Setup a Lambda repo management facility
  * Setup a S3 bucket to hold all Lambda deployment packages
    * Each is a .zip file contains the files per Lambda requirements for specific language. E.g. for JS, the ZIP file should contain a index.js file which contains the code.
  * Setup a Lambda function that
    * is triggered by an update to an object in the S3 bucket above
    * update or create Lambda functions with the event data
      * See https://aws.amazon.com/blogs/compute/new-deployment-options-for-aws-lambda/
    * Need to do all of the following
      * Able to use lambda SDK to check existense of the function (getFunction)
      * Able to use lambda SDK to update function code if already exists (updateFunctionCode)
      * Able to use lambda SDK to create function if none exists (createFunction)
      * Able to use lambda SDK to attach the right permission to the newly created function (addPermission)
      * Able to use SNS SDK to subscribe the newly created function to the SNS topic it needs to observe (sns.subscribe). 
        * Or other services in a similar fashsion.
      * Setup reference document: https://aws.amazon.com/blogs/mobile/invoking-aws-lambda-functions-via-amazon-sns/
* CC Distributed Attribute Calculation Architecture Diagram
  * https://www.lucidchart.com/invitations/accept/bdbd9b1d-ade8-4849-8719-87ae8b34cd60
* S3 events to SNS
  * Open up permissions on SNS
    * http://docs.aws.amazon.com/AmazonS3/latest/dev/NotificationHowTo.html#grant-destinations-permissions-to-s3
  * Configure on S3 bucket
    * On "Properties", go to Events
    * Add the right events for the S3 to notify about set of operations. such as notifying SNS topic about S3 object updated/created/deleted.

## <a name="mobile"></a>Mobile
### React Native 
* Develop with the support of ExponentJs
  * Editor setup
    * Use Atom
    * Install the base "Linter" package
    * Install the "linter-eslint" package
  * Dev environment setup
    * Requires Mac to have smooth support for both Android and IOS
    * Go to exponentjs.com and download its XDE
    * On your mobile device, go to the corresponding application store and install Exponent-Js' APP
    * Go to ngrok.com, and download the tool, which is to allow exposing localhost to external for testing.
    * Install ios simulator
      * Install Xcode from App Store
      * Next, open up Xcode, go to preferences and click the Components tab, install a simulator (I used ios 9.0)
    * Install android simulator
      * Follow the Genymotion Installation guide, and choose the Basic Plan, which is free
      * It seems that "Start On Andriod" directlt from the Exponent XDE does not work.
        * Try downloading the lastest Exponent APP APK (I was able to get one from apkpure.com)
        * Drag the apk file to the Andriod enulator window to get it installed
        * Open Exponent APP, and in the browse address bar, type in the link advertised on the XDE window.
        * From this point on, you could simply refresh the page to load the updated APP.
    * Have node-js and npm ready in the development environment
    * Once checked out the project's source code, run npm install to install all dependencies from the package.json
    * Then you can load the project from within XDE
      * If you run into errors about watchman, try below steps
        * Have homebrew ready on your mac
        * npm r -g watchman
        * brew update && brew upgrade
        * brew install watchman
  * Initial code base setup
    * Setup for eslint support
      * https://medium.com/the-react-native-log/getting-eslint-right-in-react-native-bd27524cc77b#.5xu20ekp7
* React Native Notes
  * Full documenation: https://facebook.github.io/react-native/docs/getting-started.html
  * Code is (mostly) cross-platform, but need per-platform configuration to package/build
  * Starting v0.28, React Native support a built-in type "ActivityIndicator" to implement spinner, but this is not currently compatible with some components in ExponentJs
  * Press-and-hold behavior, there is no built in type for it, but can be implemented
    * http://browniefed.com/blog/react-native-press-and-hold-button-actions/
  * To make Web API calls, use the "fetch" facility
    * https://facebook.github.io/react-native/docs/network.html
    * Returns promises, which can be handled the normal way, i.e. with ".then(successHandler, errorHandler)"
  * To get current location
    * Use navigator.geolocation.getCurrentPosition
    * https://facebook.github.io/react-native/docs/geolocation.html
* React + Redux Notes
  * Use of 'react-redux' package
    * Wrap the root node of the app with <Provider> tag, with the global store specified
    * For every component needing access to store, do "export default connect()(Component)" to inject "dispatch" onto the "props"
    * Pass a "mapDispatchToProp" function to "connect()" to map functions to dispatch actions onto "props"
    * Pass a "mapStateToProp" function to "connect()" to map (interested portions of) the global state to "props" 
  * Requires "redux-thunk" to be able to use async actions.
    * See http://redux.js.org/docs/advanced/AsyncActions.html
  * Use "fetch" to deal with networking
    * https://facebook.github.io/react-native/docs/network.html