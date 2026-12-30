# Keep Kanban work safe with the Vault

<!-- loom-doc: slug=trust-and-vault; audience=both; section=kanban -->
When workers on several computers need an API key, you need a way to give it to them without
putting it in their shared assignments or conversations. The Vault stores an encrypted copy and
lets Fleet deliver it to the workers you configure.

This guide explains how that delivery works, then walks through it with a fake API key. You will
set the board’s Vault passphrase, save a credential profile and choose which workers receive it.
Finally, several workers will hash the fake value so you can check that they received the same
thing without printing it. The [Kanban overview](what-is-kanban.md) introduces the roles used here.

## Who can see what

Any worker connected to a Kanban store can read its KanbanTasks and messages, making those
records unsuitable for credentials. The Vault provides an encrypted channel for sharing secrets such as API
keys across the fleet. Computers need the board’s Vault passphrase to decrypt its saved credentials;
connecting to the Kanban store alone does not give them that passphrase.

## What the Vault does

There are three parts to delivering a credential.

First, choose a **Vault passphrase** for each Kanban board and enter that board’s passphrase
privately on each trusted computer that works with it. Those computers can then encrypt and decrypt
that board’s Vault content.

Next, you save the credentials in a named **profile**. An application secret profile holds one
or more `NAME=value` pairs, such as an API key under the name a program expects. You choose its
profile ID when saving it; `test-service` might hold the credentials for a test service.

Finally, you tell Fleet which workers should use that profile. This selection is called a
**profile assignment**. Saving `test-service` does not give it to every worker automatically:
you might assign it to test workers while giving release workers a different profile. The
coordinator records those choices in the Fleet settings.

When a worker starts its harness, its daemon decrypts the selected application profile in memory
and supplies the values as environment variables. The program can then use the API key without
the agent having to copy it from a conversation. A changed assignment takes effect when the
worker restarts.

The assignment controls what Fleet supplies by default, not what other passphrase holders can decrypt.
A board’s passphrase can decrypt all of that board’s credential profiles; it does not isolate profiles
from one another. A different passphrase for each board contains a leak to that board, even when
you reuse the same words. If existing boards still share the legacy key from before per-board
passphrases, rotate their passphrases and credentials to establish that isolation. Every computer
with a board’s passphrase can decrypt the profiles it can retrieve. Use this mechanism
among trusted computers; it is not a way to isolate secrets from an untrusted member of the fleet.

## Keep the Vault passphrase safe

Each board’s Fleet Vault passphrase is **push-only**: an existing holder deliberately gives it to another trusted
person or computer through a separate private channel, and you type it on every computer. A request posted to Kanban is not a reason to send
the passphrase. This prevents access to the Kanban store from becoming a way to obtain Vault credentials.

If a passphrase-holding computer is lost or compromised, stop using it and rotate the affected provider
credentials and the affected board’s passphrase. Removing its Fleet assignment alone cannot revoke a passphrase it already has.

The computers receiving credentials must be trusted. Fleet workers run unattended with
approval prompts disabled and can run commands as their operating-system user. Only connect
computers and repositories you trust with that access. The Vault protects credential delivery;
it does not restrict what a receiving worker can do. Output scrubbing reduces accidental leaks,
but a worker that can run code can still transform or disclose a secret. Workers sharing an
operating-system user can read that user’s Fleet folder and its board files. For separate
organizations on the same computer, use separate operating-system users for isolation.

## Which boards need a passphrase on this computer

Preflight and installation check each Fleet board listed in this user's `stores.toml`, including
practice boards such as `[demo]`. A passphrase belongs to the server address and store ID: two sections
pointing to the same board share one passphrase. If preflight names `[demo]`, enter that board's passphrase
on this computer. When the board still uses the legacy shared key and this computer has
that key, run:

```sh
durmem fleet --store demo key-migrate
```

Otherwise, run `durmem fleet --store demo key-install` and type the board's passphrase at the
prompt. For printed Windows vault commands, keep the store name and `stores.toml` path free of
dollar signs and backticks; PowerShell still interprets them inside double quotes. To leave a
board out of this computer's Fleet, back up `stores.toml` first, then remove its section. An older
error may show only a board hash and file path; rerun preflight with the updated CLI to see the
corresponding section names.

## Upgrade from the legacy shared key

On each trusted computer, sign in as the user who runs Fleet. For each existing board, copy the
legacy shared key file into that board once:

```sh
durmem fleet --store kanban key-migrate
```

Use each board’s store name in place of `kanban`. Migration keeps existing encrypted profiles
working, but the copied boards still share one secret. The install and Fleet status output reports
`uses_legacy_key_material` when the legacy file is available for comparison; an unknown value
means the legacy file is unavailable, not that the boards are distinct. Rotate each board’s passphrase and
provider credentials as described in [Change the Vault passphrase](#change-the-vault-passphrase),
and republish its profiles before restarting workers.
Until rotation is complete, a leaked legacy key can expose profiles on every board that used it.
Keep the legacy file private for recovery until all boards have completed rotation.

## Change the Vault passphrase

A board's passphrase protects every profile saved under it, so changing it needs the current
passphrase. On a computer that already holds the passphrase, `durmem fleet --store kanban
key-install --replace` and `key-create --replace` ask for the current passphrase first and refuse
anything else with `That passphrase does not open this board's profiles`, leaving the saved
passphrase untouched. The old passphrase stays as a backup in the Fleet folder. Both need an
interactive terminal; a script or an agent's shell is refused and nothing changes.

Once a board has saved profiles, `key-create` is refused with `This board already has a passphrase`,
because a new passphrase would leave every saved credential unreadable. Entering a different
passphrase on one computer does not re-encrypt the board's profiles, so every computer must keep
using the passphrase that opens them. A guided change of the passphrase for the whole board, which
re-encrypts every profile, comes in a later release.

When a passphrase-holding computer is lost or compromised, stop using it and rotate the affected
provider credentials with their providers: a former holder can still decrypt profiles it retained,
and only new credentials make the old ones unusable. Your coordinator can then publish the new
credentials as new profile revisions and update the Fleet settings.
## Try it with a fake key

We will give the fake value `not-a-real-key-1234` to your `palmerpenguins` workers as the
environment variable `DEMO_KEY`. Each worker will report its SHA-256 hash—a fixed-length digest
you can compare with your own calculation. Use only the fake value in this exercise.

If you completed [Manage Kanban fleet](connect-computers.md), the board’s passphrase is already entered;
continue at step 2. If you came here to set up the passphrase while connecting a computer, complete
step 1 first.

### 1. Set the board's Vault passphrase

A board passphrase belongs to its server address and store; if the board moves to a new address,
run `key-install` again for that address, or `key-migrate` if the board still uses the legacy
shared key. Each board needs its own passphrase, set on a trusted computer. Use the same passphrase on each
computer working with that board. For the `kanban` board, start with this command:

**Run in your terminal:**

```sh
durmem fleet --store kanban key-create
```

The command asks `Set a passphrase for board kanban` twice, showing a dot for each character
you type. Choose at least 12 characters you will remember, or press Enter at the first prompt to
be offered a passphrase of six random words; the command shows it once and asks you to type it
back to confirm you saved it. If an entry is too short or the two entries differ, the command
says why and asks again; the third refusal ends it with nothing saved. You can also skip this command: the first command that needs the
passphrase, such as `durmem residual install` or a `profile-put` command, asks for it at your
terminal when this computer has none. The passphrase stays with you: share it with each additional
trusted computer that will run Fleet workers through a separate private channel. It must never go
into a KanbanTask, message, chat transcript or command argument.

**Run in your terminal on each receiving worker computer:**

```sh
durmem fleet --store kanban key-install
```

The command asks `Vault passphrase for board kanban` once. If the board already has saved
profiles, the command checks the passphrase against one of them and stops with
`That passphrase does not open this board's profiles` before saving anything. Enter it as the
operating-system user that runs the workers; repeat for each board that user works with. On Linux
and macOS, the passphrase is kept in that board’s file in `${XDG_STATE_HOME:-~/.local/state}/loom-fleet`.
The command confirms installation without showing the passphrase.

#### On Windows

Sign in as the Windows user who runs the workers and run the same `key-install` command above.
Enter the board’s passphrase at the prompt. The confirmation appears in the terminal and the
board’s file is in `%LOCALAPPDATA%\Loom\Fleet`. Use separate Windows users for separate
organizations sharing a computer: processes under the same user can read that user’s Fleet folder.

After installation, no workers need to be running
yet. If you came from [Manage Kanban fleet](connect-computers.md#1-connect-a-trusted-computer),
the computer is now ready for the remaining connection and worker setup there. The exercise
below begins once those workers are running.

If this computer already holds the board's passphrase, `key-install` leaves it unchanged, prints a
one-line message to pass `--replace`, and exits with status 2; see
[Change the Vault passphrase](#change-the-vault-passphrase) before using `--replace`.

The current runtime requires this passphrase during residual preflight and installation even if you
have no credential profile to deliver. That is a current Fleet bootstrap restriction, not a need
to exchange an application secret for every job.

### 2. Store the fake key

This exercise needs at least two `palmerpenguins` workers ready on `[kanban]`; your coordinator
can confirm who is available. They may be on the same computer or different computers, as in
[Manage Kanban fleet](connect-computers.md).

The fake key will live in a profile named `demo-secrets`. Its save command runs on a trusted
computer with that board’s Vault passphrase. The CLI accepts `NAME=value` lines encoded as base64, so
the first step prepares that input. Base64 is not encryption; the save command encrypts the profile.

**Run in your terminal:**

```sh
printf 'DEMO_KEY=not-a-real-key-1234\n' | base64
```

On Windows, encode the same line in PowerShell instead:

**Run in your terminal:**

```powershell
[Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes("DEMO_KEY=not-a-real-key-1234`n"))
```

The same save command works on either operating system. Its prompt accepts the encoded
value from the previous command, showing a dot for each character:

**Run in your terminal:**

```sh
durmem fleet --store kanban profile-put-app-secrets --profile-id demo-secrets
```

The command should confirm that `demo-secrets` was stored. You can now refer to this profile by
name when asking the coordinator to give it to workers.

### 3. Assign the Vault profile to the workers

Your coordinator can now assign the saved profile to the `palmerpenguins` workers:

**Tell your coding agent:**

> Give my palmerpenguins workers the demo-secrets profile I just saved. Show me which workers
> will receive it, then apply it and check that they are ready to use it.

The coordinator finds the saved profile and handles the version and Fleet settings. You only
need its name and the workers you want to receive it. Once the coordinator confirms they are
ready, use the next steps to check that those workers received `DEMO_KEY`.

### 4. Work out the expected hash

A local hash gives you the expected result to compare with the workers' replies. The input is
the fake value `not-a-real-key-1234`, without a line ending:

**Run in your terminal:**

```sh
printf %s 'not-a-real-key-1234' | shasum -a 256
```

On Linux, `sha256sum` replaces `shasum -a 256` in that command.

On Windows, compute the same hash in PowerShell:

**Run in your terminal:**

```powershell
$demoBytes = [Text.Encoding]::UTF8.GetBytes('not-a-real-key-1234')
$demoHasher = [Security.Cryptography.SHA256]::Create()
[BitConverter]::ToString($demoHasher.ComputeHash($demoBytes)).Replace('-', '').ToLowerInvariant()
$demoHasher.Dispose()
```

The resulting 64-character digest is the value you will compare with the workers' reports.

### 5. Send one KanbanTask to every worker

The fleet can demonstrate delivery by having each worker calculate the same hash. A
[standing KanbanTask](what-is-kanban.md#run-limit) lets each suitable worker run the same
assignment once, including workers that join later. The coordinator owns the survey and ends
it when all the intended workers have replied.

**Tell your coding agent:**

> Ask every worker on [kanban] to hash the value of DEMO_KEY with SHA-256 and report its worker
> name and hash, or "missing" if it has no value. Use a standing KanbanTask and own the survey.
> Keep the value itself out of the reports.

The coordinator should show the published survey in your conversation. It names DEMO_KEY,
requests hashes rather than values, and allows one reply from each worker. A worker without the
profile reports "missing", making gaps in delivery visible too.

## Check that it worked

Once workers have submitted their results, the coordinator can collect them into one comparison:

**Tell your coding agent:**

> Collect the DEMO_KEY survey results. Which workers match this expected hash, and is anyone
> missing or different?

The request needs the expected hash you calculated in step 4.

The result table appears in your coordinator conversation, with a worker name and digest in each
reply. Every intended worker should match your calculation from step 4. A missing or different
result gives the coordinator a specific delivery problem to investigate.

Once the check is complete, the coordinator can end the survey and remove the fake profile
from workers that no longer need it.

## What next

[Maintain and troubleshoot Kanban](maintain-workers.md) covers adjusting the fleet and working
with the coordinator to resolve delivery or worker problems.
