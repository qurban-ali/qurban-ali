On March 31, 2026, two malicious Axios releases briefly appeared on npm. The Axios maintainers traced the incident to unauthorized access to a maintainer account. The [GitHub security advisory](https://github.com/advisories/GHSA-fw8c-xr5c-95f9) identifies versions `1.14.1` and `0.30.4` as affected. The key question for an engineering team is **where did we install those versions, and what could those environments access?** [Axios incident postmortem](https://github.com/axios/axios/issues/10636)

## Find the environments that installed the package

Review historical lockfiles, dependency inventories, CI logs and image build records. Check developer machines and test jobs as well as release pipelines. Axios can be pulled in as a transitive dependency, so searching only the top-level dependency list leaves a gap. A clean lockfile today doesn't prove that yesterday's build was clean.

Record the affected package version, install time, runner or workstation, credentials available to that environment, and any artifacts it produced. Use those records to prioritize containment and decide which builds need to be withdrawn or replaced.

## Contain and recover

1. Suspend affected jobs and isolate affected hosts. Preserve build logs and relevant endpoint evidence.
2. From a trusted machine, revoke or rotate credentials that were available to the affected environment. Review activity for those identities during and after the exposure window.
3. Rebuild runners or developer environments from trusted images. Reinstall from a reviewed lockfile that excludes the affected versions.
4. Replace artifacts produced by affected jobs and review deployments that consumed them.

Removing a dependency from the project doesn't remove changes it may already have made to a host. Follow the advisory and your incident response process when the install is confirmed.

## Make the next incident easier to contain

Use reproducible installs with reviewed lockfiles. Keep production credentials out of jobs that install application dependencies. Use separate deployment jobs with narrowly scoped, short-lived credentials and approvals where appropriate. Preserve dependency and build records long enough to answer which version ran, where, and under which identity.
