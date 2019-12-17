# Redis

## AWS - ElastiCache
* As of Dec 2019, ElastiCache still bakes in the expectation that connections to clusters are made directly from within the same VPC. 
  * ElastiCache clusters only expose DNS/IP that is private to the VPC, and hence there is no direct public access to the cluster. 
  * It is possible to connect from outside of AWS, but that takes a setup and manage of a NAT instance in EC2, and configure all the networking/routing.
* As a result, for development and connection from local, the effort above outweighs the effort, and the recommendation would be simply spin up a local Redis container to satisfy the abstraction expectation. 
  * Certainly ensure the application's environment configurations to point at ElastiCache cluster in deployed environments, but point at the local instance for local environment.  

### Setup Redis for local development
* `docker pull` the redis image from the official site
* Spin up a container with the proper name and port exposed
  * `docker run -d --name <redis_instance_name> -p 6379:6379 redis`
* Connect to the cluster via "localhost:6379"  