# Member 3 — AWS Config Compliance and Alerts

Assigned contributor: Sultan. Integrated implementation and testing: Badria.
Region: us-east-1.

## Deployment status

The full CSC492-Compliance CloudFormation stack failed to stabilize its
configuration recorder and rolled back. The successful integrated deployment
was performed through the AWS console. The YAML is retained as a reference
template, not a proven deployment path. Do not deploy it over existing Config
resources. Use the manual workflow below for reproduction.

## Verified console workflow

1. Inspect existing AWS Config settings first; do not duplicate recorders,
   delivery channels, rules, or SNS topics.
2. Create or select a private Config delivery bucket (the integration used
   csc492-config-<ACCOUNT_ID>). Keep public access blocked. Use the Config
   console's supported bucket permissions: Config's service principal can
   check the bucket ACL, list the bucket and write the account's Config
   delivery prefix, with appropriate source-account and object ACL conditions.
   Do not grant public read/write access.
3. Enable continuous AWS Config recording with the AWSServiceRoleForConfig
   service-linked role, using the approved console workflow. Record
   AWS::EC2::Instance, AWS::EC2::SecurityGroup, AWS::EC2::Volume and
   AWS::S3::Bucket. Set the delivery bucket and confirm recording is enabled.
4. Add the AWS-managed rules restricted-ssh (INCOMING_SSH_DISABLED),
   s3-bucket-public-read-prohibited (S3_BUCKET_PUBLIC_READ_PROHIBITED), and
   ec2-volume-inuse-check (EC2_VOLUME_INUSE_CHECK).
5. Create a Standard SNS topic Config-Compliance-Alerts, display name
   CSC492 Compliance. Subscribe an authorized email address and confirm from
   the recipient's inbox. Publish a manual test to verify email receipt.
6. In EventBridge create an enabled Standard rule Config-NonCompliance-to-SNS
   on the default event bus. Choose custom event pattern and paste
   event-pattern.json. The SNS target is Config-Compliance-Alerts in the same
   account, using the matched event as input.
7. Verify the SNS topic access policy grants events.amazonaws.com sns:Publish
   for this topic. The console created this service-principal permission.
   sns-eventbridge-policy-statement.json shows the statement shape only:
   replace <ACCOUNT_ID> with the actual account and preserve the existing
   topic policy. Do not overwrite unrelated statements.
8. Verify all three rules evaluate as Compliant before the test.

## Integrated test evidence

- A new empty, unattached 1 GiB gp3 EBS test volume named Compliance-Test-Volume
  was created in the authorized lab.
- AWS Config flagged the volume NON_COMPLIANT under ec2-volume-inuse-check.
- EventBridge forwarded the real compliance event to SNS; an automated email
  arrived December 24, 2026, approximately 23:47 Kuwait time.
- The specific empty test volume was manually deleted. All three rules were
  Compliant again at the final check on December 25, 2026, around 01:08 Kuwait.
- No automatic remediation was configured. The other two rules were observed
  compliant; they were not deliberately violated.
- Do not expose SSH or S3 publicly to demonstrate a failure. Only use a new
  disposable test volume in the authorized lab if repeating this test.
