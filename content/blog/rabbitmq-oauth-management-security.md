The RabbitMQ maintainers disclosed a critical issue in deployments that use the management plugin's OAuth2 login with a configured client secret. Affected configurations could allow unauthorized access with privileges determined by the identity provider. The advisory lists fixed releases 4.4.1 and 4.3.8 among its supported branches. Check its version table for your exact build. [RabbitMQ advisory](https://github.com/rabbitmq/rabbitmq-server/security/advisories/GHSA-cfvg-5q96-8mhm) · [The Hacker News coverage](https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html)

## Check version, configuration and reachability

List each broker cluster, its version, and who can reach the management interface. Check bastion routes, ingress rules and load balancers as well as public DNS. A broker can be private at the network level while its administration interface is reachable through a shared proxy. Confirm which OAuth clients are dedicated to administration and which are shared with application traffic.

## Upgrade and review administrative changes

- Plan a supported upgrade for each affected cluster. Confirm cluster and client compatibility, then check queue health and the expected sign-in flow after rollout.
- Restrict management access to authorized operators through private ingress or an authenticated access layer. Keep application connectivity separate.
- Compare user, permission and policy changes against approved work. Preserve management and identity-provider logs if anything looks unexpected.
- If investigation indicates credential exposure, revoke affected grants and rotate secrets with the identity team. Verify that the old credentials no longer work.

Record the running version and access policy for each environment. A merged infrastructure change is only useful once the live broker has picked it up.
