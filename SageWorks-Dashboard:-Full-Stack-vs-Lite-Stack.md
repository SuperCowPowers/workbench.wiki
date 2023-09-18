# Lite and Full AWS Stacks for SageWorks Dashboard Deployment

Below is a comparison of the "Lite" and "Full" versions of the SageWorks Dashboard application. Each has its merits and drawbacks, particularly when it comes to AWS costs.

## Lite Version

### Pros
1. **Cost-Efficient**: Only deploys one EC2 instance with ECS and avoids extra services like Elasticache, NAT Gateways, and Load Balancer, resulting in lower costs.

### Cons
1. **Limited Scalability**: Does not support multiple instances and load balancing out of the box.


## Full Version

### Pros

1. **Scalability**: Includes an Application Load Balancer and uses ECS with Fargate, and ElasticCache for more robust scaling options.
1. **Higher Security**: Utilizes security groups for both the ECS tasks, load balancer, plus VPC private subnets for Redis and the utilization of NAT Gateways.

### Cons

1. **Cost**: This setup uses additional AWS services like Elasticache, Load Balancer, and NAT Gateways.
