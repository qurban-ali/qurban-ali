GitHub reported in September 2025 that the Shai-Hulud campaign distributed malicious releases through compromised npm maintainer accounts. The campaign targeted secrets and could spread across packages. GitHub removed more than 500 compromised packages in its initial response. [GitHub incident account](https://github.blog/security/supply-chain-security/our-plan-for-a-more-secure-npm-supply-chain/)

## Why the build environment matters

A dependency install runs inside an environment that may already have access to repository credentials, registry tokens or cloud permissions. The same job that compiles a frontend often has everything it needs to publish or deploy it. That convenience widens the impact of a compromised dependency.

Start your review by mapping the permissions available at install time. Look for registry tokens that can publish when the job only needs to download packages, cloud credentials present during tests, and persistent runners shared between repositories with different trust levels.

## Separate build and release permissions

- **Build and test.** Use a read-only repository token and narrowly scoped registry access. Use temporary runners where possible, and keep deployment and publishing credentials out of the job.
- **Release.** Promote reviewed artifacts from a separate job. Restrict who can trigger it and which source branches can use release credentials. For npm publishing, evaluate trusted publishing so you can replace long-lived publish tokens with short-lived credentials tied to the release workflow.
- **Dependencies.** Review lockfile changes and use a cooldown for routine updates where practical. Keep an expedited path for urgent security fixes. Monitor advisories and investigate unexpected package updates, repository changes, or credential use.

## Run a containment drill

Pick a recent build and ask which package versions it installed, which secrets it could access, and which deployments used its artifacts. Assign an owner who can pause releases, revoke credentials from a trusted environment, and rebuild affected runners. The drill is useful when the team can answer those questions from its records, even if the original runner has already been destroyed. [GitHub guidance for maintainers and consumers](https://github.blog/security/supply-chain-security/strengthening-supply-chain-security-preparing-for-the-next-malware-campaign/)
