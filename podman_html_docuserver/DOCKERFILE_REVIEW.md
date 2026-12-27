# Dockerfile review notes

Reviewed: 2026-12-23. Updated: 2026-12-27. Line numbers refer to the current [Dockerfile](Dockerfile).

The image builds and Apache serves pages over HTTPS. The current image, `my-notes-web:01`, was rebuilt on 2026-12-27 and includes every fix marked Done. It contains no keys: the certificate and key are mounted when the container starts. They are still a dummy pair, so the site isn't ready for real use yet.

**Config change on 2026-12-27:** the site's settings moved from `httpd-localhost.conf` into [httpd-ssl.conf](my-notes-web_p01/extra/httpd-ssl.conf), which is now the only file `httpd.conf` includes (line 475). `httpd-localhost.conf` was deleted. In `httpd-ssl.conf`, the duplicate `Listen 7377` and the `SSLPassPhraseDialog` line are commented out. The `sslpass` script it points to isn't in this project, so a key with a passphrase needs that script added and the line re-enabled.

## Summary

| # | Issue | Where | Status |
|---|-------|-------|--------|
| 1 | Healthcheck always failed | Line 74, `docker-compose.yaml` line 15 | Done |
| 2 | Private keys baked into the image | Line 69, `.dockerignore`, `docker-compose.yaml` lines 6, 11-12 and 31-32 | Done |
| 3 | Apache didn't shut down cleanly | Line 76 | Done |
| 4 | Apache files stored twice | Line 60 | Done |
| 5 | Apache didn't run as the `apache` user | Lines 62, 69 | Done |
| 6 | Port 7378 was unused | Line 71 | Done |
| 7 | Downloads were not verified | Lines 20-36 | Done |
| 8 | Old PCRE library | Lines 11, 51 | Done |
| 9 | Image name didn't match compose | Build command | Done |
| 10 | `.ht*` files could be downloaded | `httpd.conf`, `httpd-ssl.conf` | Done |
| 11 | Symlinks could expose files outside the web folder | `httpd.conf` lines 206-210, `httpd-ssl.conf` line 126 | Done |
| 12 | Directory listing was on | `httpd-ssl.conf` line 126 | Done |
| 13 | Server certificate expired and badly formed | `my-notes-web_p01/ssl/` | Dummy in place, real one needed |
| 14 | No access control | `docker-compose.yaml` line 8, `httpd-ssl.conf` line 215 | To fix |
| 15 | Apache can modify its own program files | Line 60 | To fix |
| 16 | Container has few restrictions | `docker-compose.yaml` | To fix |
| 17 | Minor hardening | Several | To fix |

## Still to fix

### 13. Server certificate

The original certificate expired on 2026-07-04, had no Subject Alternative Name (SAN), and was self-signed with `CA:TRUE`, so its key could have signed other certificates. The healthcheck uses `-k`, so it didn't notice.

It was replaced with a self-signed dummy for `localhost` and `127.0.0.1`, labelled `DUMMY - DO NOT TRUST`, which expires on 2027-12-27. Browsers warn about it. Don't add it to trusted certificates.

For real use, create a new CA and a server certificate with `CA:FALSE` and a SAN matching the server's name. Replace `my-notes-web.crt` and `my-notes-web.key` in `my-notes-web_p01/ssl/`, then recreate the container. No rebuild is needed.

### 14. No access control

`Require all granted` and `SSLVerifyClient none` mean there is no login, and the port is published on all network interfaces. Anyone who can reach port 7377 can read the notes.

- **Only used on the same computer:** change the port line in `docker-compose.yaml` to `"127.0.0.1:7377:7377"`.
- **Used from other devices:** add client certificates or a password login. With client certificates, the healthcheck needs one too.

### 15. Apache can modify its own program files

`--chown=apache:apache` on line 60 makes `httpd` and its modules writable by the workers. Keep them owned by root, and make only `logs/` writable.

### 16. Container has few restrictions

Not tested yet:

```yaml
read_only: true
cap_drop: [ALL]
security_opt: ["no-new-privileges:true"]
tmpfs: ["/web/apache-2.4/logs:mode=1777"]
```

The tmpfs hides `logs/my-notes-web_p01/`, so first remove that folder from the log and PID paths in `httpd.conf`. Logs are then lost on restart unless they go to stdout/stderr.

### 17. Minor hardening

- Set `ServerTokens Prod`. Responses currently show the Apache and OpenSSL versions.
- Set `TraceEnable Off`. TRACE requests currently return 200.
- Remove the `/cgi-bin/` `ScriptAlias` and folder. The sample scripts are served as text.
- Add `X-Content-Type-Options: nosniff`, and a `Content-Security-Policy` if the pages allow it.
- Remove unused modules, such as `status` and `access_compat`.
- Limit log size. Logs grow without limit inside the container.
- Set `SSLProtocol -all +TLSv1.2 +TLSv1.3` in `httpd-ssl.conf` (line 81). Older versions already fail, but this makes it explicit.
- Pin the Alpine image by digest, and rebuild regularly for security fixes.

## Done

`my-notes-web:01` was last built on 2026-12-27 with all the fixes below. After any later change to the Dockerfile or the Apache config, rebuild it and recreate the container:

```sh
podman build --format docker -t my-notes-web:01 .
```

#### Why `--format docker`

It's only for the healthcheck. Podman builds images in OCI format by default, and that format has no place to store a `HEALTHCHECK`, so Podman ignores it and shows a warning. Docker format keeps it. Everything else in this image works the same in either format.

| How the container is started | Healthcheck with OCI format | With Docker format |
|------------------------------|-----------------------------|--------------------|
| `podman-compose up` | Works, because `docker-compose.yaml` defines its own | Works |
| `podman run`, with the mounts from item 2 | None | Works |

Docker format isn't strictly needed with compose, but it keeps the healthcheck with the image however it's started, including on another server.

To make it the default instead of typing the option each time, add this to `~/.bashrc`:

```sh
export BUILDAH_FORMAT=docker
```

### 1. Healthcheck always failed

Port 7377 has `SSLEngine on`, but the check used plain `http://`, which returns 400. Both files now use `https://`.

Dockerfile, line 74:

```dockerfile
CMD curl -fk https://localhost:7377/ || exit 1
```

`docker-compose.yaml`, line 15, which overrides the Dockerfile's check:

```yaml
test: ["CMD", "curl", "-fk", "https://localhost:7377/"]
```

In the test build, Podman reported the container as `healthy`. It was also `healthy` when started through compose on 2026-12-27.

- `-k` skips the certificate check, which is fine for a local probe.
- The check needs an `index.html` at the top of the web folder. Without one the home page returns 403, because directory listing is now off (item 12).
- A failing check only marks the container `unhealthy`. It doesn't restart it.

### 2. Private keys were baked into the image

Details, and moving to another server: [PRIVATE_KEY_NOTES.md](PRIVATE_KEY_NOTES.md).

Line 69 copies all of `my-notes-web_p01/`, which used to include the CA, client and server keys and the `.p12` files. Fixed on 2026-12-27:

- Deleted the old keys, the `.p12` files and the old server certificate from the project, and the old `my-notes-web:01` images that contained them.
- Added a `.dockerignore` that keeps `my-notes-web_p01/ssl/` out of the image.
- `docker-compose.yaml` now mounts only `my-notes-web.crt` and `my-notes-web.key`, read-only.
- `userns_mode: "keep-id:uid=100,gid=101"` lets the `apache` user read the mounted key with rootless Podman.
- `in_pod: false` under `x-podman` is needed too. Without it, `podman-compose` fails with `--userns and --pod cannot be set together`.

Tested through compose with a temporary web folder:

| Check | Result |
|-------|--------|
| `.key`, `.p12` or `.crt` files under `/web` in the image | None |
| HTTPS, with the dummy certificate verified | 200 |
| Healthcheck | `healthy` |
| Apache writing to the mounted key | Blocked, read-only |

- Start the container with compose. A plain `podman run` fails unless the two mounts and the `--userns` option are added.
- `ca/ca.crt`, `ca/ca.srl`, `client.crt` and `client.csr` are still in `ssl/`. They aren't secret, but are no use without their keys.
- On 2026-12-27, `localhost/study_tools:01` contained a CA key and `.p12` files with the same names. They weren't compared with the deleted ones. Untagged images from that project had them too, but those images have since been removed. Treat the old CA as exposed: don't reuse it, and remove `MyRootCA` and the old server certificate from any device that trusts them.

### 3. Apache didn't shut down cleanly

`apachectl` ran as PID 1 and didn't pass the stop signal on to `httpd`, so Podman force-killed the container. Line 76 now starts `httpd` directly:

```dockerfile
CMD ["sh", "-c", "exec ${APACHE_PREFIX}/bin/httpd -D FOREGROUND -f ${APACHE_PREFIX}/conf/${INSTANCE_01}/httpd.conf"]
```

`exec` replaces the shell, so `httpd` becomes PID 1 and receives the signal itself.

| | Before | After |
|---|--------|-------|
| Time to stop | 10 seconds, then killed | 0.15 seconds |
| Exit code | 137 | 0 |

### 4. Apache files stored twice

A separate `RUN chown -R apache:apache /web` step stored a second 44 MB copy of Apache, because changing a file's owner in a new layer copies the whole file. That step was removed, and line 60 now sets the owner during the copy:

```dockerfile
COPY --from=builder --chown=apache:apache ${APACHE_PREFIX} ${APACHE_PREFIX}
```

The image went from 104 MB to 59.5 MB in the test build. Images built before this change keep their old size until rebuilt.

### 5. Apache didn't run as the `apache` user

The main `httpd` process ran as root and its workers ran as `daemon`. Now everything in the container runs as `apache`, including the main process:

- **Line 62:** `USER apache` makes the container start as that user. The log folders created after it belong to `apache`, so Apache can write to them.
- **Line 69:** `--chown=apache:apache` makes the config files belong to `apache`. The private key is now mounted instead (item 2).

In the test build, PID 1 and all workers ran as `apache`, HTTPS returned 200, the healthcheck passed and the container stopped with exit code 0.

- This works without root because port 7377 is above 1024.
- `User` and `Group` in `httpd.conf` (lines 167-168) are set to `apache`, but have no effect when Apache isn't started as root.
- The workers can read the mounted server key, because they run as the same user as the main process.
- Apache's program files belong to `apache`, so a compromised worker could modify them (item 15).
- `/docuserver/www` must exist and be readable by the `apache` user. It doesn't exist on the computer used for testing, so that path was not tested. The same mount worked with a temporary folder (see item 9).

### 6. Port 7378 was unused

Nothing listened on port 7378, so `EXPOSE 7378` was removed. Only 7377 is listed now (line 71). In the test build, the image exposed only 7377 and HTTPS returned 200.

`EXPOSE` only documents ports and doesn't open them, so 7378 was never reachable.

### 7. Downloads were not verified

Each tarball was unpacked while it downloaded, so a changed or corrupted file would have gone unnoticed. The Dockerfile now has the expected SHA-256 checksums (lines 20-23). The build downloads the files, checks them, and only then unpacks them (lines 25-36).

| Test | Result |
|------|--------|
| Correct checksums | All three `OK`, build succeeds |
| Wrong Apache checksum | Build stops |
| Wrong APR-util checksum | Build stops |

The checksums match the ones Apache publishes, and the signature on each file was good when checked against Apache's published signing keys.

When you change a version, update its checksum too, or the build stops with `FAILED`. To get the published checksum, add `.sha256` to the download URL:

```sh
curl -fsSL https://archive.apache.org/dist/httpd/httpd-2.4.72.tar.gz.sha256
```

### 8. Old PCRE library

The original `pcre` is no longer maintained. Line 11 now installs `pcre2-dev` in the build stage, and line 51 installs `pcre2` in the final image.

In the test build, Apache reported PCRE 10.49, the config passed the syntax check and HTTPS returned 200. The image is 59.9 MB. The first rebuild without cached layers recompiles Apache, which took about 4.5 minutes.

### 9. Image name didn't match compose

`docker-compose.yaml` expects `my-notes-web:01`, but the image had been built as `localhost/test:01`. It is now built with the matching name, so no file change was needed.

On 2026-12-27 it was started through compose with a temporary web folder. The page returned 200 and the container was `healthy`. The volume path has since been set back to `/docuserver/www`, which must exist with an `index.html` before the container will start and be healthy.

### 10. `.ht*` files could be downloaded

`httpd.conf` blocks `.ht*` files such as `.htpasswd`, but a `<Location />` block with `Require all granted` in the old `httpd-localhost.conf` overrode that rule. The block was removed. Normal pages are allowed by the `<Directory>` section, now in [httpd-ssl.conf](my-notes-web_p01/extra/httpd-ssl.conf).

Tested with dummy files in a temporary container:

| Request | Before | After |
|---------|--------|-------|
| `/.htpasswd` | 200 (downloadable) | 403 (blocked) |
| `/.htaccess` | Not tested | 403 (blocked) |
| `/` | 200 | 200 |

### 11. Symlinks could expose files outside the web folder

`FollowSymLinks` was on and `<Directory />` allowed access to the whole filesystem, so a symlink in the web folder could expose any file Apache can read. `httpd.conf` now has:

```apache
<Directory />
    Options None
    AllowOverride none
    Require all denied
</Directory>
```

`httpd-ssl.conf` uses `Options None` for the web folder.

| Request | Before | After |
|---------|--------|-------|
| Symlink to `/etc/passwd` | 200 | 403 |
| File through a symlink to `/etc` | Not tested | 403 |
| Symlink to a page in the web folder | Not tested | 403 |

All symlinks are blocked, including harmless ones. If they're needed, `Options SymLinksIfOwnerMatch` follows a link only when it and its target have the same owner.

### 12. Directory listing was on

`Options Indexes` listed every file in a folder without an `index.html`. The same `Options None` change turns it off.

| Request | Before | After |
|---------|--------|-------|
| Folder without an `index.html` | 200, listing shown | 403 |
| Page inside that folder | Not tested | 200 |
| Folder with an `index.html` | Not tested | 200 |

## Checks after rebuilding

```sh
# Should return the page
curl -fk https://localhost:7377/

# Should finish quickly, without a SIGKILL warning
time podman stop my-notes-web

# Should print nothing
podman run --rm my-notes-web:01 find /web -name '*.key' -o -name '*.p12'
```
