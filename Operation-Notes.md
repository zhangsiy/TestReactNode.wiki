## .Net
### WebAPI via ASP.Net Core running on Linux
* In rc2, no more DNX and DNVM, and everything goes from the single tool set, .Net CLI.

### Deploy via Docker

### Hookup S3 storage

### Place CloudFront CDN

### Setup ElastiCache 

### Spin up a AWS Lambda function

### Setup search via ElasticSearch

### Hookup Authentication via Auth0

### Try out C# 6.0 features

### Try out Gulp

### ETL from Postgres to MongoDB


***

## Java
### Replicate the above with Spring Boot

*** 

## AWS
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
* Tutorial: http://docs.aws.amazon.com/lambda/latest/dg/with-on-demand-https-example.html 
* Create function package
** Need to zip
