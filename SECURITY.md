# Security policy

This is the default security policy for every Loomux repository that has
none of its own. It covers the Loomux project:
[`loomux/server`](https://github.com/loomux/server) (`loomuxd`, its bundled
plugins and its container images), [`loomux/web`](https://github.com/loomux/web)
(the browser client) and [`loomux/tui`](https://github.com/loomux/tui) (the
terminal client). loomux/server has its own, more detailed
[`SECURITY.md`](https://github.com/loomux/server/blob/main/SECURITY.md), with
the full list of what is in and out of scope. It is not about the commercial
product at loomux.dev, which is unrelated to this project.

How Loomux is meant to be deployed, and what it trusts, is in the server
README's [Security section](https://github.com/loomux/server#security). Read
it first: some things that look like vulnerabilities are the documented
model of a single-user v1.

## Supported versions

Loomux is pre-1.0. Only the **newest release** of each repository gets
security fixes, or `main` for a repository that hasn't made a release yet.
A fix lands on `main` and ships in the next release; there
are no backports to older versions, so upgrade to get it.

| Repository | Supported |
|---|---|
| loomux/server | the newest `0.x` release |
| loomux/web | the newest release; each server release pins the web release it serves, so upgrading the server upgrades it |
| loomux/tui | `main` until its first release, then the newest release |
| Any older release | no: upgrade |

## Reporting a vulnerability

**Please don't open a public issue, pull request or discussion for a
vulnerability.** Report it privately through GitHub's private vulnerability
reporting, in the repository it belongs to (its **Security** tab, then
**Report a vulnerability**):

- server, plugins, images: <https://github.com/loomux/server/security/advisories/new>
- web client: <https://github.com/loomux/web/security/advisories/new>
- terminal client: <https://github.com/loomux/tui/security/advisories/new>

Not sure which? Use the server's. Include, as far as you can:

- the versions: the server's (`GET /api/v1/version`, or the image tag and
  digest) and the client's (`loomux version` for the terminal client);
- how it was deployed (Docker, Compose, Kubernetes, which plugins);
- the steps to reproduce, and what an attacker gains;
- whether the attacker needs a login, a session token, access to a target,
  or nothing.

Test only against an instance you run yourself. Never against someone
else's.

## What to expect

Loomux is maintained by one person, so these are targets, not guarantees:

- an acknowledgement within **7 days**;
- an assessment (confirmed or not, and how severe) within **14 days**;
- for a confirmed high or critical issue, a fixed release within **30 days**,
  sooner when it's simple.

The fix is released first. A GitHub security advisory follows (with a CVE
when it warrants one), and it credits you unless you'd rather not be named.
Please keep the details private until that advisory is published. If a fix
will take longer, you'll hear why and when.

## Scope

In a client, for example: cross-site scripting, request forgery, or a header
or CSP weakness in the web client; a session token stored or sent where
someone other than its user can read it; a client acting on a server's
answer beyond what you asked it to do. For the server and the release
pipeline, and for what is out of scope (anything that needs a valid login or
session token, findings that need root on a host first, and more), see
[loomux/server's policy](https://github.com/loomux/server/blob/main/SECURITY.md#scope).
