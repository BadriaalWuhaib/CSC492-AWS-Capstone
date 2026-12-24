# CSC492 AWS Capstone – integration guide

Option 2: Automated Patch Management, Compliance & Incident Response.

The project brief (section II, point 6) requires module templates/code in a shared GitHub repository and integration into one designated Learner Lab account. Use us-east-1, the existing LabRole and LabInstanceProfile, and the team's $50 spending limit. The repository is a collection of separate templates, not an automated deployment pipeline.

## Order of deployment

1. Review the designated account and inventory existing resources. Do not duplicate instances, patch baselines, Config recorders, delivery channels, topics or rules.
2. Member 1: deploy fleet-iam.yaml with the existing suitable region-specific Amazon Linux 2023 AMI, subnet, security group, key pair and instance profile in the target account. Verify four intended nodes, Online SSM, Env labels, and PatchGroup=AL2023-Dev only on intended development nodes.
3. Member 2: if the leader already built the patch baseline and maintenance window in this account, reuse those resources rather than creating duplicates. Confirm target selector and authorized development nodes. Review the supplied template and README. For new deployments the installation task is opt-in and the default schedule is weekly, not the original test schedule. Only enable approved maintenance at the intended time.
4. Member 3: review the private AWS Config S3 bucket, recorder and existing rules, approved role and subscriptions in the designated account. Supply the required parameters and verify the topic policy, confirmed email subscription, recorder, rule evaluations and notification path. If the lab rejects an action, preserve the error and use the supported console approach; do not bypass permissions.
5. Member 4: add the monitoring module when Sultan completes it. Verify memory/disk metrics and alert delivery.
6. Check combined operational evidence and budget. Save screenshots and final working templates/scripts for the report and MyGUST submission. Confirm the live demo in the designated account.

## Changes and limitations

Member 1 tag alignment and Member 3 rule identifier, SNS publication permission and deployment order were adjusted for integration. Member 2 is the template based on genuine AWS CLI exports; identifier placeholders are for evidence only. All templates are untested in the designated account. No report, private key, credentials or account-specific scripts are included. Keep original reports and unredacted exports separately; only place files in the private team repo if sharing is authorized.
