# XiriBSD website

Static scaffolding for `https://xiribsd.org`, hosted by Apache on
`kimcarsons`. Serve only `public/`; it needs no build tools, JavaScript,
database or third-party assets. The Downloads section links to the development
ISO and its SHA-256 checksum file on Google Drive, supplied by the owner on 2026-12-17:

- [xiribsd-11.99.11-08-2026-12-17.iso](https://drive.google.com/file/d/1vTj2p3dO9X3OdHpjpTs49D5gYw6aU4hn/view?usp=drive_link)
- [xiribsd-11.99.11-08-2026-12-17.iso.sha256](https://drive.google.com/file/d/1XHwGdqwy7SAs9kNeoEziDsklH-GRnIJK/view?usp=drive_link)

Release images are distributed externally and are not stored on `kimcarsons`.

The homepage and installation guide carry the owner's IRIX disclaimer: the
project does not share, distribute or host proprietary IRIX code or any other
part of IRIX. Its work provides an IRIX compatibility layer for NetBSD; users
supply their own installed donor image or original SGI installation CDs for
original executables, libraries, fonts and artwork. Downloads links to the full disclaimer.

The project description and platform summary come from Xiri's
[README](https://github.com/salvogendut/xiri/blob/5ed2e28fab91b6232de561e0cad8e101ddf5eeba/README.md)
and [architecture guide](https://github.com/salvogendut/xiri/blob/5ed2e28fab91b6232de561e0cad8e101ddf5eeba/docs/ARCHITECTURE.md),
reviewed on 2026-11-27. The page distinguishes emulation results from
physical-hardware qualification and future distribution releases.
`public/assets/xiri-logo.png` is an unchanged copy of `../xiri/xiri-logo.png`.
The CSS takes its teal casing, charcoal recesses, warm gray controls and
beveled borders from the SGI Octane's industrial design. The layout remains
responsive and uses local system fonts. No workstation photographs are
bundled; the visual reference is the
[Octane front view](https://bukosek.si/hardware/collection/sgi-octane.html).

The Screenshots section shows the supplied Indy R4400 emulation captures,
from startup to the IRIX desktop. Its four PNGs in `public/assets/screenshots/`
are unchanged copies of the screenshots taken on 2026-11-27 at 07:55:47,
07:55:58, 07:56:27, and 07:57:54, in that order. The gallery uses two columns on larger screens and one on phones, and
links each image to its full-size original.

## Development repositories

`public/repositories.html` explains the roles of Xiri, NetBSD-xiri, IRIS,
Prismatic, and this XiriBSD repository. The GitHub navigation tab on every
page opens this directory; the homepage's Follow development button and
the existing pages' source links also point there. The new page retains a
direct Website source link to this repository.

Descriptions and links were checked on 2026-12-18 against the sibling
repositories' origin URLs, Xiri's `README.md` and `docs/FORKS.md`, the IRIS
and Prismatic READMEs, and GitHub repository metadata. NetBSD-xiri and IRIS
have explicit links to their `xiri` integration branches, since their
default branches are `trunk` and `main`. The page uses the existing theme
and responsive table styles without new assets or scripts.

## Installation howto

`public/installation.html` covers the standard native XiriBSD install followed
by `xiriprep` on the target. The homepage links it from the navigation,
project description and footer. It covers a fresh Indy in Prismatic or standalone IRIS, the
tools CD and rollback for an earlier native or xiriprep install, all five donor
profiles, CHD and raw donor imports, original-CD imports for 6.5.22f and
6.5.30f, the FFS carrier for the 5.3 GiB SuperIRIX CHD, Software Manager,
account and session behavior, storage requirements and workstation build
commands. Native installation needs no IRIX media; original IRIX executables,
libraries, fonts and desktop artwork are imported afterward.

Adapted on 2026-11-27 from the current `../xiri` working tree:

- `docs/INSTALL-INDY-PRISMATIC.md`
- `docs/XIRIPREP.md`
- `docs/XIRI-INSTALLATION.md`
- `docs/results/2026-11-27-xiriprep-desktop.md` for qualification scope
- `docs/results/2026-11-27-owner-donors.md` for additional donors, optional
  software checks and tools update/rollback coverage
- `docs/IRIX-RESOURCES.md` for SuperIRIX provenance

The sources match Xiri commit
[`5ed2e28`](https://github.com/salvogendut/xiri/commit/5ed2e28fab91b6232de561e0cad8e101ddf5eeba).
Links on the page point to the source repository's `main` branch. When refreshing the page, recheck the
media filenames, SCSI IDs, command examples and qualified donor releases
against those guides. Only media with an explicitly supplied release URL or
magnet URI should be linked in Downloads; other development filenames do not
imply that those images are available publicly.

Media references, build syntax, tools-CD names and account behavior were
refreshed on 2026-11-28 against Xiri
[`faac098`](https://github.com/salvogendut/xiri/commit/faac098404d02e143532736f916cf0baaa7fd2a0),
including `docs/results/2026-11-28-indy-installer.md`. The November 27 source
lock remains documented explicitly as a historical installer recipe.

Revision 04 download references, standalone hostname guidance and the short
homepage release summary were refreshed on 2026-12-05 from Xiri commit
[`4c8f603`](https://github.com/salvogendut/xiri/commit/4c8f60370da94ad7fccc506395a2c135c4cdd05b),
using `docs/results/2026-12-05-indy-installer.md`,
`docs/results/2026-12-04-indy-recorder.md`,
`docs/results/2026-12-05-indy-mic-dumpster.md`, and
`docs/INSTALL-INDY-PRISMATIC.md`. These were read from the recorded
`topic/indy-installer-04` revision because the sibling checkout was on an
earlier branch. That summary scoped camera and movie results to the 6.5.22f
Indy donor and noted the playback-clock mismatch.

Revision 05 download references and the homepage summary were refreshed on
2026-12-16 from Xiri commit
[`6802b28`](https://github.com/salvogendut/xiri/commit/6802b285b0360c3b9566e4ff387386b4616337a7)
on `topic/indy-iso-rev05`, using `README.md`,
`docs/results/2026-12-16-indy-installer.md`,
`docs/INSTALL-INDY-PRISMATIC.md`, and `docs/XIRI-INSTALLATION.md`.
That release summary pinned the documentation revision and covered
experimental 3D acceleration on emulated 24-bit Newport, Open Inventor/Maze
checks with separately supplied SGI software, and reading original EFS
Applications CDs. It identified the three tested donors and the RGB444
display precision without claiming physical-hardware support.

That update added the persistent renderer selector, stopping xdm before
changing modes, and the standard renderer's swap-space limits. These remain
documented. Updating the importer alone does not update the graphics stack.

Revision 08 download links, the changelog and installation guidance were
refreshed on 2026-12-17 from Xiri main at
[`7c49015`](https://github.com/salvogendut/xiri/commit/7c49015b982005a261248d2c85998c46f6db9013),
using `README.md`, `docs/results/2026-12-17-indy-installer-08.md`,
`docs/INSTALL-INDY-PRISMATIC.md`, `docs/XIRIPREP.md`,
`docs/XIRI-INSTALLATION.md`, and `lab/irix-cds/README.md`.
The new source links pin that commit. The homepage summarizes the cumulative
changes since revision 05: original-CD import, SGI Software Manager,
account permission defaults, SGI Clock fonts and the required first reboot.
The guide includes disc order and live tray changes, the revision 07 tools
upgrade, `--software-cds` for supported donor desktops, and the revision 08
offline composition recipe. It distinguishes that recipe from a baseline
source build. CD imports and Software Manager cover 6.5.22f and 6.5.30f;
the independent 6.5.22m donor remains a separate desktop-only check.

The standalone IRIS route was added from `../iris` at commit
[`727f877`](https://github.com/salvogendut/iris/commit/727f877098ebf4002689c466668992f1c1092100),
on its `xiri` integration branch, using `README.md`, `HELP.md`, `FEATURES.md`,
`STORAGE.md`, `debug.md`, and the sample `iris.toml`. It uses the current
`[[devices]]` schema, an independent NVRAM file, a directly writable raw disk,
and CD-ROM ID 6 to share the guest instructions with Prismatic. Build commands
identify the integration branch explicitly; upstream releases are not claimed
to have the same NetBSD fixes. Recheck these settings and monitor commands when
updating IRIS. The homepage’s collaboration section describes the project as a
one man band and preserves the owner’s requested obfuscated contact wording.

## Preview

From the repository root:

```sh
python3 -m http.server 8080 --bind 127.0.0.1 --directory website/public
```

Open `http://127.0.0.1:8080/`. The page also works when opened directly from
`public/index.html` because its asset references are relative.

## Install on kimcarsons

The site was deployed on 2026-11-27 to Rocky Linux 9.9. It uses its own
`/etc/httpd/conf.d/xiribsd.org.conf` and `/var/www/xiribsd.org/public`;
existing virtual hosts and the default host remain unchanged. HTTPS is
normally public; HTTP is opened only temporarily for certificate validation.

Deployment validation confirmed that the public HTTPS page matches the
repository, the existing Apache configurations are unchanged, and the
scheduled Snap Certbot installation can complete a simulated renewal.
The renewal hooks opened and closed HTTP successfully; both runtime and
permanent firewall checks showed HTTP disabled afterward.

The server uses a Red Hat-style installation: `/usr/sbin/httpd`,
`/usr/sbin/apachectl`, `/etc/httpd/conf.d`, and `/usr/local/bin/certbot`.
Its service is managed by systemd as `httpd`. The bootstrap instructions
below are for a new installation. For the deployed site, use **Later
updates** instead. `apache/xiribsd.org.conf` is the initial HTTP template;
`apache/xiribsd.org-https.conf` replaces it once the certificate exists.
Enable only one, under the production filename `xiribsd.org.conf`.

First inspect the loaded virtual hosts from your workstation:

```sh
ssh kimcarsons '/usr/sbin/httpd -S'
```

If `xiribsd.org` already appears, inspect that configuration and update its
document root instead of installing a duplicate. Keep any existing TLS
configuration. The following installation block is for a new virtual host.

From this checkout, create the document root and upload the public files:

```sh
ssh kimcarsons 'install -d -m 0755 /var/www/xiribsd.org/public'
rsync -rt --chown=root:root --chmod=D755,F644 website/public/ kimcarsons:/var/www/xiribsd.org/public/
scp website/apache/xiribsd.org.conf kimcarsons:/tmp/xiribsd.org.conf
```

No `--delete` is used: page updates preserve existing server files.
Do not upload repository metadata, deployment configuration or documentation
into the document root. The SSH profile selects the user and port.
The files are owned by `root:root`, with directories `0755` and files
`0644`. Apache runs as `apache` and can read the content without being
able to modify it. SELinux labels are `httpd_sys_content_t`; apply them
with `restorecon`, preserving the host's existing SELinux mode.

From the same checkout, install and enable the virtual host. Apache loads
files in `conf.d` directly; there is no separate site-enable command.

```sh
ssh kimcarsons 'sh -s' <<'REMOTE'
set -eu
site_conf=/etc/httpd/conf.d/xiribsd.org.conf
test ! -e "$site_conf"
test ! -L "$site_conf"
/usr/sbin/httpd -t
if command -v restorecon >/dev/null 2>&1; then
    restorecon -RF /var/www/xiribsd.org
fi
install -m 0644 /tmp/xiribsd.org.conf "$site_conf"
if command -v restorecon >/dev/null 2>&1; then
    restorecon "$site_conf"
fi
if ! /usr/sbin/httpd -t; then
    rm -f "$site_conf"
    exit 1
fi
if ! systemctl reload httpd; then
    rm -f "$site_conf"
    /usr/sbin/httpd -t
    systemctl reload httpd
    exit 1
fi
REMOTE
```

The block stops if the target configuration already exists or Apache's
existing configuration is invalid. It applies the standard SELinux file
contexts when `restorecon` is installed. A failed syntax check removes only
the newly added configuration; a failed reload also attempts to reload the
previous configuration. It leaves the uploaded public files in place.

## DNS and HTTPS

DNS is managed separately by the site owner. Check the public A and AAAA
records against the addresses serving `kimcarsons`; any published IPv6
address must reach the same virtual host. The scaffold only claims
`xiribsd.org`. Add `www` only if its DNS and certificate are configured too.

Check the HTTP host locally on the server before relying on public DNS:

```sh
ssh kimcarsons
curl --fail -H 'Host: xiribsd.org' http://127.0.0.1/
curl --fail -I -H 'Host: xiribsd.org' http://127.0.0.1/assets/xiri-logo.png
```

Use Certbot's webroot authenticator and a separate certificate named
`xiribsd.org`. This avoids having the Apache plugin rewrite existing
virtual hosts. Use the server's existing ACME account and renewal timer.
The shared TLS options at `/etc/letsencrypt/options-ssl-apache.conf` already
exist on this host; the HTTPS template includes them without modifying them.

Upload the HTTPS template and renewal helpers from the checkout:

```sh
scp website/apache/xiribsd.org-https.conf kimcarsons:/tmp/
scp website/scripts/certbot-http-open.sh website/scripts/certbot-http-close.sh kimcarsons:/tmp/
```

On the server, install the root-owned helpers:

```sh
install -o root -g root -m 0755 /tmp/certbot-http-open.sh /usr/local/sbin/xiribsd-certbot-http-open
install -o root -g root -m 0755 /tmp/certbot-http-close.sh /usr/local/sbin/xiribsd-certbot-http-close
restorecon /usr/local/sbin/xiribsd-certbot-http-open /usr/local/sbin/xiribsd-certbot-http-close

/usr/local/bin/certbot certonly --webroot \
  --webroot-path /var/www/xiribsd.org/public \
  --cert-name xiribsd.org -d xiribsd.org --non-interactive \
  --pre-hook /usr/local/sbin/xiribsd-certbot-http-open \
  --post-hook /usr/local/sbin/xiribsd-certbot-http-close \
  --deploy-hook '/usr/sbin/httpd -t && /usr/bin/systemctl reload httpd'
```

The pre-hook opens the `http` service in firewalld's `public` zone with
`--timeout=600`. The post-hook closes it once renewal finishes, including
after a failed attempt. A marker in `/run` records whether the hook opened
the port. Pre-existing HTTP access is preserved. No permanent firewall
rule is added, and the timeout closes the port if Certbot is interrupted.
These hooks are specific to the `xiribsd.org` certificate.

After certificate issuance, replace only XiriBSD's configuration on the server:

```sh
(
set -eu
site_conf=/etc/httpd/conf.d/xiribsd.org.conf
site_backup=$(mktemp /var/tmp/xiribsd-http.XXXXXX)
cp -p "$site_conf" "$site_backup"
install -o root -g root -m 0644 /tmp/xiribsd.org-https.conf "$site_conf"
restorecon "$site_conf"
if /usr/sbin/httpd -t && systemctl reload httpd; then
    rm -f "$site_backup"
else
    install -o root -g root -m 0644 "$site_backup" "$site_conf"
    restorecon "$site_conf"
    /usr/sbin/httpd -t
    systemctl reload httpd
    exit 1
fi
)
```

The HTTP host serves ACME challenges directly and redirects other requests
to HTTPS while port 80 is open. Outside renewal windows, use the explicit
`https://xiribsd.org/` URL: the firewall blocks HTTP, including redirects.

Validate content and renewal:

```sh
curl --fail -I https://xiribsd.org/
curl --fail -I https://xiribsd.org/assets/xiri-logo.png
/usr/bin/snap run certbot renew --cert-name xiribsd.org --dry-run \
  --run-deploy-hooks --no-random-sleep-on-renew
firewall-cmd --zone=public --query-service=http
firewall-cmd --permanent --zone=public --query-service=http
```

The manual test skips Certbot's random scheduling delay; regular scheduled
renewals retain it. With HTTP initially closed, both final firewall checks should print `no`
(exit status 1). This uses the same Snap installation as the existing
`snap.certbot.renew.timer`, which handles scheduling. The local
`/usr/local/bin/certbot` points to `/opt/certbot/bin/certbot`; both installations
read `/etc/letsencrypt`. Do not add a duplicate cron job. The deploy hook checks Apache's syntax
and reloads it after a successful certificate renewal.

For an already-issued certificate, save hook settings with a staging test:

```sh
/usr/local/bin/certbot reconfigure --cert-name xiribsd.org \
  --pre-hook /usr/local/sbin/xiribsd-certbot-http-open \
  --post-hook /usr/local/sbin/xiribsd-certbot-http-close \
  --deploy-hook '/usr/sbin/httpd -t && /usr/bin/systemctl reload httpd' \
  --non-interactive
```

See the [Certbot renewal documentation](https://eff-certbot.readthedocs.io/en/stable/using.html#renewing-certificates).

## Later updates

Publish content updates from the checkout:

```sh
rsync -rt --chown=root:root --chmod=D755,F644 website/public/ kimcarsons:/var/www/xiribsd.org/public/
ssh kimcarsons 'restorecon -RF /var/www/xiribsd.org'
```

No Apache reload is needed for static content. Keep the production HTTPS
configuration and renewal hooks in place. Release ISO/CHD images are hosted
externally. Publish supplied download URLs or magnet URIs in Downloads and
add checksums when available. Do not upload release images to `kimcarsons`
or commit them to this source repository. The current ISO and SHA-256 checksum
use the Google Drive links above; the previous magnet link remains removed.
