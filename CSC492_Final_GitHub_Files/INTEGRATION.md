# CSC492 AWS Capstone — Option 2

Automated Patch Management, Compliance & Incident Response
Region: us-east-1. One designated AWS Academy Learner Lab integration account.

## Repository structure

| Module | Deployment artifact | Integrated result |
|---|---|---|
| Member 1 — Fleet & tagging | fleet-iam.yaml | CSC492-Fleet stack succeeded; 4 fleet nodes Online |
| Member 2 — Patch management | patch-management.json, redacted source exports | Existing console resources reused; 3 Dev/test nodes compliant |
| Member 3 — Compliance | Reference YAML, event-pattern.json, SNS policy statement, README | Stack rolled back; manual Config/EventBridge/SNS deployment verified |
| Member 4 — Monitoring | Agent JSON, alarm/dashboard settings, README | Agent on 4 fleet nodes; metrics, SSM logs, dashboard and 2 tested alarms |

## Reproduction order

1. Follow member-1-fleet-and-tagging/DEPLOYMENT.md. For new deployments
   use the target account's suitable AL2023 AMI, subnet, security group, key
   pair and LabInstanceProfile. Verify two Prod and two Dev t3.micro nodes.
2. Follow member-2-patch-management/README.md. Reuse existing baseline and
   maintenance window rather than duplicating them. Only the intended Dev
   nodes and authorized existing test node have PatchGroup=AL2023-Dev.
   For new deployments the template uses a weekly example schedule and
   opt-in installation; the integrated console test used the existing
   30-minute schedule. Do not patch Prod nodes.
3. Follow member-3-config-compliance/README.md. Configure AWS Config with the
   approved service-linked role and private delivery bucket, then create
   three managed rules and the EventBridge/SNS alert workflow. The YAML is
   a reference only; its integrated stack failed and rolled back.
4. Follow member-4-monitoring-alerting/README.md. Store the agent JSON in
   Parameter Store, install and configure on exactly four fleet nodes,
   verify metrics/logs, create dashboard and metric alarms.
5. Collect verification evidence for the report and demo. Do not store
   AWS credentials, personal email addresses or subscription links in Git.

## Final integrated results (Dec 24–25, 2026; Kuwait time)

| Test | Observed result |
|---|---|
| Fleet deployment | Four intended instances Online; additional standalone Patch-Test-EC2 also Online |
| Scheduled development patching | Three targets completed, zero errors; three compliant, Prod not evaluated |
| AWS Config | Three managed rules compliant before test |
| Compliance alert | Empty unattached EBS volume detected as noncompliant; real SNS email received |
| Compliance recovery | Test volume deleted manually; three managed rules compliant again |
| Agent install and configure | Both commands successful on all four fleet nodes |
| Memory/disk monitoring | Four-node metric graphs displayed on CSC492-Fleet-Monitoring |
| Logs | Four SSM streams and actual log messages verified |
| Memory incident | Temporary 10% threshold; 18.65% actual; email delivered; restored to 80% and OK |
| Disk incident | Temporary 10% threshold; 24.65% actual; email delivered; operator reported restoring to 85% |
| Budget | Learner Lab displayed $0 used out of $50 at the final check; reporting can lag |

## Boundaries and operational notes

Two alarms cover Dev-EC2-1 only; logs are SSM agent logs only. Config
remediation was manual. No end-to-end automated deployment pipeline is
claimed. The fleet template was deployed; the patch template is an
export-derived reference, and the failed Config stack was replaced by
manual console deployment. Monitoring settings are documented for repeatable
console configuration. JSON files are checked for syntax, not redeployed
against AWS as part of packaging.

The operator was advised to End Lab after evidence collection, not Reset.
When finished with the demo, review the recurring maintenance schedule and
disable it if no longer needed. Stopped instances and retained resources
may still incur costs. Keep the original screenshots in private report
evidence and redact sensitive links/account data before sharing.

## Contributions

Aseel: fleet module. Badria: patch management and designated-account
integration, including corrections and testing of compliance and monitoring.
Sultan: original compliance and monitoring module materials. The final
report should identify the actual contributions and changes accurately.
