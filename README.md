# High-Availability AWS Infrastructure with CloudFormation

CloudFormation project that provisions a highly available web application environment across two Availability Zones. The stack creates public and private subnets, NAT gateways, an Application Load Balancer, an EC2 Auto Scaling Group, and a private RDS MySQL database.

## Architecture

- VPC with DNS support and hostnames
- Two public subnets across two Availability Zones
- Two private subnets with separate NAT gateway routes
- Internet Gateway for public internet access
- Application Load Balancer on port 80
- EC2 Auto Scaling Group with 2–3 Amazon Linux 2 instances
- Apache HTTP Server installed through EC2 launch-template UserData
- RDS MySQL database in private subnets
- Security groups scoped to load-balancer traffic and backend database access
- Storage encryption and managed RDS master password

![High availability architecture](High%20Availability%20IAC%20Architecture%20Diagram.png)

## AWS resources

The CloudFormation template provisions:

- `AWS::EC2::VPC`, public/private subnets, route tables, Internet Gateway, and NAT gateways
- `AWS::ElasticLoadBalancingV2::LoadBalancer`, listener, target group, and listener rule
- `AWS::EC2::LaunchTemplate` and `AWS::AutoScaling::AutoScalingGroup`
- `AWS::EC2::SecurityGroup` resources for the load balancer and application servers
- `AWS::RDS::DBInstance` and `AWS::RDS::DBSubnetGroup`
- Encrypted GP2 database storage and a private, non-publicly-accessible MySQL instance

## Repository files

- `infrastructure.yaml`: complete CloudFormation template
- `params.json`: example stack parameters
- `High Availability IAC Architecture Diagram.png`: architecture diagram
- `Team 7 Report (latex).pdf` and `Team 7 Project Report.pdf`: project reports
- `Team 7 Presentation.pptx`: project presentation

## Prerequisites

- AWS account with permission to create VPC, EC2, Auto Scaling, Elastic Load Balancing, and RDS resources
- AWS CLI configured with credentials for the target account and region
- A region with at least two Availability Zones
- Budget awareness: NAT gateways, EC2 instances, load balancing, and RDS incur AWS charges

## Deploy

Deploy the stack with the included parameters:

```powershell
aws cloudformation create-stack `
  --stack-name ha-iac-project `
  --template-body file://infrastructure.yaml `
  --parameters file://params.json
```

Wait for stack creation:

```powershell
aws cloudformation wait stack-create-complete --stack-name ha-iac-project
```

Retrieve the public application URL:

```powershell
aws cloudformation describe-stacks `
  --stack-name ha-iac-project `
  --query "Stacks[0].Outputs[?OutputKey=='WebAppLoadBalancerDNSName'].OutputValue" `
  --output text
```

Open the returned `http://...` URL in a browser.

## Clean up

The RDS instance has `DeletionPolicy: Retain` and `UpdateReplacePolicy: Retain`, so deleting the CloudFormation stack does not delete it. Back up and delete the database separately if it is no longer needed.

```powershell
aws cloudformation delete-stack --stack-name ha-iac-project
```

## Parameters

| Parameter | Default | Purpose |
|---|---|---|
| `EnvironmentName` | `HA-Project` | Prefix and environment name |
| `VpcNetCIDR` | `10.0.0.0/16` | VPC IPv4 CIDR |
| `PubSubnet01CIDR` | `10.0.1.0/24` | First public subnet CIDR |
| `PubSubnet02CIDR` | `10.0.2.0/24` | Second public subnet CIDR |
| `PrivSubnet01CIDR` | `10.0.3.0/24` | First private subnet CIDR |
| `PrivSubnet02CIDR` | `10.0.4.0/24` | Second private subnet CIDR |
| `InstanceType` | `t3.micro` | EC2 application-server type |

## Team project

This repository documents a Team 7 cloud infrastructure assignment. The project report and presentation include the implementation details and architecture evidence.