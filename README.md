# Terraform AWS EC2 Instance Provisioning

## Overview

This Terraform project provisions an AWS EC2 instance in the `ap-south-1` (Mumbai) region using parameterized configuration. The project uses variables to manage AMI, instance type, and subnet ID for flexible deployment.

## Technologies Used

- Terraform
- AWS EC2
- AWS VPC and Subnet

## Project Structure

- `main.tf` – Contains the AWS provider configuration and EC2 instance resource.
- `variables.tf` – Declares variables for AMI, instance type, and subnet ID.
- `terraform.tfvars` – Provides values for variables.
- `outputs.tf` – Defines output to display the public IP of the EC2 instance.

## Variables

| Name                | Description             | Example Value                     |
|---------------------|-------------------------|----------------------------------|
| `ami_value`         | AMI ID for the EC2 instance | `"ami-02d26659fd82cf299"`        |
| `instance_type_value` | Instance type (e.g., t2.micro) | `"t2.micro"`                     |
| `subnet_id_value`    | Subnet ID where instance will be launched | `"subnet-0e5a21d1479bfeac4"`     |

## Usage

1. Initialize Terraform:


Command: terraform init
Plan the deployment:

Command: terraform plan
Apply the configuration:

Command: terraform apply
Confirm by typing yes when prompted.

Output
After successful apply, Terraform will output the public IP address of the EC2 instance:


public-ip-address = "<instance-public-ip>"

Note:-
Ensure AWS credentials are configured on your machine (aws configure) or set via environment variables.

Adjust the variables in terraform.tfvars to match your AWS environment.

The project includes a .gitignore (recommended) to exclude sensitive and state files.