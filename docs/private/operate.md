# Operate your private server

<!-- loom-doc: slug=operate; audience=both; section=private -->

**Private install:** This guide is for people who run their own Durmem server.
This guide shows you how to keep a private Durmem server healthy, back up its data, and manage
upgrades, keys, certificates, and user access. Run the `durmem-admin` commands on the server as its
operator.

## Check health

Start here when you want to confirm that the server is ready for your team. The operator command
checks setup health; the service manager shows whether the supporting processes are running.

**Run in your terminal on the server:**

```bash
sudo durmem-admin health
sudo systemctl status loom-web.service loom-cloud-provisioner.path loom-unlock.service
```

The health command prints each organization and exits non-zero if anything is red. The service
manager command shows whether the supporting processes are running.


## Remove an organization

Remove an organization and its data when its owner leaves or requests removal. Preview the
operation before running it: deletion is permanent.

**Run in your terminal on the server:**

```bash
sudo durmem-admin org delete --dry-run
```

Enter the owner's address at the prompt, then enter it again to confirm. Review the preview.
To remove the organization, run the following command and enter the same two answers:

```bash
sudo durmem-admin org delete
```

The command removes the organization's storage and registry entries, forgets its admin records,
and scrubs its request log and live request-spool data. Approval remains by default; add
`--with-whitelist` to remove it too. The command refuses protected organizations and a
confirmation that does not match. Status-only result entries, journal history, external backups,
and service-helper diagnostics remain subject to their own retention policies.
If a child registry entry has no parent handle, inspect the remaining data and remove the
registry debris by hand.

## Grow an organization's storage

Give an organization more room when its encrypted volume is nearly full. Choose a size at least
as large as the current image. The command stops the organization's running store processes while
it grows the volume, then restarts those processes.

**Run in your terminal on the server:**

```bash
sudo durmem-admin org resize ORGANIZATION_HANDLE --size 20G
```

Replace `ORGANIZATION_HANDLE` with the organization's handle and `20G` with the desired size.
For a child store, resize its parent organization. If the command reports a failure, follow its
recovery message before retrying.

## Move an organization

`durmem-admin org move <handle> --to <volume>` moves one organization's encrypted image to
another configured volume. It validates the destination, writes a move record, takes a durable hold, stops and quiesces
the organization, copies the encrypted image to the destination, verifies that copy
read-only, selects it, starts the org under the hold, probes readiness by writing one
`MoveProbe` record through the moved server, reading it back and retracting it, and then
clears the hold as the commit boundary. The retraction leaves one retracted `MoveProbe`
record in the org's root store history. The previous image is retained on
disk; keep it for 15 days. If the move stops before commit, the hold is retained and the
command prints the manual recovery commands; `--resume` continues a move from its recorded
phase.

If a move record is stuck or a hold is present, the command keeps the hold and prints
phase-aware steps: first confirm that no `move_org.sh` process is running for the handle and
that the record has not changed for several minutes, then reconcile
`readlink -f <data_dir>/orgs/<handle>/vol.img` against the record's `old_image` and `new_image`.
If the new image is selected, resume the move (`--resume`) or follow the printed rollback steps;
keep the hold until that recovery is complete. Never remove an image: when
`<data_dir>/orgs/<handle>/vol.img` is a regular file it already holds the original image and must be kept.

With the old image selected and no move running, start the organization's unit, then remove the
stale move record so `org move` can run again:

```bash
sudo systemctl start loom-org-<handle>.service
sudo rm -f <data_dir>/moves/<handle>.json
```

If the unit does not mount the volume, unlock it first with the installed platform-admin script:
`sudo /opt/loom/cloud/admin_unlock_org.sh <handle>`.
The private server installs this script at that full path; it is not a
`durmem-admin` subcommand.

Do not run these steps while a move is still running.

If a killed move or resize leaves a stale hold after recovery, run
`sudo durmem-admin org hold --clear <handle>`. It refuses while a move or resize for that
handle is running, or while an unfinished move record remains; finish the recorded move
with `--resume` first. Otherwise it clears the marker and reports the result, or reports
that no marker exists. The same checks apply to protected organizations; their data and
`.moving.lock` file are left intact.

After at least 15 days, remove the retained old image with:

```bash
sudo durmem-admin org cleanup <handle> --confirm
```

Without `--confirm` the command prints the file it would remove and deletes nothing. It
refuses while the old image is still the selected image, the organization unit is active,
the volume is unlocked, the handle is protected, or the move record is not committed. It
removes only that one recorded file; it never removes the organization directory.

## Restart and recover after a reboot

Restart the server machine and confirm that the same store still answers with its saved memories.

1. Before rebooting, use a connected coding agent to recall a fact you previously saved. Note the
   store name and the answer so you can repeat the same request afterward.

2. Reboot the server, then reconnect to its terminal.

   **Run in your terminal on the server:**

   ```bash
   sudo systemctl reboot
   ```

   For organization volumes with a platform key slot, no manual unlock is needed after a normal
   reboot. At boot, `loom-unlock.service` reads the root-only master key file named by
   `LOOM_MASTER_KEY_FILE` in `/etc/loom/unlock.env`. With the default setup, the key is
   `/etc/loom/keys/master.key`. The service opens and mounts those volumes without asking for a
   password. The store gateway, web service and request watchers start automatically. Organization
   store daemons start on the first request, rather than all starting at boot.

3. Wait for unlock to finish, then check the services and health.

   **Run in your terminal on the server:**

   ```bash
   sudo systemctl status loom-unlock.service loom-web.service loom-cloud-provisioner.path
   sudo durmem-admin health
   ```

   The services should be `active`; the `loom-cloud-provisioner.path` watcher should be
   `active (waiting)`, and the completed `loom-unlock.service` should be `active (exited)`.
   While unlock is `activating`, volume opening is still in progress. The unlock unit has a
   12-minute startup timeout. A healthy check exits successfully and reports each organization
   as serving or idle. An `idle` store daemon is normal: the next request starts it.

4. In your connected harness, repeat the recall request from step 1 against the same store.
   Confirm that the agent retrieves the saved fact. This checks your store through the client
   connection, in addition to the server health check.

5. If a volume stays locked, inspect the unlock journal. If it reports a missing or wrong master
   key file, follow [Recover the encryption key](#recover-the-encryption-key), then retry unlock.

   **Run in your terminal on the server:**

   ```bash
   sudo journalctl -u loom-unlock.service -b -n 100 --no-pager
   sudo systemctl restart loom-unlock.service
   ```

   Volumes marked owner-only have no platform key slot and are deliberately skipped by boot
   unlock. Owner-only volumes are unsupported on private servers, and there is no supported
   owner-key unlock command for them. The
   `sudo /opt/loom/cloud/admin_unlock_org.sh <handle>` command is for volumes with a
   platform-admin keyslot; it cannot unlock an owner-only volume. Restarting the unlock service
   does not open one.

6. If the web service or provisioner watcher is down after unlock succeeds, restart the
   server services and repeat the health and recall checks.

   **Run in your terminal on the server:**

   ```bash
   sudo durmem-admin server restart --config /etc/loom/install.json --apply
   sudo journalctl -u loom-web.service -u loom-cloud-provisioner.service -b -n 100 --no-pager
   ```

   A reboot does not recover a lost encryption key or restore application data from a backup.

## Stop and start the server

Stop the web service and the store gateway for maintenance, then start them again. Organization services start on demand and stop when idle, so `stop` does not stop them.

**Run in your terminal on the server:**

```bash
sudo durmem-admin server stop --config /etc/loom/install.json --apply
sudo durmem-admin server start --config /etc/loom/install.json --apply
sudo durmem-admin server status --config /etc/loom/install.json --apply
```

`stop` halts the provisioner watcher, the web service and the store gateway, then checks that the web service and the gateway are inactive. `start` starts the gateway, the web service and the store-gateway helper, waits for readiness, and starts the provisioner watcher again. Use `restart` to do both in one step.

## Read logs

Read recent web-service logs to see sign-in and management errors.

**Run in your terminal on the server:**

```bash
sudo journalctl -u loom-web.service -n 100 --no-pager
```

The command prints the latest 100 log lines.

To see how busy the coding hooks are and how often they must download a fresh index, grep the
server log for the hourly `hook_fn_counts` line:
`sudo journalctl --since -24h --no-pager | grep hook_fn_counts`.
`store_revision` counts hook change checks, `hook_index_snapshot` counts index downloads, and
`hook_index_content` counts content fetches; when snapshots stay far below revisions, the local
index is doing its job.

## Back up

Keep an encrypted-volume backup outside the server so a failure of the host does not also lose
your recovery copy. Also keep a copy of `/etc/loom/trial.toml` (the signed trial file) with your
backup; the server needs it after a restore. Before an upgrade, take a block-device or hypervisor
snapshot as well.

When nightly backups are enabled, the nightly run attempts one signed restore point for each store,
inside the encrypted volume: `point-YYYYMMDD.tar.gz` in `backups/` under the organization's data
directory (`backups/STORE_HANDLE/` for a store other than the organization's main store). The
nightly starts an idle organization when needed for a backup and leaves it running until its normal
idle timeout stops it. The points are signed with a key derived from the
server's master key. These points are separate from the off-server backup. When you upgrade from
an older release, Durmem ignores any `orgs.restore_signing` entry in `/etc/loom/install.json`.
Use `orgs.backups` to control the nightly timer.

To turn nightly backups on, set `"backups": true` in the `orgs` object of `/etc/loom/install.json`,
then re-run the [upgrade](#upgrade). Do not use `setup --config` for this.

**Run in your terminal on the server:**

```bash
sudo durmem-admin server upgrade --config /etc/loom/install.json
```

Run the `--apply` command it prints. When no newer release is out, the message says there is nothing
to do and prints the command that applies the running release again; run that one. Then see when the
next backup runs, or run one now and read its log:

**Run in your terminal on the server:**

```bash
systemctl list-timers loom-cloud-backup.timer
sudo systemctl start loom-cloud-backup.service
sudo journalctl -u loom-cloud-backup.service -n 20 --no-pager
```

While nightly backups are on (`orgs.backups` in `/etc/loom/install.json`), `durmem-admin health` is
red when a store that already holds data has no restore point from the last 36 hours; a new store has
36 hours to get its first one. Set `web.health_enabled` in the same file to run this check
periodically. For an email when it turns red, also set `web.support_email` and configure an email
sender.

Older releases wrote a `facts-YYYYMMDD.db` and a `rules-YYYYMMDD.tgz` file for each date instead.
Nothing reads those files any more, and the nightly run does not delete them to make room. Delete
them once a signed point exists.

When another backup or drill holds the backup lock, the run fails and writes no point.
A successful run does not prove that every store has a new point. The run exits successfully
without writing a point for a store when the
organization's volume is locked, when a paid move is in progress or unresolved, or when the store
has no database yet (a warning in the log). It logs `SKIPPED` for a store and
fails when the volume is too full for the point; the previous point is kept. A store whose database
is lost after a restore point was taken also fails the nightly run, and its points are kept. Check
the newest `point-*.tar.gz` for each store and read the run's log; do not rely on the service's exit
status alone.

To replace a store with a signed point, or with another signed backup of the same store, use
[Restore a store from a signed backup](#restore-a-store-from-a-signed-backup).

If an attested restore is interrupted before installation and stays in `verified`, it keeps
its job lock and staged plaintext. On the server, run `sudo durmem-admin org restore HANDLE --abort JOB_ID`,
using the store handle and operation ID reported by `org restore HANDLE --status JOB_ID`.
The root-only command aborts the transfer, releases the organization for another restore and prints
JSON naming the organization, store, job and payload files it removed. It leaves live data unchanged.
An `installing` job cannot be aborted: let it finish recovery from its receipt and check its status again.
A `verified` job holds an engine transfer, so the organization must be running for the abort to close it; if it is stopped, start it first, otherwise the abort refuses and changes nothing. This includes a `verified` job whose process stopped before the engine opened a transfer: the running organization confirms it holds no transfer for that store, and the abort then releases the job and removes its staged files. If the engine finds anything else in that store's transfer area, the abort refuses and changes nothing. A job still in `prepared` holds no engine transfer, so it aborts locally even while the organization is stopped and removes its staged files.

## Check a nightly restore point

Before relying on a nightly restore point, verify it with the server's signing key. The check
unpacks the point into scratch space inside the same encrypted volume, checks the database's
integrity, counts readable facts and removes the copy. The store stays online.

**Run in your terminal on the server:**

```bash
sudo durmem-admin org restore-check ORGANIZATION_HANDLE
```

The command checks the newest signed point. To check an exact date, add `--date YYYYMMDD`.
A successful check prints the date and the number of readable facts.

A successful check of a signed point proves that it is signed, readable and of a format this
server accepts, not that it will restore: the check does not compare the point's store instance,
types or rules with the live store's, and does not apply the restore's space limit.

## Restore a store from a signed backup

Store owners can use `durmem restore` on their own computer to restore an eligible store from
a downloaded backup. The server operator can still use `durmem-admin org restore` below.

`durmem-admin org restore` rolls a healthy store back to a signed backup of the same store. The
command checks the backup, installs it and reports the outcome, so you do not stop the store, copy
files or swap directories yourself. It does not repair a store whose database is missing,
unreadable or newly created, because it first reads the live database to confirm that the backup
belongs to it. For an organization's main store in that state, follow
[Recover the main store from a nightly restore point](#recover-the-main-store-from-a-nightly-restore-point).
The command works on the same server and does not replace the
off-server encrypted-volume backup: if the disk or volume is lost, the nightly points are lost too.

The backup is a signed archive of that store, in one of two forms:

- A nightly point, `point-YYYYMMDD.tar.gz`, in the store's `backups/` directory under
  `ORGANIZATION_DATA_DIR/orgs/ORGANIZATION_HANDLE/data/` (`ORGANIZATION_DATA_DIR` is
  `/srv/loom-cloud` unless `paths.data_dir` in `/etc/loom/install.json` says otherwise).
  `sudo durmem-admin user list` shows each organization's handle, and
  `sudo durmem-admin user show USER_EMAIL` lists its store handles under `handles`.
- A signed archive that the store's owner downloaded with `durmem backup`.

The file must be a regular file with a single link. Give the command the archive as it is; do not
unpack it.

**Run in your terminal on the server:**

```bash
sudo durmem-admin org restore STORE_HANDLE --from /path/to/backup-file
```

`STORE_HANDLE` is the store's handle; an organization's main store uses the organization handle.
Before it replaces anything, the command checks that:

- no other restore is active for the organization, and no earlier restore left evidence waiting to
  be resolved;
- the server has room for the restore, staying under 80 percent of the volume's capacity (the
  command never deletes backups to make room); if the organization volume needs more room, use
  `durmem-admin org resize ORGANIZATION_HANDLE --size SIZE`, then retry the restore; resizing briefly
  stops the organization's service and needs free disk space on the server;
- the archive has the expected members and was signed with this server's backup key, and its
  signature verifies;
- the archive belongs to this store and to the same instance of it that is live now, so a backup
  of a store that was later deleted and created again is refused;
- no promoted type has changed since the backup (otherwise the reason is
  `Restore refused: schema changed since the restore point (promoted types)`);
- no user types or rules file has changed since the backup, comments and formatting included
  (otherwise `Restore refused: schema changed since the restore point (user types or rules)`);
- the store's engine accepts the backup's contents.

If a check fails, the command prints `durmem-admin: REASON`, exits with status 2 and leaves the
live data unchanged. Otherwise it installs the backup and prints JSON with the job's
`operation_id` and its `outcome`. `completed` (exit status 0) means the backup is installed.
`rolled_back` (exit status 3) means the install did not finish and the previous store was put
back. Any other outcome, such as `in_progress` or `unknown`, exits with status 4: check it with
`sudo durmem-admin org restore STORE_HANDLE --status OPERATION_ID`. If the status shows the phase
`prepared` or `verified` and does not advance, cancel the job with `--abort`, as described under
[Back up](#back-up). A job that is installing cannot be aborted: wait for it to finish and check its
status again.

Afterwards, ask an agent to read a fact that was in the backup. Do not run
`org restore-complete` after this command: it belongs to the manual procedure
below, and when no recovery is paused it reports that there is nothing to complete.

## Recover the main store from a nightly restore point

Use a signed nightly point when the main store's database is missing, unreadable or newly
created. Build the replacement beside the live store, then swap it in by rename. Keep the old
store for rollback until you confirm the replacement works. If the disk or volume is lost,
use the off-server encrypted-volume backup.

`org restore-complete` checks and marks only the organization's main store.

Set the values the commands use. Replace `ORGANIZATION_HANDLE` with the organization's handle,
`YYYYMMDD` with the restore point's date and `/srv/loom-cloud` with your configured data
directory (`paths.data_dir`):

```bash
HANDLE=ORGANIZATION_HANDLE
DATE=YYYYMMDD
CLOUD=/srv/loom-cloud
DATA="$CLOUD/orgs/$HANDLE/data"
ORG_UID=$(sudo sed -n "s/^ORG_UID=//p" "$CLOUD/registry.d/$HANDLE.env" | tr -d "'")
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
```

1. Confirm that the point restores. Check the exact date and confirm the fact count is what you
   expect:

   ```bash
   sudo durmem-admin org restore-check "$HANDLE" --date "$DATE"
   ```

2. Pause all traffic to the organization and stop its store. The pause marker makes the server
   refuse every request for the organization and refuse to start its store until you remove it;
   without it the next request starts the store again in the middle of the swap. If the first command fails, a move
   or another recovery is already in progress: stop here.

   ```bash
   sudo sh -c "set -C; : > '$CLOUD/registry.d/$HANDLE.moving'"
   sudo chmod 644 "$CLOUD/registry.d/$HANDLE.moving"
   sudo sync -f "$CLOUD/registry.d"
   sudo systemctl stop "loom-org-$HANDLE.service"
   ```

3. Build the replacement beside the live store. Keep the existing root type source and take the
   database and any user files from the signed point you checked in step 1. The last command gives
   the replacement to the store's user.

   ```bash
   sudo cp -a "$DATA/store" "$DATA/store.restored-$STAMP"
   sudo sh -c "cd '$DATA/store.restored-$STAMP' && rm -rf users facts.db facts.db-wal facts.db-shm"
   sudo sh -c "tar -xzOf '$DATA/backups/point-$DATE.tar.gz' capsule.tar | tar -xf - -C '$DATA/store.restored-$STAMP' --exclude=manifest.json --exclude=declarations.json"
   sudo chown -R "$ORG_UID:$ORG_UID" "$DATA/store.restored-$STAMP"
   ```

4. Check the replacement before it goes live. The first command must print `ok`, and the second
   must print nothing:

   ```bash
   sudo sqlite3 "$DATA/store.restored-$STAMP/facts.db" "PRAGMA quick_check;"
   sudo find "$DATA/store.restored-$STAMP" ! -uid "$ORG_UID"
   ```

5. Swap the replacement in by rename. The old store stays beside it for rollback:

   ```bash
   sudo mv "$DATA/store" "$DATA/store.before-restore-$STAMP"
   sudo mv "$DATA/store.restored-$STAMP" "$DATA/store"
   sudo sync -f "$DATA"
   ```

   If the second command fails, put the old store back with
   `sudo mv "$DATA/store.before-restore-$STAMP" "$DATA/store"` and stop.

6. Mark the restore complete and resume traffic with one command. It refuses unless the pause is
   in place and the replacement is swapped in with every file owned by the store's user. It then
   starts the store while the pause still holds, marks the restore complete directly on the store,
   confirms the store's restore generation changed, and only then removes the pause. No request
   reaches the store before the mark, and connected clients reload what they cached from it. If
   any part fails, the command says why and the pause stays; fix the cause and run it again, or
   roll back. When no pause is armed, the command reports that traffic is not paused.

   ```bash
   sudo durmem-admin org restore-complete "$HANDLE"
   ```

7. Ask the agent to read a fact that was in the chosen point. If anything is wrong, roll back.

### Roll back a recovery

Put the old store back. If you opened a new terminal, set the values above again and set `STAMP`
to the suffix of the `store.before-restore-` directory. Pause traffic and stop the store as in
step 2, then swap the old store in:

```bash
sudo mv "$DATA/store" "$DATA/store.failed-$STAMP"
sudo mv "$DATA/store.before-restore-$STAMP" "$DATA/store"
sudo sync -f "$DATA"
```

Then run the command from step 6. The store's contents changed again, so it marks the restore
complete again and resumes traffic.

### Remove the old store

When you are satisfied with the recovered store, remove what the recovery left beside it. The old
store occupies space in the encrypted volume until you do:

```bash
sudo rm -rf "$DATA/store.before-restore-$STAMP" "$DATA/store.failed-$STAMP"
```

A protected organization (`loom` or the organization hosting the platform-admin store) must never
be replaced this way; the server's wipe and move tooling refuses protected identities, and this
recovery is a manual procedure with the same rule.

## Place new organizations on configured volumes

When the server has more than one configured volume root, set weights to choose where new
organizations are created. Use the exact host paths listed in `paths.volume_roots` in the
server's install configuration. The roots must still be mounted with their configured identities.

Each root under `paths.volume_roots` in `/etc/loom/install.json` is one object with its path and
its mount identity:

```json
"volume_roots": [
  {"path": "/srv/loom-volumes/fast", "mount_identity": "1c2d3e4f-5a6b-7c8d-9e0f-1a2b3c4d5e6f"}
]
```

`mount_identity` is the filesystem UUID, which `findmnt -o UUID,TARGET` prints. A disk identity
written as `MAJ:MIN`, such as `8:17`, is also accepted. You edit `install.json` by hand. New
roots take effect only after you apply the installed release again, which rewrites the provisioner
environment file; do this before the next command. Replace `INSTALLED_TAG` with the version that
`sudo durmem-admin --version` prints, with a `v` in front:

```bash
sudo durmem-admin server upgrade --config /etc/loom/install.json --release-tag INSTALLED_TAG --apply
```

**Run in your terminal on the private server:**

```sh
sudo durmem-admin placement set --volume /srv/loom-volumes/fast --weight 3 \
  --volume /srv/loom-volumes/archive --weight 1
```

Replace the example paths with configured roots. The command writes the placement policy and
confirms how many volumes it contains. A 3-to-1 weight gives the first volume three times as many
hash slots when the server places new organizations.

Each organization keeps the volume selected when it was created. Changing these weights affects
future organizations and does not move existing data.

## Upgrade

Preview an upgrade to the newest release.

**Run in your terminal on the server:**

```bash
sudo durmem-admin server upgrade --config /etc/loom/install.json
```

The preview shows the installed and the new version and changes nothing. Review it, then run the
command it prints last, which names that version and ends with `--apply`. If the newest version is
already installed, the command says so. A server whose `durmem-admin` is older than this asks once for
`--release-tag` and `--release-commit`; ask for both as described under
[Support](install-server.md#support). Run one host-pull upgrade at a time.
A successful upgrade also records the new release in the `release` block of `/etc/loom/install.json`.
The installed server uses the private download token saved during setup. An applied upgrade also tries
to refresh an order licence; if refresh fails, it prints a message and continues with the installed licence.
An upgrade does not renew an operator-issued trial file.
An upgrade also checks that SSH password sign-in is off on the server, as setup does. If it was turned
back on, the upgrade turns it off again, and it first needs a valid key in the `authorized_keys` of
the account you run it from; without one it stops with a warning and changes nothing.

If applying the upgrade stops with `incoming release reuses binary EARLIER_TAG+g..., which is not
installed`, check the installed admin with `sudo durmem-admin --version`. If its version predates the
release that added automatic downloads of missing reused binaries, ask for help
as described under [Support](install-server.md#support).

A current admin can also print this message when the configured path for the reused binary exists
but fails validation—for example, when its version directory or `bin` is a symlink, or
`bin/loom-server` is not a regular file. Check `paths.server_versions_root` in
`/etc/loom/install.json`, then check that the configured root, named binary directory, and its
`bin` are directories rather than symlinks, and that `bin/loom-server` is a regular file. An
upgrade will not repair an invalid path.

Rollback or re-application is unsupported for a web-only package whose descriptor does not
identify the reused binary. The
`durmem-admin server upgrade` command refuses it because its descriptor has `binary: null`
and cannot identify the reused binary, reporting “switch-release-symlink-atomic: older
web-only package does not identify its reused binary”. Apply a new release instead.

## Recover the encryption key

Keep the offline backup of the org master key (`/etc/loom/keys/master.key`, 32 bytes, printed after
install as a `loom-luks-key-v1:` line). To recover from key loss, use that backup. The
`recover-key --apply` command reads it from stdin; this Bash sequence collects the line without
echoing it before passing it to `durmem-admin`.

**Run in your Bash terminal on the server:**

```bash
read -r -s -p "Recovery key: " recovery_key
printf '\n'
sudo durmem-admin server recover-key --config /etc/loom/install.json --apply <<<"$recovery_key"
unset recovery_key
```

The recovery command tests the candidate key against the org volume before replacing the existing
key file.

## Rotate access keys

Rotate an organization's keys after confirming all server components support the rotation.

Replace `ORGANIZATION_HANDLE` with the handle shown in the store-management site. Rotate every store in the organization.

**Run in your terminal on the server:**

```bash
sudo durmem-admin org rotate-keys ORGANIZATION_HANDLE
```

To rotate only one child store, give its handle as the second positional argument.

**Run in your terminal on the server:**

```bash
sudo durmem-admin org rotate-keys ORGANIZATION_HANDLE STORE_HANDLE
```

The command invalidates old keys and returns a receipt; retrieve replacement keys through the site.

## Renew the certificate

The generated self-signed certificate is valid for 3650 days and is not renewed automatically. For direct HTTPS, renew a certificate for the same hostname and replace the PEM files named by `web.tls_cert_file` and `web.tls_key_file` in `/etc/loom/install.json`; keep the private key root-only. With reverse-proxy transport, renew the certificate on the proxy. Then restart and check the server:

**Run in your terminal on the server:**

```bash
sudo durmem-admin server restart --config /etc/loom/install.json --apply
sudo durmem-admin server status --config /etc/loom/install.json --apply
```

When a replacement self-signed certificate is used, give clients the new public certificate to trust.

## Install your licence

Your licence installs itself: the installer activates the order, installs the signed licence and fetches
the release in one step, so there is no fingerprint to copy, no confirmation code to type and no
licence file to download.

1. Buy on the order page. Each organization gets one 60-day free trial on its first self-host order:
   checkout collects your card, charges nothing for 60 days, and makes the first charge on day 60 (the plan price, annual or the
   first month). Later orders from the same organization are charged at purchase. Then choose **Create token** on the order. It is your one token, used both to
   download the server files and to activate the host. The token is shown
   once; save it. The licence is bound to the first host that activates it. The trial licence ends 60 days
   after purchase; like every licence it keeps working for a 30-day grace. After the first payment, a paid
   licence covers the paid period; the first monthly payment covers 365 days. A paid-at-purchase order covers 365 days from payment. Annual payments renew the
   paid period. If you cancel or the first charge fails, no paid licence is issued.
2. For a new server, follow [Install a private server](install-server.md): run its one command on
   the server and paste the token at the installer's hidden prompt.

Use a token file only when `durmem-admin` is already on the server and setup or an install stops
because a licence is required and none is installed:

1. Put the token in a root-only file (the token is never an argument on the command line):

   **Run in your terminal on the server:**

   ```bash
   sudo mkdir -p -m 755 /etc/loom
   sudo install -m 600 /dev/null /etc/loom/activation.token
   read -rs TOKEN && printf '%s' "$TOKEN" | tr -d '[:space:]' | sed 's/\.*$//' | sudo sh -c 'umask 077; tr -d "\n" > /etc/loom/activation.token'; unset TOKEN
   ```

   Paste or type the token and press Enter; terminal echo is off, so the token is not shown or kept
   on screen. The command removes whitespace and trailing full stops before saving it.

2. Set up the server with that file, then run the command that stopped again:

   **Run in your terminal on the server:**

   ```bash
   sudo durmem-admin setup --licence-token-file /etc/loom/activation.token
   ```

   On a terminal you may instead leave the flag out and paste the token at the hidden prompt. Setup
   validates the local settings before it reads the token. It then sends the token and this host's
   fingerprint once, installs the signed licence, and fetches the release with the same token. Setup waits up to 30 seconds for the signed licence. If activation is still
   pending, it stops without installing a licence; run the same command again later with the same token.
   Converting an existing trial install to a paid licence is not
   supported; install the paid licence on a new host or contact support at
   https://github.com/durmem/durmem/issues. Setup leaves the trial token untouched. This does not
   concern an order that starts with the free trial: refresh its licence on the same server, as below.

After the first payment, and after each annual renewal, fetch the current licence on the same server:

```bash
sudo durmem-admin server license refresh
```

This uses the root-only `/etc/loom/activation.token` kept during setup. An applied server upgrade also
tries the refresh; if it fails, the upgrade continues and the installed licence stays in place. Run the
command again after resolving the error. There is no automatic refresh timer.

`sudo durmem-admin server status --config /etc/loom/install.json --apply` shows the date the licence is valid to.

Without a refresh, a server installed in the free trial keeps its trial licence. That licence ends
60 days after purchase and works for 30 more days; then the server is read-only.

The licence is installed from the server's answer, checked first against the signing key and this
host's fingerprint. If the installer stops after activation (a busy lock, a disk error, a failed
download), run the same command again with the same token: it returns the same licence and the same
release access, any time before the licence ends. Download access lasts a few hours and is renewed
the same way. Activation and installation need a Linux host and root.

A licence file from an older order, which you downloaded from the account page, installs with
`sudo durmem-admin server license install license.toml`; the file is checked before it is written, and the
server picks it up within a minute.

An already activated host whose licence is installed and in force needs no token: setup accepts the
installed licence in place of a trial file. A licence for another host, one that has not started yet
and one past its 30-day grace are not accepted.

For a licence-required private install, each organization is configured to enforce the host licence.
If the licence is missing, invalid or expired, that organization runs read-only: reads, health,
version and stats remain available, while writes are refused. New organizations receive the
required setting when they are created. Setting up a licence-required server, or applying an upgrade
as described in [Upgrade](#upgrade), also sets `license_required = true` in each existing
organization's `server.toml`.

## Cancel your order

On the order page, choose **Cancel subscription**.

- In the free trial, nothing is charged.
- A paid annual order is not renewed.
- After the free trial, a monthly order runs for its 12 months and then ends by itself.

The server keeps working until the licence end date and for the 30-day grace after it. Then it is
read-only: you can read, but not write.

## Manage user accounts

Users create accounts by verifying their email with a one-time code and accepting the current
policies. With email off (the default) you give them the code; with email on it is emailed. Send new users the [client connection guide](connect-client.md).

### Sign up

How people get in depends on the email provider chosen at setup:

| | Email on (Resend) | Email off |
|---|---|---|
| Sign-up | Anyone can sign themselves up on the server's web page: they enter their email, get a code by email and accept the policies. No administrator step. | Nobody can sign up alone. Approve each address and deliver its first code through a trusted channel (below). |
| A fresh code | The person requests it on the web page. | Run `durmem-admin user code USER_EMAIL`. |

The sign-in and consent pages link to a terms page and a privacy page. They are yours if you gave
HTTPS URLs at setup; a blank answer links to the server's short built-in notices at `/legal/terms` and
`/legal/privacy`. To use your own later, set `web.terms_url` and `web.privacy_url` in
`/etc/loom/install.json`, then apply the installed release again. Replace `INSTALLED_TAG` with the
version that `sudo durmem-admin --version` prints, with a `v` in front:

```bash
sudo durmem-admin server upgrade --config /etc/loom/install.json --release-tag INSTALLED_TAG --apply
```

Email is off by default: turning it on needs a Resend account, an API key and a verified sender,
and without email you hand out the codes yourself. A successful signup creates the `[coding]`,
`[demo]`, and `[kanban]` stores. To switch later, see
[Change how sign-in codes are delivered](#change-how-sign-in-codes-are-delivered). Hosted free-plan limits are described in
[Quickstart](../guide/quickstart.md#hosted-free-plan); your private server's configured tier may
differ.

### Approve a person or issue a code

Replace `USER_EMAIL` with the teammate's exact email. Run on the server as root:

If the model weights are not already cached on the server, the first approval can download them.
Allow outbound access to `huggingface.co` so this initial download can complete.

**Run in your terminal on the server:**

```bash
sudo durmem-admin user approve USER_EMAIL
```

This approves the address and issues its first code. On a server with email off the code is an invite
that expires after seven days; the person chooses their own password at first sign-in. Running
`approve` again resets a forgotten password. Deliver the code through a trusted channel and treat an
unused one like a password; on a server with email on, a code expires after three days. If the web service
logs `password sign-in is unavailable` at start-up, its admin store client did not load: the password form is
not shown and an invite signs in without a password until that is fixed.

Before writing the whitelist mark, `approve` checks that the installed runtime, web service
identity, and protected session secret can issue the code. A preflight failure leaves the
address unchanged; fix the setup issue and retry `approve`. For an address already approved,
run `durmem-admin user code USER_EMAIL` after fixing the setup.

To issue a replacement code (their password is kept) for an already-approved address:

**Run in your terminal on the server:**

```bash
sudo durmem-admin user code USER_EMAIL
```

### Show or block an address

To inspect an address, run:

**Run in your terminal on the server:**

```bash
sudo durmem-admin user show USER_EMAIL
```

To end a person's access, first block their address:

**Run in your terminal on the server:**

```bash
sudo durmem-admin user deny USER_EMAIL
```

On the web the person then sees "We cannot open access for this account right now"; on the command
line they get a message that access was denied for the account. `deny` ends their website session
and stops new sign-ins. A computer they already set up keeps access until you replace the store keys.
Run `org rotate-keys` for each organization that owns a store the person uses: their own, listed first
under `handles` by `user show`, and that of anyone who shared a store with them:

**Run in your terminal on the server:**

```bash
sudo durmem-admin org rotate-keys ORGANIZATION_HANDLE
```

Everybody who uses such a store then has to connect again. To let the person in again, run
`sudo durmem-admin user approve USER_EMAIL`: it removes the denial, issues a new invite, and resets
their password.

To list every hosted organization with its owner email, created date, store slugs and
Tester/Whitelisted flags (read-only, no keys), run:

**Run in your terminal on the server:**

```bash
sudo durmem-admin user list
sudo durmem-admin user list --json
```

The server reports the address status. Use command help for other account actions.

### Change how sign-in codes are delivered

Setup records the choice in `/etc/loom/install.json` under `email`. The file must agree with itself:
`email.secret_file` must be absent when the provider is `none`, and present when it is `resend`.
Edit the file as root. The change takes effect with your next [upgrade](#upgrade) to a newer release,
which reads the file. Do not run `durmem-admin setup --config` for it: on the release that is already
running, setup refuses an email change.

**From email on to email off.** Replace the `email` object with `{"provider": "none"}`. Do not leave
`secret_file` in it. The old `/etc/loom/email.env` can stay on disk; nothing reads it. From then on
use `sudo durmem-admin user approve USER_EMAIL` and `user code USER_EMAIL`.

**From email off to email on.** First create `/etc/loom/email.env`, owned by root with mode `0600`,
holding two lines: `RESEND_API_KEY=` followed by your Resend API key, and `RESEND_FROM=` followed
by the verified sender address (for example `Durmem <durmem@mem.example.org>`). Do not put quotes
around either value. Then replace the `email` object with `{"secret_file": "/etc/loom/email.env"}`
(`"provider": "resend"` may be added; it is the default). Setup refuses the file if it is missing, is
a symlink, has another owner or mode, or defines `LOOM_PUBLIC_SITE` or `LOOM_WEB_SUPPORT_EMAIL`.

## Run on a small host

Each organization's encrypted volume unlocks with a key slot. A volume created by an earlier release can still use the memory-heavy Argon2 key derivation; new volumes use PBKDF2 with 1000 iterations, which needs little memory. When the server unlocks a volume with its platform key slot, it converts that slot to PBKDF2 once, after the unlock succeeds. If the conversion fails, the unlock prints `keyslot KDF migration failed; leaving the volume open` and the volume stays open.

Two limits apply:

- Conversion needs one successful unlock with the old Argon2 slot. A host too small for even one Argon2 unlock cannot convert itself. Convert before you move the server to a smaller host, or give the host temporary memory, such as a swap file, for one unlock and remove it afterward.
- If `cryptsetup --version` reports a version older than 2.4, the unlock prints `could not inspect unlocked keyslot KDF; leaving the volume open` each time and never converts the slot. The volume still opens.

## If something goes wrong

For service failures, use `systemctl` and the web journal above.

## Remove the server

Removing the server deletes every account and every memory on it. First keep what you may need
again: the [master key backup](install-server.md#2-back-up-the-master-key-and-share-the-certificate),
and a copy of `/etc/loom` and of the data directory taken after step 2. The data directory is
`/srv/loom-cloud` unless `paths.data_dir` in `/etc/loom/install.json` says otherwise; if
`sudo durmem-admin volume list` shows further volume roots, copy their `orgs` directories too. Store
backups alone are not enough: they restore only on this server, into the store they came from.

**Run in your terminal on the server, in this order:**

1. Stop the services and timers.

   ```bash
   sudo systemctl stop 'loom-*'
   ```

2. Unmount and close the encrypted volumes. Continue only when `ls /dev/mapper/loom-*` finds nothing:
   a volume that is still open would be deleted without a usable copy.

   ```bash
   for volume in /dev/mapper/loom-*; do
     [ -e "$volume" ] || continue
     sudo umount "$volume" && sudo cryptsetup close "${volume##*/}"
   done
   ```

   Make the copies named above now.

3. Delete the service definitions and container images.

   ```bash
   sudo rm -rf /etc/systemd/system/loom-* /etc/systemd/system/*.wants/loom-* /etc/containers/systemd/loom-*
   sudo systemctl daemon-reload
   sudo systemctl reset-failed 'loom-*'
   sudo podman images --format '{{.Repository}}:{{.Tag}}' | grep '^localhost/loom-' | xargs -r sudo podman rmi -f
   ```

4. Delete the program files, then the data and the keys. This cannot be undone. If your data directory
   is not `/srv/loom-cloud`, delete it too, but only if nothing else is stored there; otherwise delete
   what Durmem created in it, above all `orgs`, `registry.d` and `admin-keys`. In each further volume
   root, delete only the `orgs` directory.

   ```bash
   sudo rm -rf /opt/loom /var/lib/loom /var/lib/loom-release /var/lib/loom-cloud-alert-check /usr/local/sbin/durmem-admin /etc/sudoers.d/loom-cloud-broker
   sudo rm -rf /srv/loom-cloud /etc/loom
   sudo userdel loom
   sudo userdel loom-broker
   ```

The installed host packages and any `/etc/hosts` line stay. So does
`/etc/ssh/sshd_config.d/00-durmem-key-only.conf`, which keeps SSH password sign-in off; delete it and
reload SSH if you want password sign-in back.
