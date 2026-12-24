# CSC 492 Capstone — Member 3: Configuration & Compliance

**Student:** Sultan Mohammad (GUST ID: 0023981)  
**Course:** CSC 492: Practicum in Computer Science — Fall 2026/2027 (Module 2: AWS Academy Cloud Operations)  
**Assigned Role:** Member 3 — Configuration & Compliance  
**Target Region:** `us-east-1` (N. Virginia)  
**Due Date:** December 25, 2026 at 11:59 p.m. (MyGUST)

---

## Overview

This module implements continuous configuration auditing and automated non-compliance alerting for the team's AWS environment:

1. **AWS Config Recorder** tracks configuration changes for EC2 instances, Security Groups, EBS volumes, and S3 buckets, delivering snapshots to a dedicated S3 bucket.
2. **AWS Config Managed Rules** evaluate resources against baseline compliance policies:
   - `restricted-ssh`
   - `s3-bucket-public-read-prohibited`
   - `ec2-volume-inuse-check`
3. **Amazon EventBridge** rule (`Config-NonCompliance-to-SNS`) listens for `Config Rules Compliance Change` events where `complianceType` is `NON_COMPLIANT`.
4. **Amazon SNS** topic (`Config-Compliance-Alerts`) sends email notifications to subscribed team members.

---

## Integration notes

- Review the existing AWS Config recorder, delivery channel, managed rules and SNS resources first. Do not create duplicates or alter resources already used by unrelated workloads.
- The template expects an existing private AWS Config delivery bucket in the designated account configured to receive Config records; it does not create this bucket. Confirm bucket permissions and that the approved LabRole can be assumed by AWS Config. Learner Lab may restrict these permissions.
- Supply the target account's role ARN and a team-approved email address. Confirm the SNS subscription.
- Three rules are configured; the restricted-ssh identifier was corrected to INCOMING_SSH_DISABLED. An SNS topic policy grants the EventBridge service Publish on this topic. Rules now depend on the delivery channel.
- Verify recording, rule evaluations, event delivery and SNS notifications in the integrated lab. The original template and these edits are not deployment-tested.
- The supplied PDF report and original scripts/exports remain separate private evidence. The supplied ZIP contained the export commands, but not the actual JSON responses.
- AWS references: https://docs.aws.amazon.com/config/latest/developerguide/restricted-ssh.html ; https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-troubleshooting.html ; https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-config-configurationrecorder.html
