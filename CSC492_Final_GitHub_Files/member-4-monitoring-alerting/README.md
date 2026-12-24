# Member 4 — Monitoring and Incident Alerting

Assigned contributor: Sultan. Corrected integrated configuration, deployment
and testing: Badria. Region: us-east-1.

## Files

- amazon-cloudwatch-linux.json: the CloudWatch Agent configuration applied
  through Systems Manager Parameter Store.
- alarm-settings.json and dashboard-settings.json: portable descriptions of
  the console settings used, not AWS CLI payloads or CloudFormation templates.
  Resolve live instance IDs and complete metric dimensions in the target account.

## Deployment procedure

1. Confirm the four fleet instances (Dev-EC2-1, Dev-EC2-2, Prod-EC2-1,
   Prod-EC2-2) are Online in Systems Manager with the authorized
   LabInstanceProfile. Do not select unrelated nodes or Patch-Test-EC2.
2. In Systems Manager > Parameter Store, create AmazonCloudWatch-linux:
   Standard tier, String, data type text. Paste amazon-cloudwatch-linux.json
   as Value. Leave Allowed pattern empty. If the parameter already exists,
   review it before changing it.
3. In Systems Manager > Run Command, select AWS-ConfigureAWSPackage.
   Action Install; package name AmazonCloudWatchAgent; use the default/latest
   package version. Select the four fleet nodes manually. Leave optional
   command-output destinations unset unless needed. Execute and check each
   invocation completed successfully.
4. Run AmazonCloudWatch-ManageAgent with action configure, mode ec2,
   configuration source ssm, location AmazonCloudWatch-linux, restart yes.
   Select the same four fleet nodes. Confirm Success on all four.
5. In CloudWatch classic metrics, browse CWAgent. Select the four published
   mem_used_percent metrics (InstanceId dimension) and graph Average at one
   minute. Select the root filesystem disk_used_percent metric for each
   instance, preserving its full published dimension set. Confirm recent data.
6. Create dashboard CSC492-Fleet-Monitoring. Add two line graphs with the
   titles and settings in dashboard-settings.json. Save.
7. In Log management, open /csc492/ec2/ssm. Verify four instance-specific
   streams and actual log messages. Retention: 7 days.
8. Create Standard SNS topic csc492-incident-alerts (display name CSC492
   Monitoring). Subscribe an authorized email address and confirm it.
9. In CloudWatch create the two metric alarms in alarm-settings.json.
   Choose the published metric of Dev-EC2-1, use Average, one-minute period,
   static >= threshold, 1 of 1 datapoints, missing data treated as missing.
   Configure alarm-state notification to csc492-incident-alerts. Do not create
   EC2 actions. Verify both alarms reach OK.

## Integrated test results

Both Run Command operations succeeded on all four fleet nodes, with zero
errors. All four published memory and disk metrics. Four SSM log streams
were created with real log events verified in Dev-EC2-1's stream, including
patch processing. The dashboard displayed both metrics across the fleet.

For a controlled notification test, the memory alarm threshold was briefly
lowered from 80% to 10%. Real usage of 18.65% triggered OK -> ALARM and the
SNS email arrived December 25, 2026, around 01:00 Kuwait time. The threshold
was restored to 80% and the alarm returned to OK.

The disk threshold was then briefly lowered from 85% to 10%. Real usage of
24.65% triggered OK -> ALARM and the SNS email arrived around 01:05 Kuwait
time. The operator reported restoring the threshold to 85%.

No load generator, disk filling, or instance disruption was used.
These tests verify the live metric-to-alarm-to-SNS delivery path; they do
not demonstrate actual 80% memory or 85% disk consumption.

## Scope and limitations

- The four instances are monitored by the dashboard and SSM log collection.
  The two demonstrated alarms are on Dev-EC2-1 only, not all four instances.
- The integrated Amazon Linux 2023 configuration collects SSM agent logs.
  Separate OS system logs (such as /var/log/messages) were not configured;
  do not claim broader operating system log collection.
- The original unrelated SNS notification-count alarm was not used as
  evidence of instance health. The replacement alarms track EC2 resource
  utilization through CWAgent custom metrics.
- Avoid committing email addresses, subscription confirmation/unsubscribe
  links, credentials or account-specific IDs.
