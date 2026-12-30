# Add a computer to a Kanban board

<!-- loom-doc: slug=add-computer; audience=both; section=kanban -->
Connect a trusted computer to your existing Kanban board so its workers can help with your
project. You will install Durmem and a coding harness, enter the board's Vault passphrase,
and start the Fleet background program. Then your coordinator can assign work to the computer.

These steps run on the computer you are adding, under the operating-system user who will run
workers. Keep your coordinator conversation open on your existing computer. This guide uses
`[kanban]` as the board's local store name; replace `kanban` in commands and prompts with the
name configured on the new computer if yours differs.

## 1. Install and connect

Install Git and the harnesses you want workers to use: Claude Code, Codex or OpenCode. Sign in
to each selected harness or arrange its credentials using
[Set up worker authentication](connect-computers.md#set-up-worker-authentication). API-key
use may be billed separately by the provider. Workers run unattended as this operating-system
user, so connect only computers and repositories you trust.

Follow [Quickstart](../guide/quickstart.md#1-install-durmem) to install Durmem and run
`durmem setup`. It includes the macOS and Linux installer, the Windows PowerShell installer,
and setup for your chosen harness. On Windows, open a new Command Prompt or PowerShell window
after installation before running the commands below. For a private server, use the private
client instructions linked from Quickstart.

List the stores available on this computer. **Run in your terminal:**

```sh
durmem list_stores
```

Confirm the list includes the section for your shared board. A section name is local to this
computer; two sections that point to the same server and store refer to the same board. If the
store has not yet been made a Kanban board, follow
[Turn a store into a Kanban store](../guide/manage-stores.md#turn-a-store-into-a-kanban-store)
with your coordinator before continuing. The computer can join without any Fleet settings: the
residual you start in step 3 sets up the board's Fleet records itself when it first reconciles
the board. Your coordinator publishes Fleet settings later, to assign workers. Neither step
initializes Kanban for the store.

## 2. Enter the board's Vault passphrase

Fleet needs the board's Vault passphrase on this computer even when no application credential
profile is planned. The passphrase belongs to the server and store, not just the local section
name. Aliases of the same board share a passphrase; distinct boards need their own. See
[which boards need a passphrase](trust-and-vault.md#which-boards-need-a-passphrase-on-this-computer)
if you run the residual for more than one board.

If this user already has the legacy shared Fleet key and the board still uses it, copy it into
the board. **Run in your terminal:**

```sh
durmem fleet --store kanban key-migrate
```

Otherwise, get the board's passphrase from a trusted holder through a separate private channel.
You can type it now with the command below, or skip this command: step 3 asks for it when this
computer has none. **Run in your terminal:**

```sh
durmem fleet --store kanban key-install
```

Type the passphrase at the prompt, where each character shows as a dot, never in a command or
Kanban message. If it does not open the board's saved profiles, the command says so and saves
nothing. The passphrase is entered on every computer and never sent over the board. For private
transfer, legacy-key migration and changing a passphrase, follow the
[Vault guide](trust-and-vault.md#keep-the-vault-passphrase-safe). On Windows, each Windows user
who runs Fleet enters the passphrase for that user's Fleet folder.

## 3. Start the Fleet residual

The **residual** is the background program that receives Fleet settings and runs workers on
this computer. If Fleet settings already exist, installation can start, stop or update workers
on its first reconciliation. Use an interactive terminal: Command Prompt or PowerShell on
Windows, or your terminal on macOS or Linux.

**Run in your terminal on the computer being connected:**

```sh
durmem residual --store kanban preflight
durmem residual --store kanban install
durmem residual --store kanban status
```

`--store kanban` limits the residual to this board; without it, the residual works every board
in `stores.toml` and needs each board's Vault passphrase. If this computer has no passphrase for
the board, `install` asks for it at the terminal, where each character shows as a dot; preflight
and status never ask and print the command to run instead. Preflight checks the board's Vault passphrase, the
residual's dependencies and, on Linux, that cron is available. It prints
`Fleet residual preflight: OK` when they pass; resolve anything it reports before continuing.
Installation then checks that each harness your Fleet settings place on this computer can sign
in, and offers the sign-in when one is missing. With no settings published yet there is nothing
to check. Installation creates the schedule and starts the residual. In status, check
`schedule_installed` is `true`, `pid` is present, and
`vault_key_installed` is `true` for the board. On Windows the user must be signed in for
scheduled workers to run. For more details, see
[Run preflight and install the residual](connect-computers.md#run-preflight-and-install-the-residual).

## 4. Ask the coordinator to use the computer

Copy the `host_id` from the status output to your coordinator conversation on the existing
computer. It identifies the new computer without sharing the Vault passphrase.

**Tell your coding agent:**

> Check that this computer has joined [kanban]. Use this host ID to add a worker for my
> palmerpenguins repository, and tell me when the worker is ready.

Include the host ID with your request. The coordinator checks the computer's report and manages
the worker settings. See [Manage Kanban fleet](connect-computers.md) for the full walkthrough
and [Maintain and troubleshoot Kanban](maintain-workers.md) if the computer does not join.
