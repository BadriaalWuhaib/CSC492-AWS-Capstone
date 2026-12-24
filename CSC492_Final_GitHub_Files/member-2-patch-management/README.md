# CSC492 Option 2 – Member 2: Automated Patch Management

**Contributor:** Badria Alwuhaib (25447)

## What is included

- `patch-management.json`: draft AWS CloudFormation template for the custom patch baseline, maintenance window, target and optional scheduled installation task.
- `source-exports-redacted/`: five JSON responses obtained directly from the individual Learner Lab via read-only AWS CLI calls. Only lab-specific IDs and role ARN were replaced with consistent placeholders; other field values are preserved. These are evidence, not deployable templates.
- The accompanying Word report is the evidence of the independently tested console implementation; keep it in a private repository because screenshots include account identifiers.

## Integration in the designated production Learner Lab

Use one agreed AWS Learner Lab account and the same Region as Member 1's fleet (us-east-1). The term "production lab" refers to the team's shared integration account, not permission to patch production-tagged nodes.

1. Confirm Member 1's Amazon Linux 2023 development EC2 instances are Online in Systems Manager and have the provided LabInstanceProfile. Apply `PatchGroup=AL2023-Dev` to intended development instances only; retain `Env=Dev`. Do not apply this group to production instances.
2. Check for an existing baseline registered to AL2023-Dev and existing maintenance windows. Do not create duplicates. Obtain the ARN of the approved LabRole in the designated account (do not copy another account's ARN).
3. In CloudFormation, create a stack using the JSON template. Enter that role ARN and an agreed future maintenance schedule in UTC. Leave RegisterInstallTask=false initially. If the Learner Lab prevents CloudFormation creation or role passing, use the documented console configuration in the Word report instead.
4. Verify that the baseline is assigned to AL2023-Dev and the maintenance window is targeting only approved development nodes. Confirm the time and that reboots are permitted.
5. After approval, update the stack with RegisterInstallTask=true and confirm the change set. Verify the registered task. Wait for the scheduled execution and inspect Run Command and Patch Manager compliance.
6. Record fresh evidence from the integrated lab. After the demo, disable the maintenance window or remove the scheduled install task (set RegisterInstallTask=false) to avoid unintended recurring patching.

## Configuration and verification

| Setting | Value |
|---|---|
| OS | Amazon Linux 2023 |
| Patch baseline | AL2023-Security-Baseline |
| Patch group tag | PatchGroup = AL2023-Dev |
| Patch approval | Security, Critical and Important; zero-day approval |
| Nonsecurity patches | Excluded |
| Compliance severity | Critical |
| Maintenance window | AL2023-Dev-Maintenance |
| Document | AWS-RunPatchBaseline |
| Operation | Install |
| Reboot option | RebootIfNeeded |

The standalone lab successfully executed the patch task and reported one compliant test instance with zero missing or failed patches and zero pending reboots. The detailed package page returned a network error; installed-package counts were not verified. The CloudFormation template is derived from the five exported AWS CLI responses. Resource names, descriptions (task description leading whitespace trimmed), approval rules, patch group, target selector, duration (1 hour), cutoff (0 hours), priority, concurrency (1), error threshold (1), and complete RunCommand parameters match the exported configuration. Empty/default patch-baseline fields are omitted. The source schedule returned by AWS is `cron(0 */30 * * * ? *)`. The template deliberately uses a weekly example UTC schedule and an opt-in install task rather than automatically repeating the 30-minute test schedule. Change the schedule only after the leader agrees on a maintenance time. CloudFormation deployment of this patch template was not performed; the existing console-configured baseline and window were reused in the integrated lab.

No credentials, key pairs, private IP addresses, account-specific IDs or instance IDs are embedded in the template. Keep the original unredacted ZIP offline as evidence. Never commit AWS credentials, session tokens or PEM files.

## AWS documentation

- [Patch baseline resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ssm-patchbaseline.html)
- [Maintenance window resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ssm-maintenancewindow.html)
- [Maintenance window target resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ssm-maintenancewindowtarget.html)
- [Maintenance window task resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ssm-maintenancewindowtask.html)

## Integrated deployment results (December 24, 2026)
The existing AL2023-Security-Baseline and AL2023-Dev-Maintenance were reused.
The 30-minute test maintenance window targeted Dev-EC2-1, Dev-EC2-2 and the
pre-existing Patch-Test-EC2. An execution at approximately 22:30 Kuwait time
completed on all three targets with zero errors. Patch Manager showed all three
as compliant. The two production instances were excluded and showed Never
reported (not assessed, not evidence of compliance). The four-instance fleet
is distinct from the additional standalone patch-test node.
After evidence collection, disable the recurring test window when it is no longer
needed; its final enabled/disabled state was not independently captured.
