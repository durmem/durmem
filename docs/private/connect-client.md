# Connect a computer to your private server

<!-- loom-doc: slug=connect-client; audience=both; section=private -->
This guide shows you how to connect a computer to your team's private Durmem server at
`<servername>`. You will install the client, sign in, connect your harness, and check that you can
save and retrieve memories from the server.

On durmem.ai or in a source copy, replace `<servername>` with the hostname your administrator gave
you. The private website fills it in from its configured hostname. Keep using that server for
setup, stores and the memory checks below.

Store connections normally use the server's gateway on port `7443`. If direct TCP is blocked,
Durmem can use the HTTPS proxy supplied by your environment: it tries HTTP CONNECT to the
gateway first, then a secure WebSocket connection to the server's saved HTTPS origin (usually
port `443`) when CONNECT is refused or does not reach the data service. The server must support
this fallback. `NO_PROXY` exclusions apply to the configured data endpoint, and an explicit
`socks_proxy` setting takes precedence. See
[Troubleshooting](../reference/troubleshooting.md#sign-in-works-but-durmem-cannot-reach-your-stores-sandboxed-or-proxy-only-networks)
for proxy settings and errors.

## Trust the server certificate

Your computer needs to recognize the private server's certificate before it downloads or sends
anything to that server. If a public certificate authority issued it, verify that the hostname
matches and that your computer trusts the issuer. For setup's self-signed certificate, ask the
administrator to send the public `/etc/loom/tls/cert.pem` through a trusted channel and verify its
fingerprint with them. Never copy `/etc/loom/tls/key.pem`. Add the certificate to system trust
before using the server-hosted installer, which makes additional HTTPS requests.

On macOS or Linux, you can compare the received file's SHA-256 fingerprint with the one your
administrator read on the server:

**Run in your terminal on the computer you are connecting:**

```sh
openssl x509 -in /absolute/path/cert.pem -noout -fingerprint -sha256
```

For example, on Debian or Ubuntu, replace the path with the received certificate:

**Run in your terminal on the computer you are connecting:**

```sh
sudo install -m 0644 /absolute/path/cert.pem /usr/local/share/ca-certificates/durmem-private.crt
sudo update-ca-certificates
```

Chromium and Chrome on Linux keep their own certificate list. To open the server's website in them, go
to `chrome://settings/certificates` in the browser and import the certificate as a trusted one there.

On macOS, add the received certificate to the system keychain:

**Run in your terminal on the computer you are connecting:**

```sh
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain /absolute/path/cert.pem
```

On Windows, import the public certificate into the Trusted Root Certification Authorities store
using an administrator PowerShell, replacing the path:

```powershell
Import-Certificate -FilePath 'C:\Users\you\certs\cert.pem' -CertStoreLocation Cert:\LocalMachine\Root
```

Use a hostname listed on the certificate. If your server uses a private CA, pass its absolute path
with `--ca-file` during setup or login when that CA is not already trusted by the CLI.

Share only the public certificate, never the server's `key.pem`. Keep certificate verification
enabled when downloading and connecting.

## Install the client

The computer needs internet access for its first client install, including access to GitHub and
its download hosts. The installer downloads a checksum-verified copy of `uv` and the Python
dependencies it needs.

On macOS and Linux, the installer needs Python 3, `curl`, `tar`, and `sha256sum` or `shasum`
already on the computer you are connecting. On Windows it needs only `tar` in PowerShell; the
installer provides its own Python.

Before installing on Windows, run `tar --version` in PowerShell and check that it prints a
version. Windows 10 1803 and later include `C:\Windows\System32\tar.exe`. If the command is not
found, make sure `C:\Windows\System32` is on PATH; if `tar.exe` is missing, update Windows.
Open a new PowerShell window and retry the check before installing.

**Run in your terminal on the computer you are connecting** (macOS or Linux):

```sh
curl -fsSL https://<servername>/.well-known/cli/install.sh | sh
```

**Run in your terminal on the computer you are connecting** (PowerShell on Windows):

```powershell
irm https://<servername>/.well-known/cli/install.ps1 | iex
```

If the server uses a self-signed certificate, first add the certificate to the computer's trusted
certificates, as shown above; then run the command for your system. Use the same certificate with
`durmem setup --ca-file` below.

Follow the installer's PATH instructions, then check the installed version with `durmem --version`.

Durmem's background hooks and Fleet run without opening console windows on Windows.

On Windows, open a new terminal after installation. If PowerShell still says `durmem` is not
recognized, use its full path:

**Run in your terminal on the computer you are connecting** (PowerShell on Windows):

```powershell
& "$HOME\.loom\bin\durmem.cmd" --version
```

## Sign in and connect stores

By default, a private server does not send sign-in emails: ask your administrator to approve your
email address and give you an invite code, and have that code ready before starting setup below. You
choose your own password the first time you sign in; after that, setup asks for your email and password
and no code is needed. Update the Durmem CLI first: an older CLI cannot set a password and would use up
the invite, so your administrator would have to issue a new one.
A server that limits access to approved addresses needs the same step. If your administrator set the
server up with email (Resend), setup emails you the code instead and no approval is needed.

Install and sign in to your harness—Claude Code, Codex, or OpenCode—first. Setup connects your stores
and configures the harness to use them. It first asks `Select your harness:` and lists what it
detected; press Enter for all listed harnesses, or enter the names to select. Enter your email, then
type `I agree` when prompted to accept the server's Privacy Policy and Terms of Service. This consent
prompt appears only when your acceptance is not already current. At `Verification code (hidden):`,
paste the code from your email or your administrator and press Enter. The code does not appear as
you type it. On a server with email off, setup instead asks `Password (hidden), or press Enter to use an invite
code:`. Type your password, or press Enter. The first time, setup then asks `Invite code from your administrator
(hidden):`, `Choose a password, at least 12 characters (hidden):` and `Type it again (hidden):`.

**Codex users only** (Claude Code and OpenCode readers: skip this check). Setup configures Codex through
the `codex` command, so confirm you have it before you start.

**Run in your terminal:**

```sh
codex --version
```

Continue only if this prints a version. If it does not, install the Codex command-line tool from
[github.com/openai/codex](https://github.com/openai/codex); the ChatGPT desktop app alone is not enough.
Then open a new terminal and run the check again.

**Run in your terminal on the computer you are connecting** (macOS or Linux):

```sh
durmem setup --base https://<servername> --ca-file /absolute/path/cert.pem
```

**Run in your terminal on the computer you are connecting** (PowerShell on Windows). Single quotes keep a path with spaces together:

```powershell
durmem setup --base https://<servername> --ca-file 'C:\Users\you\certs\cert.pem'
```

If PowerShell cannot find `durmem`, run the same setup by its full path. Replace `<servername>`
and the certificate path with your own values:

**Run in your terminal on the computer you are connecting** (PowerShell on Windows):

```powershell
& "$HOME\.loom\bin\durmem.cmd" setup --base https://<servername> --ca-file 'C:\Users\you\certs\cert.pem'
```

If the certificate is already in system trust, omit `--ca-file`. To connect stores without
configuring a harness:

**Run in your terminal on the computer you are connecting:**

```sh
durmem login --base https://<servername> --ca-file /absolute/path/cert.pem
```

The selected server's stores are connected on this computer. For the file Durmem uses to manage local connections, see [The stores.toml reference](../reference/stores-toml.md).

## Check the agent connection

Restart your harness as setup instructs. Follow the
[Quickstart connection checks](../guide/quickstart.md#verify-the-harness-connection): the MCP connection
is `durmem` and the Claude Code or Codex plugin is `loom@durmem`.

**Run in your terminal:**

```sh
durmem list_stores
```

Check that the expected store names are listed after signing in to your private server. Ask your
administrator if `[demo]` is missing; do not switch to the hosted service to finish the exercise.

## Save and recall on this server

Open your project, then continue at [Quickstart's project step](../guide/quickstart.md#3-open-the-palmerpenguins-project-in-your-harness).
Use the prompt in [Quickstart's reviewed import step](../guide/quickstart.md#import-existing-project-instructions),
adding "in [demo] on this private server".

Approve only the proposals you want, then keep their returned references for the next check.

**Check:** Complete Quickstart's save and fresh-session recall using the same private server,
account, `[demo]` store and project. Compare the saved and recalled memory references. This checks
that both sessions read the same saved memories from your private server.

## If something goes wrong

If the certificate is not trusted, install it into system trust or confirm the certificate path and hostname with your administrator.
If sign-in reports `that code or link is not valid`, request a new code or ask your administrator
for one, then run setup again. If it reports `that email or password is not correct`, try again, or ask
your administrator to run `user approve` for a new invite. After five wrong passwords it reports
`Too many wrong attempts`; wait five minutes or ask for a new invite. If it reports
`Too many sign-in code requests`, wait five minutes before trying again.

## Next

Continue with [Durmem data types for coding agents](../tutorials/data-types-for-coding-agents.md)
to save different kinds of project knowledge and connect related work.
