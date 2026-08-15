# AWS VPC Terraform Module

This Terraform module creates an AWS VPC with public and private subnets in different availability zones.

## Usage

```hcl
module "vpc" {
  source = "./aws-vpc"

  vpc_cidr              = "10.0.0.0/16"
  vpc_name              = "my-vpc"
  public_subnet_cidrs   = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnet_azs     = ["us-west-2a", "us-west-2b"]
  private_subnet_cidrs  = ["10.0.3.0/24", "10.0.4.0/24"]
  private_subnet_azs    = ["us-west-2a", "us-west-2b"]
}
```

## Variables

- `vpc_cidr`: CIDR block for the VPC.
- `vpc_name`: Name for the VPC.
- `enable_dns_support`: Whether to enable DNS support.
- `enable_dns_hostnames`: Whether to enable DNS hostnames.
- `public_subnet_cidrs`: List of CIDR blocks for public subnets.
- `public_subnet_azs`: List of availability zones for public subnets.
- `private_subnet_cidrs`: List of CIDR blocks for private subnets.
- `private_subnet_azs`: List of availability zones for private subnets.

## Outputs

- `vpc_id`: ID of the VPC.
- `public_subnet_ids`: List of public subnet IDs.
- `private_subnet_ids`: List of private subnet IDs.

This module provides a basic structure for creating an AWS VPC with public and private subnets. You can expand it
by adding more features such as NAT gateways, security groups, and more, depending on your requirements.
