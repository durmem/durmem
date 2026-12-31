# Install a private server

<!-- loom-doc: slug=install-server; audience=both; section=private -->
Durmem's private server gives your team encrypted memory stores, a gateway, and a sign-in and
store-management site on a Linux host with a 64-bit Intel/AMD (x86_64) processor that your
organization controls. This guide takes you through installation, server setup, and connecting the
first computer. Team members then use Durmem from their supported coding harnesses.

To install the server, prepare the host and token described below, then run this command on the server:

```bash
curl -fsSL https://durmem.ai/.well-known/server/install.sh | sudo bash
```

The installer asks for your token and server settings, downloads and verifies the current release,
and runs setup. It ends with `DURMEM_SERVER_INSTALL_OK` when installation and the health check
succeed. Continue below for what to prepare, how to answer the prompts, and how to connect your
first computer.

## Who this guide is for

This guide is for the person responsible for installing and operating a private server. If an
administrator already runs your server, ask for its address and follow
[Connect a computer](connect-client.md).

## What your team gets

A new organization starts with `[coding]`, `[demo]`, and `[kanban]` stores. Hosted free-plan limits
are described in [Quickstart](../guide/quickstart.md#hosted-free-plan); a private server's operator
can configure a different tier.

Payments and checkout are not part of your private server. It does not sell subscriptions
or self-host licences; those purchases stay on durmem.ai.

## Before you decide

Optional nightly restore points stay inside the encrypted volume,
so a lost server loses them too. Keep a separate encrypted-volume
backup off the server before relying on important data. You can provide your own HTTPS Terms and
Privacy pages; if you do not, the server shows a short built-in notice instead.

To replace a store with a signed backup of it, such as a nightly point, run
`sudo durmem-admin org restore HANDLE --from FILE`; the operations guide lists what the command
checks. To recover a store in place from an older nightly point, follow the manual recovery
procedure in the operations guide: it keeps traffic paused, then one command,
`sudo durmem-admin org restore-complete HANDLE`, marks the restore complete and resumes traffic.
If that command fails, traffic stays paused; an in-place replacement without the mark is
unsupported.

## Before you start

- Give the host at least 2 GB of memory and 12 GB of free disk space. In a test, installing used about
  7 GB at its peak and left 6 GB in use, and applying a release took about 2 GB more while it ran.
  Stores and restore points grow beyond that.
- Durmem is tested on Ubuntu 24.04.
- Install on the host Linux system itself, not inside a container or WSL2: the preflight refuses
  when the host service manager is not present, when a container marker file is present, when a
  container is detected, or when the kernel reports WSL2, because Durmem needs host-level service
  management and encrypted loop devices.
- Prepare a Linux x86_64 (64-bit Intel/AMD) host with root access or sudo, a DNS name such as
  `durmem.mycompany.org` that resolves on the server and on your clients, and, if you have them,
  HTTPS Terms and Privacy pages. Use the default `/etc/loom` configuration directory for a licence-required install.
- The installer checks its setup tools before asking for a token. It needs:
  ```text
  blkid cryptsetup findmnt groupadd mkfs.ext4 mount passwd podman systemctl
  umount useradd sudo visudo git sqlite3
  curl zstd tar sha256sum flock stat awk df mktemp
  ```
  If any are missing it stops before changing anything and names them with an exact install
  command; for example:
  ```text
  sudo apt-get update && sudo apt-get install -y podman
  ```
  It also needs Python 3.11 or newer at `/usr/bin/python3` and at least 4 GiB free in
  `/var/tmp`. A `dlp1.` token also needs Python's `cryptography` package, as described below.
- For a self-managed licence, order at <https://durmem.ai/account/selfhost> (sign-in required;
  60-day free trial on the first order, then $1,000 a year or $100 a month with a 12-month
  commitment), then choose **Create token** on the order and **Copy**. The `dva1.` token is shown
  once, so save it securely. You will
  paste it at the installer's hidden prompt. It supplies download access and activates the licence;
  creating a new token replaces the previous one, and a refund or **Revoke** ends access.
  The trial licence has a 30-day grace period.
  Later orders are charged at purchase; after the first payment on a trial order, refresh the licence
  to install the paid term.
- If your Durmem contact provided a `dlp1.` operator download token instead, use it at the same
  prompt. For a fresh trial install the token needs a customer claim so setup can fetch the signed
  trial licence. It also needs the `cryptography` package for `/usr/bin/python3`; on Debian or Ubuntu,
  install it with `sudo apt-get install -y python3-cryptography`. An order (`dva1.`) token does not
  need this package. Ask your contact for a replacement if the token expires or lacks access.
- Confirm that you can sign in to the server with an SSH key. When OpenSSH is installed, setup
  disables SSH password authentication after validating the effective configuration.
- Choose an email provider or plan to issue sign-in codes locally.

## 1. Install and set up the server

Run the command above in a terminal on the server. The installer prompts, with your typing hidden:

```text
Durmem token (dva1.… from your order, or dlp1.… from your contact; input is hidden):
```

Paste the token and press Enter. It reads the token from the terminal, not from the pipe. Spaces are
ignored. The token goes only to `https://durmem.ai`: it is never put in a command line, environment
variable, log or shell history. The installer keeps an order (`dva1.`) token in the root-only
`/etc/loom/activation.token`, or an operator (`dlp1.`) token in `/etc/loom/download-token`.

The installer then fetches the release index from durmem.ai, downloads the newest release archive
and its `SHA256SUMS`, checks the archive with `sha256sum -c`, and only then unpacks it and runs the
release's own bootstrap and `durmem-admin setup`. Nothing is unpacked or run if verification fails.

Setup then asks:

Before each question setup prints one or two lines saying what the answer is used for, with an
example. A default shows in brackets, and Enter accepts it.

1. **Server DNS name:** The name your MCP clients connect to, without `https://`. If this host has a
   fully qualified name (not `localhost`), it is offered as the default; a name without public DNS
   gets a self-signed certificate. If the name does not resolve on this host, or resolves only to a
   loopback address (for example a `127.0.1.1 <name>` line that Debian-style installs write for the
   host's own name), setup says so right away. It shows the `/etc/hosts` lines it would change and
   offers to map `<name>` to this server's address; a declined offer prints the line to add by hand.
   Enter means Yes when the name does not resolve, and No for a name that resolves only to loopback.
   Clients must also be able to resolve the name. Setup's final health check still fails on a name
   that does not reach this server.
2. **Admin email:** Your own email address. You use it to sign in as this server's administrator.
   There is no default.
3. **Terms URL** and **Privacy URL:** The sign-in and consent pages link to a terms page and a
   privacy page. Enter your organization's HTTPS policy-page URLs, or press Enter to leave one blank.
   A blank one links to a short built-in notice on this server, at `/legal/terms` or `/legal/privacy`,
   which says the server is privately operated by its administrator, whose terms and privacy
   practices apply, and that questions go to the administrator of this server. The notice shows a
   contact address only if the web `support_email` is configured. Each answer is independent.
4. **Send sign-in codes by email (Resend)?** The answer decides how people get in:

   | | Email on (Resend) | Email off (the default; press Enter) |
   |---|---|---|
   | Sign-up | Anyone can sign themselves up on the server's web page: they enter their email, get a code by email and accept the policies, and their account is created. No administrator step. | Nobody can sign up alone. You run `sudo durmem-admin user approve USER_EMAIL` for each person and hand them the printed invite code (valid for seven days). They choose their own password at first sign-in and use it from then on. |
   | A fresh code | The person asks the web page again. | `sudo durmem-admin user code USER_EMAIL` (their password is kept). A forgotten password: run `sudo durmem-admin user approve USER_EMAIL` again, which resets it. |
   | Needs | A Resend API key and a verified sender address. If `/etc/loom/email.env` does not already exist, enter the hidden provider key and the sender address; Enter accepts the displayed sender default. | Nothing. |

   Email is off by default because turning it on needs a Resend account, an API key and a verified
   sender; without email you hand out the codes yourself. You can turn it on later: follow
   [Change how sign-in codes are delivered](operate.md#change-how-sign-in-codes-are-delivered).

When you issue codes yourself, nothing is emailed. Setup prints the commands to use: give a new user
their invite with `sudo durmem-admin user approve USER_EMAIL` (it also resets a forgotten password),
and another code later, keeping the password, with `sudo durmem-admin user code USER_EMAIL`. Setup also
prints the first command for the admin address. Resuming setup with `--config` on a server configured this way prints them again,
without the admin line. Treat an unused invite like a password. To end someone's access, follow
[Show or block an address](operate.md#show-or-block-an-address): `user deny` alone leaves a computer
they already set up connected. To let a denied person in again, run `sudo durmem-admin user approve USER_EMAIL`: it removes the denial and issues a new invite. If the server has a Google client id, Google sign-in is another way in
that needs no password.

Whether or not sign-in codes are emailed, setup ends with the two commands to run on each client,
with this server's name in them.

Setup writes `/etc/loom/install.json`, and writes `/etc/loom/email.env` for Resend if needed.
It prints the inferred bind address and trusted IPv4 subnet. Make sure they cover the networks
your clients use. Setup installs the server and checks its health.

When setup finishes and its health check passes, the installer prints the next steps and then
`DURMEM_SERVER_INSTALL_OK` as the last line. A failed download can leave the shell with no
script to run, so a zero exit status from the pipeline alone does not confirm installation.
If the success line is missing, check the diagnostic and the troubleshooting section below.

If you prefer to inspect the script before running it, download it, read it, and then run it:

```bash
curl -fsSL -o install-server.sh https://durmem.ai/.well-known/server/install.sh
less install-server.sh
sudo bash install-server.sh
```

Run each command only after the previous one succeeds. The script accepts
`--token-file FILE` and then, after `--`, any option of `durmem-admin setup`:
`sudo bash install-server.sh [--token-file FILE] [-- SETUP-OPTIONS]`.

### Unattended install

With no terminal, give the token as a file and answer setup's questions as options. The file must
be an absolute path to a regular file owned by root, mode `0600` or `0400`, with one link, not a
symlink, at most 4096 bytes, inside directories that root owns and others cannot write. Setup then
needs `--dns-name` (or `--base https://NAME` in its place), `--admin-email` and `--email-provider resend` or
`--email-provider none`.
`--terms-url` and `--privacy-url` are optional: leave one out and the server uses its built-in notice
page for it. The provider option is always required for an unattended run, even when
`/etc/loom/email.env` already exists. With `resend` it also needs `--email-env-file FILE` (a root-owned
file holding the provider key) unless `/etc/loom/email.env` already exists:

```bash
sudo bash install-server.sh --token-file /root/durmem.token -- \
  --dns-name durmem.mycompany.org --admin-email admin@mycompany.org \
  --terms-url https://mycompany.org/terms --privacy-url https://mycompany.org/privacy \
  --email-provider none
```

Do not pass `--release`, `--licence-token-file` or `--release-read-token-file` after `--`; the
installer supplies them.

Changed: an unattended setup must now pass `--email-provider resend` or `none`. Before,
leaving it out silently chose `resend`. The installer now stops with
`non-TTY setup requires ... --email-provider resend|none` before it writes anything to the host,
and names every required option you left out, not just the provider.

### Re-running, resuming and upgrading

If installation stops partway through, fix the reported problem and run the same command again.
Once the download has been verified, the installer keeps its progress in `/var/lib/loom/installer`,
so a re-run resumes that release and does not ask for the token again. If your token gives you a newer
release by then and setup has not written `/etc/loom/install.json`, the re-run says so, downloads the
newer release and starts over with it.
If the token was renewed in the meantime, give the new one with `--token-file FILE`.
It also keeps the verified release package there, so resuming the same release does not download it again: it checks
the package against the recorded checksum first and downloads it afresh if the copy is missing or does
not match. The installer removes the kept package once the install succeeds.
If it stopped earlier, for example during the download, a re-run starts over: enter the same token
and it fetches the latest release again. Once setup has written
`/etc/loom/install.json`, a re-run resumes setup from it and ignores options after `--`. If setup
stopped before that file existed, give the setup options again.

A newer release may have come out since an install that stopped before it downloaded the server
binary. The re-run then stops with
`durmem-admin server: cannot read private release metadata for vX.Y.Z from durmem.ai (auth)`,
because your order token now gives access only to the newer release. Move the unfinished configuration aside:

```bash
sudo mv -n /etc/loom/install.json /etc/loom/install.json.before-retry
```

Then run the same installer command again and answer setup's questions again, with the same server
name as before. It installs the newest release and keeps the certificate and licence already on the
server. If you move the file aside a second time, use a new backup name: `mv -n` does not replace an
existing file.

On a server where the installer already finished it prints, and exits without changing anything:

```text
Durmem is already installed on this host (installer journal says done).
To move to the newest release, preview the upgrade:
  sudo durmem-admin server upgrade --config /etc/loom/install.json
Review the plan, then run the --apply command it prints. This installer never upgrades.
```

It prints the same plan command when it finds Durmem files that it did not create
(`/etc/loom/install.json` or `/usr/local/sbin/durmem-admin`), and leaves them untouched. A server whose
`durmem-admin` is older than this asks once for `--release-tag` and `--release-commit`; ask for
both as described under [Support](#support).

## 2. Back up the master key and share the certificate

After installation, setup identifies the organization master key file
(`/etc/loom/keys/master.key`) and prints a command to produce a tagged text backup. Run the
command and store its output offline. Encrypted organization volumes cannot be unlocked without
this key.

**Run in your terminal on the server:**

```bash
printf 'loom-luks-key-v1:%s\n' "$(sudo base64 -w0 /etc/loom/keys/master.key)"
```

Setup normally generates the public certificate `/etc/loom/tls/cert.pem` and private key
`/etc/loom/tls/key.pem`. Give clients only the certificate, through a trusted channel; keep the
private key on the server. The certificate must cover the server's DNS name.

To read the public certificate and its fingerprint for transfer and verification:

**Run in your terminal on the server:**

```bash
sudo cat /etc/loom/tls/cert.pem
sudo openssl x509 -in /etc/loom/tls/cert.pem -noout -fingerprint -sha256
```

Send the certificate through a trusted channel and compare its fingerprint with the recipient.
If you supplied your own certificate, use its path instead. To check the server again, run
`sudo durmem-admin health`.

## 3. Open the firewall

Allow web sign-in on port 443 and the store gateway on port 7443 only from intended client networks. Clients on those networks can also reach stores over port 443 through the secure WebSocket path in section 4, so closing port 7443 alone does not stop store access; limit port 443 to the same networks. With UFW, replace the example subnet with your own; allow SSH before enabling a remote firewall. Run these commands on the server:

**Run in your terminal on the server:**

```bash
sudo ufw allow OpenSSH
sudo ufw allow from 10.77.0.0/24 to any port 443 proto tcp
sudo ufw allow from 10.77.0.0/24 to any port 7443 proto tcp
sudo ufw --force enable
```

## 4. Connect the first computer

### Clients behind HTTPS-only proxies

Clients normally use the store gateway's data port. When a client's proxy refuses that port,
Durmem can carry the same encrypted store connection over secure WebSockets at the server's
HTTPS origin. The existing web process handles `/api/zmq`; no extra listener or relay service
is needed. Store keys still authorize requests, and the trusted server key verifies the server's identity.

Direct-HTTPS installs use their existing listener and certificate. The listener accepts only TLS,
so it cannot redirect a plain HTTP request to HTTPS. Connect with the `https://` address; if you
need an HTTP redirect, configure one on your reverse proxy. If you run an HTTPS reverse
proxy, forward HTTP/1.1 WebSocket Upgrade for `/api/zmq` and `/api/zmq/probe` to the existing web
app, without a cookie sign-in redirect. Overwrite the forwarded client address with the actual
peer address, disable buffering, and allow a 90-second idle timeout; the connection exchanges
keepalives every 20 seconds. Keep the existing trusted-proxy and client-network restrictions.

`durmem restore` uploads a backup file through the same proxy, and many proxies refuse large uploads
by default. For addresses that start with `/api/stores/restore`, allow request bodies of up to
2100 MiB (2,202,009,600 bytes), pass them on without buffering and allow a 600-second timeout.

The probe route answers an Upgrade with status 101 and echoes binary messages, but does not
open a store. Verify an actual store query from the client as well. The relay accepts only
binary messages of at most 64 KiB, including reassembled fragmented messages. It limits active
connections to 128 overall and 32 per client address. These are resource limits, not a capacity
guarantee; shared-NAT clients may reach the per-address limit together. The store gateway's existing
application-message limit still applies.

For client proxy settings and errors, see
[Troubleshooting](../reference/troubleshooting.md#sign-in-works-but-durmem-cannot-reach-your-stores-sandboxed-or-proxy-only-networks).

### Sign in from the first computer

By default, setup leaves email off, so the server does not send sign-in codes. Approve the email
address of the person who will sign in (you, for the first computer) and give them their first
sign-in code before they start setup. Replace `USER_EMAIL` with that person's exact email and follow
the steps below. A server that limits access to approved addresses needs the same step. If you set
the server up with email (Resend), skip it: the person gets the code by email and needs no approval.

Allow outbound access to `huggingface.co` for the first sign-in by email or the first approval:
Durmem downloads embedding model weights if they are not already cached.

**Run in your terminal on the server:**

```bash
sudo durmem-admin user approve USER_EMAIL
```

Expected output (with its generated code):

```text
Sign-in code: [generated code]
This invite is valid for 7 days and works once. Give it to the person: they sign in with it, then choose a password. If they forget their password later, run this command again.
```

Before it writes the whitelist mark, `durmem-admin` checks that the installed runtime, web
service identity, and protected session secret can issue the code. If that preflight fails,
the command exits without approving the address; fix the reported setup issue and rerun
`user approve`. If an address is already approved, use `user code` after fixing the setup.

Give the code to the person signing in through a trusted channel.

For a self-signed server, copy its public certificate to the client through the trusted channel in
section 2. First add the certificate to the computer's trusted certificates, as shown in
[Connect a computer](connect-client.md), then replace the certificate path and hostname and run on
the client:

```sh
curl -fsSL https://durmem.mycompany.org/.well-known/cli/install.sh | sh
durmem setup --base https://durmem.mycompany.org --ca-file /absolute/path/cert.pem
```

Follow [Connect a computer](connect-client.md) to sign in and verify the connection.
For user accounts and ongoing health, upgrade and backup tasks, see the operations guide on your server at `/docs/operate`.

## Try it on a test VM

You can evaluate the server on a virtual machine on your laptop before you set up a real one. The
install is the same; the extra work is making a test name reachable and trusted. The server answers
only on its exact configured address, `https://NAME` with no port, so a name or port that differs
from the one you gave setup is refused.

1. **Pick a test name and make it resolve.** Use any name, for example `memory.example.net`. It must
   resolve on the server, where setup offers to add the `/etc/hosts` line for you (or add
   `SERVER_IP memory.example.net` yourself), and on the computer whose browser or client you will
   use.
2. **Reach port 443 by that name.** If the VM's HTTPS is only available through a forwarded port,
   serve it on local port 443 with an SSH tunnel, and point the name at `127.0.0.1` on the computer
   you use:

   **Run in your terminal on the computer you use:**

   ```bash
   sudo ssh -N -L 127.0.0.1:443:VM_IP:443 USER@VM_SSH_HOST -p SSH_PORT
   ```

   Then add `127.0.0.1 memory.example.net` to that computer's hosts file.
3. **Trust the certificate, or accept the warning.** The certificate is self-signed. Either trust
   `/etc/loom/tls/cert.pem` on the computer as described in section 2 and in
   [Connect a computer](connect-client.md), or, for a throwaway test only, accept the browser's
   warning.
4. **Sign in.** On the server, run `sudo durmem-admin user approve dev1@gmail.com` with your own
   address, and sign in on `https://memory.example.net` with the code it prints.

If the page answers `{"detail": "misdirected request"}`, you reached the server by a different name
or port. See [Troubleshooting](../reference/troubleshooting.md#the-server-answers-misdirected-request).

## If something goes wrong

When the installer stops on an error, its message starts with `durmem install:`. Read it, fix its
reported cause, and run the installer again; it resumes an incomplete install it owns. Keep any existing files it says it does
not recognize and ask your administrator to inspect them. The installer's own messages include:

- **Not root, or an unsupported host:** `run this with sudo: curl -fsSL https://durmem.ai/.well-known/server/install.sh | sudo bash`
  or `this installer needs a supported Linux x86_64 host`.
- **Missing tools or Python:** `missing tools: …` followed by an example `apt-get install` line, or
  `/usr/bin/python3 (Python 3.11 or newer) is required`. Install them, then run again.
- **Missing dlp1 dependency:** `a dlp1 token needs the Python 'cryptography' package for /usr/bin/python3 (setup's trial check imports it). Install it with your OS package manager (for example: apt-get install -y python3-cryptography), then run this again.`
- **Journal write failed:** `cannot write the installer journal`, `cannot write the installer journal (/var/lib/loom/installer); nothing further was changed.`, or `cannot update the installer journal (/var/lib/loom/installer/journal)`. Check available space and permissions on `/var/lib/loom/installer`, preserve its contents, then run again.
- **Not enough space:** `not enough free space in /var/tmp: N MiB free, 4096 MiB needed. Free some
  space in /var/tmp and run again.`
- **Another installer is running:** `another installer is running on this host`. Wait for it.
- **Token malformed, expired, revoked, or unauthorized:** `This does not look like a Durmem token
  (it should start with dva1. or dlp1. and contain no spaces)…` means copy the token again.
  `Token expired, revoked or not authorized (401)` (or `403`) means create a new token on your order page
  (the new one replaces the old one), or ask the issuer for a customer-bound token; a fresh trial needs one.
- **A different token is already stored:** `/etc/loom/activation.token already holds a different token.
  It was left untouched; move it aside if you mean to replace it, then run this again.`
- **Release unavailable:** `That release is no longer available (404). Contact whoever issued your
  token; do not change a recorded resume release.`
- **Download, DNS, or TLS failure:** `Cannot reach https://durmem.ai (curl exit N)…` means check the
  network, DNS and firewall. `TLS verification failed for https://durmem.ai. Install a trusted CA
  certificate for it; do not disable verification.`
- **Metadata, checksum, or extraction failure:** `Release metadata invalid…`, `Package verification
  failed; nothing was unpacked or run.`, or `Release could not be safely extracted…`. Stop and contact
  whoever issued your token. Do not bypass verification.
- **No terminal for the token prompt:** `no terminal for the token prompt. Download the script,
  inspect it, and run it with --token-file FILE (a root-owned file, mode 0600) and all the setup
  options after --.` See Unattended install above. A `--token-file` that fails its checks says what
  to fix, for example `… must be a regular file owned by root with mode 0600 or 0400 and one link
  (not a symlink).`
- **Setup options missing with no terminal:** `non-TTY setup requires --email-provider resend|none.`
  (it lists every missing option). Add what it names after `--` and run the command again; the
  installer changed nothing on the host.
- **Existing state the installer did not create:** `Existing state is not owned by root or is
  writable by others (/var/lib/loom/installer). Preserve it and inspect it as the administrator.`
  Do not delete it.
- **Bootstrap failed:** `bootstrap failed (see the message above). Your state is kept; run the same
  command again to resume.`
- **Setup did not finish:** `setup did not finish (see the message above). Fix what it reports and
  run the same command again to resume; nothing was upgraded or overwritten.` Setup's own message
  comes first. Setup refuses a container or WSL2 host with `Durmem must be installed on the host
  Linux system, not inside a container`, so run the installer on the host Linux system itself instead.
- **Installation applied but health failed:** Setup reports `installation was applied, but the health
  check did not pass`. Fix the reported problem, run `sudo durmem-admin health`, then rerun the
  installer. Do not treat the install as complete until the success line appears.
- **No final success line:** The pipeline may have received an empty or truncated script. Use the
  inspect-before-running steps above, and run the script only after its download succeeds.

### Check plugin downloads

The server also serves the coding-agent plugins that setup installs, as a Git repository at `https://durmem.mycompany.org/durmem-plugin.git`. It also keeps serving `loom-plugins.git`, the address computers set up earlier still use, until they run `durmem update` and `durmem setup`. To check that it is served, request its `info/refs` page with the `?service=git-upload-pack` query. The query is part of the URL: the same path without it returns 404.

**Run in your terminal on the computer you are connecting:**

```bash
curl -fsS 'https://durmem.mycompany.org/durmem-plugin.git/info/refs?service=git-upload-pack' -o /dev/null
```

The command succeeds when the server serves the plugins. If you have not added the server certificate to system trust, add `--cacert /absolute/path/cert.pem`. A 404 even with the query means the server has no plugin marketplace; this happens when the installed release does not include a plugins archive.

## Support

For problems and questions, open an issue at github.com/durmem/durmem/issues. Issues are public, so
leave out passwords, tokens and company data. Send security reports and private questions about your
order or payment to info@durmem.ai. If you need access to your company's own server, ask the person
who runs it.
