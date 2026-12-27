# Private keys: how the fix works, and moving to another server

Written: 2026-12-23. Updated: 2026-12-27. This is item 2 in [DOCKERFILE_REVIEW.md](DOCKERFILE_REVIEW.md).

**Status: fix applied and tested on 2026-12-27.** The image contains no keys. Apache uses a dummy certificate and key, mounted from the host. Still to do: create the real certificates (end of part 1) and move to the other server (part 2).

## What changed on 2026-12-27

- Deleted from `my-notes-web_p01/ssl/`: `ca/ca.key`, `client.key`, `client.p12`, `client_chrome.p12`, `my-notes-web.key` and `my-notes-web.crt`.
- Added a dummy `my-notes-web.key` and `my-notes-web.crt`, so Apache can start. The certificate is self-signed for `localhost` and `127.0.0.1`, labelled `DUMMY - DO NOT TRUST`, and expires on 2027-12-27.
- Added `.dockerignore` and the compose settings in part 1, and rebuilt `my-notes-web:01` without any keys.
- Deleted the earlier `my-notes-web:01` images, including those that contained the old keys.
- Left in place: `ca/ca.crt`, `ca/ca.srl`, `client.crt` and `client.csr`. They are no use without their keys and can be deleted.

Don't reuse the old CA. `localhost/study_tools:01` still contained a CA key with the same file name when checked that day, and it wasn't compared with the deleted one. Remove `MyRootCA` and the old server certificate from any device that trusts them.

## The problem

Building the image used to copy the whole `my-notes-web_p01/ssl/` folder into it. Anyone who got a copy of the image also got the keys, including the CA key, which can sign new certificates.

## The idea

Apache always needs the server certificate and key to serve HTTPS. The fix only changed **where it gets them from**:

- **Before:** the keys were stored inside the image.
- **Now:** the keys stay on the host (the computer running Podman). They are made visible inside the container when it starts. This is called a mount.

```
Host (any folder you like)                   Inside the container (fixed path)
/etc/my-notes/ssl/my-notes-web.key    ->     /web/apache-2.4/conf/my-notes-web_p01/ssl/my-notes-web.key
```

| | Before | Now |
|---|---|---|
| Where the server key is stored | In the image and on the host | Only on the host |
| Someone gets a copy of the image | They had your keys | They get no keys |
| Apache can read the server key | Yes | Yes, through the mount |
| CA and client keys in the container | Yes | No |

## Which files go where

This is for the new certificates. The old CA and client keys no longer exist in this project.

| File | Needed by Apache? | Copy to the new server? |
|------|-------------------|-------------------------|
| `my-notes-web.crt` | Yes | Yes |
| `my-notes-web.key` | Yes | Yes, keep it private |
| `ca/ca.key` | No | No, keep it safe on your own computer |
| `ca/ca.crt`, `ca/ca.srl` | No | No |
| `client.*`, `client_chrome.p12` | No | No |

Keep a backup of the new certificates and keys somewhere private. The image doesn't contain a copy.

## Part 1: the fix (applied)

These settings work together. Apache won't start without a certificate and key it can read.

1. `.dockerignore`, next to the Dockerfile, keeps the folder out of the image:

   ```
   my-notes-web_p01/ssl/
   ```

2. `docker-compose.yaml` mounts the two files under `volumes`. The left side is the host path and can be changed. The right side must stay as it is.

   ```yaml
   - ./my-notes-web_p01/ssl/my-notes-web.crt:/web/apache-2.4/conf/my-notes-web_p01/ssl/my-notes-web.crt:ro
   - ./my-notes-web_p01/ssl/my-notes-web.key:/web/apache-2.4/conf/my-notes-web_p01/ssl/my-notes-web.key:ro
   ```

3. The same file has this at the same level as `image:`. Apache runs as the `apache` user (uid 100, gid 101), and this lets it read a key owned by your own user.

   ```yaml
   userns_mode: "keep-id:uid=100,gid=101"
   ```

4. It also has this at the top level. Without it, `podman-compose` fails with `--userns and --pod cannot be set together`.

   ```yaml
   x-podman:
     in_pod: false
   ```

Start the container with compose. A plain `podman run` fails unless you add the two mounts and the `--userns` option yourself.

To check that an image has no keys, run this. It should print nothing:

```sh
podman run --rm my-notes-web:01 find /web -name '*.key' -o -name '*.p12'
```

### Still to do: add the real certificates

1. Create a new CA, and a server certificate with `CA:FALSE` and a Subject Alternative Name (SAN) matching the server's name.
2. Replace `my-notes-web.crt` and `my-notes-web.key` in `my-notes-web_p01/ssl/`. Keep the same file names.
3. Recreate the container and test it. No rebuild is needed. `/docuserver/www` must exist first, with an `index.html` in it.

   ```sh
   podman-compose down && podman-compose up -d
   curl -fk https://localhost:7377/
   ```

## Part 2: move to another server

The image has no keys in it, so it's safe to copy. Create the real certificates first (end of part 1).

1. Export the image and copy it over:

   ```sh
   podman save -o my-notes-web.tar my-notes-web:01
   scp my-notes-web.tar docker-compose.yaml user@server:
   ```

2. Copy only `my-notes-web.crt` and `my-notes-web.key` to a folder on the server, such as `/etc/my-notes/ssl/`.

3. In the server's `docker-compose.yaml`, change the left side of the two certificate and key lines to that folder.

4. Restrict access to the key. It should belong to the user who runs Podman:

   ```sh
   chmod 600 /etc/my-notes/ssl/my-notes-web.key
   ```

5. Make sure `/docuserver/www` exists on the server and contains your pages, including a top-level `index.html`. Without one, the home page returns 403 and the container shows as `unhealthy`.

6. Load the image and start it:

   ```sh
   podman load -i my-notes-web.tar
   podman-compose up -d
   ```

### Check before moving

- **How will Podman run on the server?** The `userns_mode` setting is for rootless Podman (run as a normal user). If it runs as root, leave that setting out and use `chown 100:101 my-notes-web.key` instead.
- **Does the certificate cover the server's name?** If not, browsers show a warning. To see the names it covers:

  ```sh
  openssl x509 -in my-notes-web_p01/ssl/my-notes-web.crt -noout -subject -ext subjectAltName
  ```

  The dummy only covers `localhost` and `127.0.0.1`. If the name is missing, create a new certificate with your new CA and replace the two mounted files. The image doesn't need rebuilding.

## What has been tested

- **Tested:** mounting the key with `podman run` and `--userns=keep-id:uid=100,gid=101`. HTTPS returned 200, and again with the dummy pair on 2026-12-27. Without that option, Apache didn't start.
- **Tested on 2026-12-27:** the `.dockerignore` and all the compose settings, with the dummy pair and a temporary web folder. The image contained no keys, HTTPS returned 200 with the certificate verified, the container was `healthy`, and Apache couldn't write to the key.
- **Not tested:** the `/docuserver/www` path, running Podman as root, and the move to another server.

## Decide when you come back to this

1. Which folder will hold the certificate and key on the new server?
2. Will Podman run there as a normal user or as root?
3. What name or address will you use to open the site?
