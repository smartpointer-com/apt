# Security

A package from this repository runs as root when apt installs it, and
wealthdb reads bank data. A problem here is taken seriously.

## Reporting a problem

Please report it in private, not in a public issue:

- For this repository: use **Report a vulnerability** under the
  **Security** tab of this repository.
- For wealthdb itself: use the same button in the
  [wealthdb repository](https://github.com/smartpointer-com/wealthdb/security).

Say what you found and how to see it.

## What counts

- An index that names a package whose checksum is not that of the
  release's file.
- A site that serves a package or an index that this repository does
  not hold.
- A way to change this repository, or what Pages serves, without the
  maintainer.
- Anything that makes apt install a package that the signed index does
  not name.
