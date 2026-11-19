# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability, please report it privately via GitHub Security Advisories instead of using the public issue tracker:

https://github.com/filegator/filegator/security/advisories


## PHP runtime and dependency updates

This fork runs Apache with PHP 8.3. Use PHP **8.3.36 or a newer 8.3
security release**. PHP 8.1 and 8.2 are no longer supported by this fork.
The Docker build checks the actual interpreter version and refuses older base
images. Keep pulling current base images rather than reusing cached layers.

PHP 8.3.36 fixes CVE-2026-109618 and CVE-2026-109619. Application changes or
Cloudflare Access alone do not fix these interpreter vulnerabilities: request
parsing can happen before application authentication.

The image also disables `session.upload_progress.enabled` before request parsing
as recommended for CVE-2026-115560. FileGator uses Resumable.js upload progress.
For installations outside Docker, apply `docker/php-security.ini` to the web
server's PHP configuration and restart all PHP workers.

After backing up the persistent `private` and `repository` volumes, rebuild and
recreate your deployment (these commands retain the volumes):

```sh
docker compose build --pull --no-cache filegator
docker compose up -d --force-recreate filegator
docker compose exec filegator php -v
docker compose exec filegator php -r 'var_export(ini_get("session.upload_progress.enabled"));'
```

Confirm PHP is at least 8.3.36 and session upload progress is disabled. For
non-Docker installations verify the web server interpreter as well as the CLI.
Pushing this repository does not replace already-running containers.

### Flysystem security backport

FileGator uses the Flysystem 1 API. CVE-2026-102601 is fixed upstream only in
Flysystem 3.35.3+. We backport the upstream malformed-UTF-8 rejection to 1.1.10
using `patches/flysystem-reject-malformed-utf8.patch` and Composer Patches.
`patches.lock.json` records the patch checksum; a failed patch aborts installation.
Do not install with `--no-plugins`. The specific Composer audit exception is for
this backported advisory only; regression tests cover malformed UTF-8, control
characters, and valid Unicode filenames. Remove the patch and exception when
migrating to a fixed Flysystem release.

### Advisory status on 19 November 2026

The available PHP 8.3 image was verified as 8.3.36. PHP has announced another
critical security release for **19 November, 14:00–14:30 UTC (22:00–22:30 Hong
Kong time)**. Fixed version numbers and technical details had not yet been
published when this change was prepared. Recheck the PHP announcement, rebuild
with `--pull --no-cache`, and restart after the new 8.3 image becomes available.
This change does not claim to fix that unreleased advisory.

References:
- https://www.php.net/archive/2026.php
- https://github.com/filegator/filegator/security/advisories/GHSA-c2f4-g7pq-3p3f
- https://github.com/thephpleague/flysystem/security/advisories/GHSA-cxf4-7mrp-vvpr
