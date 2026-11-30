AWS reported CVE-2026-135414 in snapshot repository registration for Amazon OpenSearch Service. AWS identifies service software R20260720 or later as the fix and recommends limiting snapshot-related permissions if an update cannot be applied immediately. [AWS security bulletin](https://aws.amazon.com/security/security-bulletins/2026-201-aws/)

## Verify the service software across domains

List domains by account, region and business owner. Record the installed and available service software versions for each domain. Check service software independently of the OpenSearch engine version. Include test environments because they may have copies of production data or identities that reach shared resources.

Plan updates through your maintenance process and watch cluster health, search failures and snapshot status. Check that the new service software is active after each change and record any domain still waiting for a maintenance window.

## Limit what snapshot administrators can do

Review the identities that can register repositories or pass service roles. A dashboard-only operator typically needs different access from the service responsible for backup configuration. Give each identity the smallest useful role and remove unused grants after confirming ownership.

Compare repository configuration changes with change records and use available audit logs to investigate unexpected activity. Test a restore in an approved environment after any change to snapshot permissions, so access hardening does not quietly break recovery.
