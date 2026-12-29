# BACKUP.md — snapshots, the restore drill, and the alarm

Beta users' vaults live **only** in R2. This is the backup.

The rule this file exists to enforce: **a backup that has never been restored is not a backup.**
The snapshot is only the input; [the drill](#the-drill) is the deliverable.

## Commands

| Command | What it does |
|---|---|
| `npm run vault:snapshot` | Snapshot the live store + D1 → `health-vault-backup`, verify it, prune to 30 |
| `npm run vault:snapshot -- --dry-run` | List and classify only; writes nothing |
| `npm run vault:restore` | Restore the newest snapshot to a scratch prefix and open every vault |
| `npm run vault:restore -- --keep-scratch` | …and leave the restored objects in R2 to inspect |
| `npm run vault:snapshot:check` | Is a fresh snapshot present? Non-zero if not (also run by `npm run doctor`) |
| `npm run vault:rotate` | Report which accounts still hold a seeded password (read-only) |

All of them need `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID`; the restore drill also needs
`ORG_KEY_PASSPHRASE`. All three are local credential files loaded by `scripts/load-creds.ts`
(not committed in this repo).

## What a snapshot contains

`{bucket}/stores/{store}/snapshots/{id}/`, where `{id}` is a UTC timestamp (`2026-08-09T03-15-00Z`)
and `{bucket}` is this worktree's R2 bucket plus `-backup` (dev → `health-vault-backup`, prod →
`health-vault-prod-backup`):

```
d1/health-identity-dev.sql    full D1 export — the authoritative restore artifact
d1/health-identity-dev.json   the same rows as JSON (BLOBs hex-encoded) — what the drill reads
r2/{store}/data-{id}.enc      vault ciphertext, object for object
r2/{store}/chat-{id}.enc      chat history
r2/{store}/raw/{id}/{file}    original uploads — sealed since 2026-11-02 (see Residue below)
logs.ndjson                   the audit trail, one line per event object
manifest.json                 every key, size and sha256 + the D1 row counts
```

Plus `stores/{store}/manifests/{id}.json` (a copy, so listing snapshots is cheap) and
`stores/{store}/latest.json` (the pointer the freshness alarm reads).

**Everything is keyed by the source store, and that is load-bearing.** Snapshot ids are
timestamps, so before this, two stores backed up into one bucket collided on the same manifest key —
and retention, which listed `manifests/` globally and deleted everything past `--keep`, would have
deleted prod's first-ever backup on dev's next nightly. `latest.json` was global too, so the
freshness alarm reported green for a store that had never been snapshotted. `prune`, `listSnapshotIds`
and `checkFreshness` are all store-scoped now, and `tests/unit/vault-snapshot-retention.test.ts`
puts two stores in one bucket and asserts neither touches the other.

This layout change **restarts the retention lineage**: objects still sitting at the old unprefixed
`snapshots/`, `manifests/` and `latest.json` are no longer read or pruned by this code. They are
orphaned, not deleted — delete them by hand once a new snapshot exists. Until that first new run,
`npm run vault:snapshot:check` will correctly report that no snapshot has ever completed for this
store.

Two deliberate choices:

- **D1 is not optional.** `vault_envelopes.wrapped_dek` holds the wrapped DEK for every vault; an
  R2-only backup restores ciphertext nobody can open. It is also snapshotted **first**, so a
  wrangler failure costs seconds rather than the seven minutes the R2 copy takes.
- **The audit trail is bundled**, not copied object-for-object. It is ~1200 tiny objects and growing;
  individually they would dominate the API rate limit nightly and make pruning one snapshot ~1200
  deletes. Each entry's bytes are sha256-checked before and after bundling.

An unrecognised key shape under the store prefix is a **hard failure**, not a skip
(`classifyKey()` in `scripts/vault-sync.ts`) — a new key class added to `storeKey()` elsewhere
cannot silently fall out of the backup.

## The drill

```
npm run vault:restore
```

1. Reads the snapshot manifest and restores every non-log object into a **scratch** store prefix
   (`restore-{id}`) in the live bucket — never over `dev`/`prod`, which is refused outright.
2. Checks each restored object's sha256 against the manifest.
3. Reads `vaults` + `vault_envelopes` **from the snapshot's D1 dump, not from live D1**, finds the
   org principal by matching `records/org-key.json` against the restored `public_keys`, and opens
   every registered vault: HD1 magic → unwrap DEK → decrypt → parse.
4. Deletes the scratch prefix (pass `--keep-scratch` to keep it).

**Pass condition: every vault the org holds an envelope for opens.** A vault the org has *no* envelope
for is verified to the byte (digest, HD1 magic, correct key) and reported as `bytes-only` — that is the
intended key custody, not a backup defect: only the account holder's client can decrypt it, and only
they can ever grant anyone else that ability (see `AUTH.md` for the org recovery envelope model).
Vault blobs with no `vaults` row at all are listed separately — nothing registers them.

Because it restores to a scratch prefix, this is safe to run any day, which is the point: an
emergency-only procedure is one nobody has tested.

## Retention and the alarm

Retention is **30 snapshots**, pruned oldest-first at the end of each run. A snapshot directory with
no manifest is an aborted run; it is swept after a 6-hour grace window so a partial run can't
accumulate forever.

The schedule is **`.github/workflows/snapshot.yml`**, daily at 03:15 UTC, one job per store
(`prod` and `dev`). It runs `vault:snapshot` and then, separately, `vault:snapshot:check` — the
second is what catches a run that exits 0 having written nothing.

Dispatch one by hand from the Actions tab, choosing the store and optionally the retention window.

```bash
gh workflow run snapshot.yml -f store=prod
```

**It used to be a macOS LaunchAgent on one laptop.** That was always the known weakness
— no snapshot happens while a machine is off — and retiring the self-hosted CI
runner from that same Mac made it worse, so the laptop stopped being part of any other pipeline and nothing
noticed when it was off, while remaining the only host of the only scheduled backup this project
has. The LaunchAgent and its plist are gone; the schedule now runs where nothing depends on a lid
being open.

`scripts/snapshot-cron.sh` is **kept and still works** — `bash scripts/snapshot-cron.sh` is the
by-hand and recovery path, with its own `scripts/lock.sh` lock and its own macOS notification.
Deleting it would remove the only path that does not depend on GitHub being reachable.

A silent cron is indistinguishable from no backup, so failure stays loud. On the hosted schedule the
alarm is the **job going red** — a runner cannot post a macOS notification, and that is the same
posture `tip-watch.yml` takes: absence is the failure mode. Do not soften it with
`continue-on-error`. The hand-run script keeps its notification and its dated log under `.snapshot/`
(gitignored).

**That alarm is for a run that happened, and a job that does not run is never red.** No step
executes, nothing exits non-zero, and `notify-failure` carries
`if: always() && contains(needs.*.result, 'failure')` — the same precondition one level up. So a
stopped schedule reads, from inside this repository, exactly like a healthy one. The paragraph above
is true about what the alarm *is* and silent about the one thing it cannot see.

**What covers that is deliberately outside this repository**, because a checker running inside the
workflow it checks shares its subject's failure mode. Two mechanisms do, and **neither of them
measures "the job ran"** — which is why both are named here with what they actually measure:

| | Subject | Arms at | Reaches a person | Worst case |
|---|---|---|---|---|
| `infra/factory/vault-watch.sh` (`promontory-studio/plover-context`) | asks **Cloudflare** whether a fresh object exists in R2 — not GitHub, and not this workflow | the newest snapshot older than **36 h** (`vault-dr-check.sh`, matching this app's own `scripts/vault-snapshot-check.ts` `DEFAULT_MAX_AGE_HOURS` so the two cannot disagree) | the **daily** `plover-dr-digest` reading, as the `snapshot current` verdict | **~2½ days** |
| `scripts/gh-estate-apply.sh`'s `check_schedule` (same repository) | asks **GitHub** whether this cron is still firing — the only one of the two that looks at the schedule itself | the last scheduled run older than **twice the cron's own interval**, i.e. 48 h for this daily one | the **weekly** `estate.yml` run, red, which opens an issue through `notify-failure` | **~9 days** |

Both figures are derived rather than chosen, and the derivation is the part worth keeping:

- **~2½ days.** A snapshot lands at T and the schedule then stops. The hourly desk reading
  (`plover-vault-watch.timer`, `*-*-* *:25:00`) leaves the receipt at most **1 h** behind R2's truth;
  the judge turns red once the newest object passes **36 h**; the digest
  (`plover-dr-digest.timer`, `OnUnitActiveSec=1d`, `AccuracySec=30min`) surfaces that verdict up to
  **24½ h** later. 36 + 1 + 24.5 ≈ **61½ hours**.
- **~9 days.** `check_schedule` reads this workflow's own first `cron:` expression, takes its
  interval (24 h), doubles it with a 6 h floor — *"GitHub drops and delays scheduled runs under
  load, so twice an hourly interval is noise"* — and notes when the last scheduled run is older than
  the result. So it arms at **48 h** and is asked only on `estate.yml`'s weekly Monday schedule, up
  to **168 h** later. 48 + 168 = **216 hours**, and GitHub's own delay on *that* schedule widens it
  rather than narrowing it.

Neither mechanism is this repository's to fix or to depend on, and the asymmetry is the point: the
fast one never looks at the schedule, and the one that does is asked weekly.

Two runs of the snapshot never overlap. On CI that is `concurrency: snapshot-{store}` with
`cancel-in-progress: false`; by hand it is `scripts/lock.sh`'s per-store lock. Both exist for the
same reason: the retention prune lists snapshots and then deletes what it listed, so a second run
finishing inside that window is deleted by a decision made before it existed. A blocked hand-run
logs and exits 0 rather than paging. `npm run d1:migrate:remote` takes the same kind of lock, keyed
by database name.

Independently of the job, `npm run vault:snapshot:check` fails when the newest snapshot is older
than 36 hours — and `npm run doctor` runs it, so a dead schedule surfaces in the ordinary dev loop
rather than the next incident. (`doctor:prod` skips it with a stated reason: `scripts/target.ts`
refuses when `STORE_PREFIX` and the checkout's `wrangler.jsonc` disagree, so prod's freshness is
asked from a `main` checkout.) That second, independent path is unchanged by the move and is the
reason a missed red job is not a silent failure.

**What the move to a hosted schedule cost, measured rather than assumed.** The workflow landed
`disabled_manually` and nothing noticed for two weeks. Between the last verified snapshot and the
next there were **14 days 12 hours 43 minutes** (2026-10-19T08:53:33Z → 2026-11-02T21:37:07Z) and
**14 missed 03:15 UTC firings**, the first on 2026-10-20 and the last on 2026-11-02. Those nights
had **no backup of any kind** — not a hosted one, and not a by-hand one either: the script above is
a path that is *kept* rather than *armed*, so an unarmed hosted schedule left nothing at all, and
that is the shape of the failure to watch for rather than the lid it replaced. Re-enabled and both
stores verified on 2026-11-02: prod run `41592974427` and dev run `41529985366`, each ending
`✓ backup fresh` with 30 snapshots retained. The 36-hour check above is what would have surfaced
it in the ordinary dev loop and did not — a threshold that would have tripped on night two means
nothing ran `npm run doctor` against either store in those fourteen days, which is the residual
weakness and it is a human one.

**The next thing to fail is the timeout, not the schedule.** The dev leg took **30m01s** on
2026-11-02 against **27m30s** fourteen days earlier — **+151 s** — putting it at exactly **50.0%**
of `snapshot.yml`'s `timeout-minutes: 60`. The growth is in the store rather than in the job, so
the cap is what to raise or shard *before* it is reached; a timed-out snapshot is a red job, which
is loud, but it is also a night with no snapshot. Worth re-measuring on each restore drill.

## Notes

- **R2 has no object versioning** on this account — the feature does not exist for R2, so a second
  layer of protection is not available. The nearest equivalent is a bucket **lock** rule
  (`wrangler r2 bucket lock`), which makes objects undeletable for a retention period. It is not
  enabled: it would also block the 30-day prune, and it is hard to undo. Worth revisiting for prod
  with a lock window shorter than the retention window.
- A snapshot takes ~7.5 minutes, almost all of it fetching audit-log objects one at a time. The
  Cloudflare API rate limit (~1200 requests / 5 min, account-wide) is why `scripts/vault-sync.ts`
  throttles to 3 requests/second; `CF_API_RPS` overrides it for a one-off catch-up.
- Snapshots copy bodies byte for byte, so now that production is sealed they hold no plaintext PHI —
  the `raw/` originals arrive as ciphertext under keys that live only inside the vault blobs
  (`VAULT.md` §2a). They still hold the **wrapped DEKs**, so the backup bucket remains exactly as
  sensitive as the live one: whoever can open a vault there can open its originals too.
- **Residue: the snapshots taken before 2026-11-02 hold the pre-seal plaintext, and are not purged
  early.** Copying byte for byte cuts both ways — a snapshot taken while an object was readable
  holds it readable for as long as that snapshot is retained. With `--keep 30` the nightly prune
  ages the last of that lineage out by roughly **2026-12-02**, at which point no copy of those
  bytes exists anywhere in readable form. They are deliberately left to expire rather than deleted,
  because an in-place overwrite has no other undo: the `2026-11-02T08-05-35Z` snapshot is the only
  thing that could restore an object the sealing run damaged, which is also why the run was
  confirmed by decrypting all 35 afterwards rather than by trusting the write.
