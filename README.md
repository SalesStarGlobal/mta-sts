# MTA-STS policy for salesstar.com

Served by GitHub Pages at https://mta-sts.salesstar.com/.well-known/mta-sts.txt

## DNS (Network Solutions)

| Type  | Host       | Value                              |
|-------|------------|------------------------------------|
| CNAME | `mta-sts`  | `<org>.github.io`                  |
| TXT   | `_mta-sts` | `v=STSv1; id=20261218000000`       |

TLS-RPT (`_smtp._tls`) is already configured and reports to CanIPhish.

## Changing the policy

1. Edit `.well-known/mta-sts.txt` and push.
2. Update the `id=` in the `_mta-sts` TXT record (e.g. to the current timestamp) so senders refetch.

The MX lines must match the domain's MX records exactly. Moving to `mode: enforce`
with a wrong MX list will cause mail to bounce.

## Rollout

- Now: `mode: testing`, `max_age: 86400`
- After 2–4 weeks of clean TLS-RPT reports: `mode: enforce`, `max_age: 604800`
