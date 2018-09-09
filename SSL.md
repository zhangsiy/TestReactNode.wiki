## AWS

* Request certificate from ACM 
  * https://docs.aws.amazon.com/acm/latest/userguide/gs-acm-request-public.html
  * Use DNS validation if you have admin right to the hosted zone. i.e. you can manage records in it.
* Deploy to CloudFront Distribution
  * This is directly configurable on the distribution.
* Deploy to ECS Cluster
  * During create new cluster, you can configure certificate and port 443 listener right inline.
  * For existing cluster
    * Go to corresponding (Application)Load Balancer
    * Under listeners, add one for HTTPS
    * Select the previously created certificate.
    * Add rule to forward to the corresponding Target Group
    * Go to corresponding Target Group
    * Add an inbound rule for HTTPs and port 443
* Deploy to Static Website Hosted via S3
  * Seems that you have to create a CloudFront distribution for it, and deploy certificate for the CF distribution.

## Notes

* Wildcards can only cover 1 level of sub-domain.
  * E.g. abc.com and *.abc.com, but "*.*.abc.com" is not allowed
  * In that case just add more domains to the certificate. i.e. add both "*.abc.com" and "*.first.abc.com"


