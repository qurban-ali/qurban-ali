In August 2025, attackers used compromised OAuth credentials associated with the Salesloft Drift integration to access Salesforce data. Cloudflare reported that data was taken from its Salesforce tenant and that it rotated 104 Cloudflare platform API tokens identified during its investigation. [Cloudflare incident report](https://blog.cloudflare.com/response-to-salesloft-drift-incident/)

## Understand what an integration can reach

OAuth lets an application act with delegated access. For a connected chatbot or sales tool, that access can include CRM records and support case text. Review both the OAuth scopes and the permissions of the identity behind the integration. Together they determine what the application can read or change.

Include free-text fields in that review. If support tickets may contain credentials pasted by customers or staff, a CRM data exposure can have consequences beyond the CRM. Provide a separate, approved way to share sensitive material and define how support handles secrets found in tickets.

## Detect unusual access

Baseline normal activity per integration. Useful signals include record reads far beyond the usual volume, access to object types the application rarely uses, and activity that continues after the integration is disabled. Make sure audit logs identify the application or service account and are retained long enough to investigate a vendor notification.

## Prepare to disconnect safely

1. Keep an inventory of connected apps, business owners, permissions and dependent workflows.
2. If a vendor reports exposure, preserve relevant logs and revoke affected grants and tokens. Confirm the integration can no longer access the tenant.
3. Review which records were accessed. Rotate any credentials that investigation identifies as exposed, and coordinate notifications through the incident response process.
4. Reconnect after the provider confirms remediation and your team has reviewed permissions. Give the integration access only to the records and actions needed for its job.

A practical review starts with one integration. Ask its owner which data it needs, how unusual access would be detected, and who can revoke access during an incident.
