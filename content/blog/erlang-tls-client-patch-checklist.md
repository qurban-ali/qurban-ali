Erlang/OTP disclosed CVE-2026-124286, a TLS 1.2 server authentication flaw affecting clients that use the OTP SSL implementation. The maintainers list patched OTP and SSL releases and identify TLS 1.3 as unaffected. Review the table for the runtime branch you actually deploy. [Erlang/OTP advisory](https://github.com/erlang/otp/security/advisories/GHSA-7mff-v332-665j) · [The Hacker News coverage](https://thehackernews.com/2026/11/critical-erlangotp-tls-flaw-could-let.html)

## Find the outbound clients

Inventory Erlang and Elixir workloads with outbound TLS dependencies, including background workers, vendor-supplied releases and container images. A package update on the host may leave an older runtime embedded in an application release. Check what the workload actually runs and which TLS versions its dependencies require.

## Roll out a patched build

1. Choose the patched release for your support line and rebuild the affected images or releases.
2. Test expected outbound connections against approved endpoints in staging. Check TLS negotiation, error rates and application behavior after the upgrade.
3. Roll out in stages and verify the runtime version in the running workloads. Include scheduled workers that restart infrequently.
4. If an immediate upgrade is blocked, evaluate the vendor's TLS 1.3-only mitigation against peer compatibility and set a date to remove the exception.

Where there is evidence of suspicious outbound traffic during the exposure window, preserve relevant logs and work with incident response to determine which sessions or credentials need review.
