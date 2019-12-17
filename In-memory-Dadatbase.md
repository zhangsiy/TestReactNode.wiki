## Redis

### AWS - ElastiCache
* As of Dec 2019, ElastiCache still bakes in the expectation that connections to clusters are made directly from within the same VPC. 
  * ElastiCache clusters only expose DNS/IP that is private to the VPC, and hence there is no direct public access to the cluster. 
  * It is possible to connect from outside of AWS, but that takes a setup and manage of a NAT instance in EC2, and configure all the networking/routing.
* As a result, for development and connection from local, the effort above outweighs the effort, and the recommendation would be simply spin up a local Redis container to satisfy the abstraction expectation. 
  * Certainly ensure the application's environment configurations to point at ElastiCache cluster in deployed environments, but point at the local instance for local environment.     