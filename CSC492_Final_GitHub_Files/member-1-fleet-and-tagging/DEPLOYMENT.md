# Fleet Deployment Guide

## Requirements
- AWS Region: us-east-1
- Amazon Linux 2023 AMI (x86_64)
- EC2 instance type: t3.micro
- Existing subnet and security group
- Existing EC2 key pair
- Existing IAM Instance Profile: LabInstanceProfile
- Existing IAM Role: LabRole

## Resources Created
- 2 Production EC2 instances
- 2 Development EC2 instances
- 8 GB gp3 encrypted root volume per instance

## Deployment Parameters
Provide the following values when creating the stack:
1. AmiId
2. SubnetId
3. SecurityGroupId
4. KeyName
5. InstanceProfileName

## Deployment Steps
1. Open AWS CloudFormation.
2. Choose Create stack.
3. Upload fleet-iam.yaml.
4. Enter the required parameter values.
5. Review the stack configuration and permissions.
6. Create the stack.
7. Verify the four EC2 instances.
8. Verify Systems Manager connectivity.

## Important Notes
- This template does not create a new IAM role or instance profile.
- Verify that the target account's LabRole has the required SSM permissions.
- Verify that the selected security group and subnet are suitable.
- The template has passed cfn-lint validation.
- The integrated stack CSC492-Fleet was created successfully on December 24, 2026. All four intended fleet nodes were Online in Systems Manager.
