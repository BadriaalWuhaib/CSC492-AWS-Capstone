# Person 1 – Fleet & IAM

## Overview
This component documents the EC2 fleet, IAM configuration,
instance profiles, and Systems Manager connectivity.

## EC2 Fleet
- Total instances: 4
- Instance type: t3.micro
- Operating system: Amazon Linux 2023
- Architecture: x86_64
- Region: us-east-1
- Production instances: 2
- Development instances: 2

## Storage
- Root volume size: 8 GB
- Volume type: gp3
- Device: /dev/xvda
- Original standalone encryption status: Disabled; integration template specifies encrypted root volumes.

## IAM Configuration
- Existing IAM Role: LabRole
- Existing Instance Profile: LabInstanceProfile
- SSM policy: AmazonSSMManagedInstanceCore
- Inline role policies: None

## Systems Manager
All four EC2 instances were verified as Online
in AWS Systems Manager.

## Security Groups
- Four security groups were inspected.
- Inbound rules: None
- Outbound rules: Allow all IPv4 destinations.

## Deployment Notes
- Use the existing LabInstanceProfile in the target Learner Lab.
- Do not create a replacement IAM role or instance profile.
- AMI ID, subnet, security group, and key pair must be
  verified in the target account before deployment.
- Raw exported configurations are for private evidence
  and should not be uploaded to a public repository.

## Integration changes
The template uses Env=Prod or Env=Dev as required in the brief; only the Dev nodes have PatchGroup=AL2023-Dev. EBS encryption is enabled in the deployment template; the original independently tested volumes were unencrypted. The corrected template was deployed successfully as CSC492-Fleet in the designated account. All four fleet instances were Online.
