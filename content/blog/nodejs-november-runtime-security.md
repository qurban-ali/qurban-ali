The Node.js project announced security releases on November 11, 2026. Its advisory covers several runtime components, including HTTP/2. Exposure varies by release line and by the features the application uses. Start with the official impact table. [Node.js security releases](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases/)

## Build a real runtime inventory

Collect running versions from containers, virtual machines, CI images and background workers. A runtime declared in the repository can differ from the version in a deployed image or inherited base layer. Prioritize externally reachable applications and others that use features identified in the advisory.

Make the owner, running version, fixed version and rollout status visible in the same tracking record. Include services that build or deploy from long-lived branches.

## Verify the rollout

Rebuild images from an updated base, run normal application and HTTP/2 checks where relevant, and deploy to a small slice before replacing the rest. Watch process restarts, response failures and latency against the service's baseline. Keep a rollback path that uses a known-good patched image when available.

Close the issue only after checking both the live version and the templates that produce future deployments. Review autoscaling and scheduled-job definitions too. Otherwise, a later scale-up might reintroduce the image you just replaced.
