<!-- handwrite-ok -->
# Project Jeffries: Design

Draft 1. Everything here is a proposal to build and test.

## Terms

| Term | Meaning |
| --- | --- |
| **Commission** | A file that describes one job: source, destination, rules and what happens to the source afterward. |
| **Manifest** | The list of files in a run, with sizes and SHA-256 hashes, fixed before anything moves. |
| **Carrier** | A plug-in that knows how to write to and read from one kind of place. |
| **Run** | One attempt to complete a commission. It has its own ID and folder. |
| **Receipt** | The final record of a run: what arrived, what was skipped, what failed, and how each was checked. |

## Shape

```text
commission -> manifest -> carry -> read back -> receipt
                            ^          |
                            |          v
                          resume <- mismatch or stop
```

## Commission example

The paths and names are made up.

```yaml
name: notes-to-archive
source: ~/work/notes
destination:
  carrier: folder
  path: ~/archive/notes
include: ["**/*.md"]
exclude: [".git/**", "**/.env", "**/*.key"]
on_conflict: stop        # stop | keep-both
source_after: keep       # keep | remove-after-verify
limits:
  batch_mb: 64
  min_free_gb: 8
```

## Receipt example

```json
{
  "run": "20270105T031500Z-a1b2c3",
  "commission": "notes-to-archive",
  "outcome": "complete",
  "files": { "listed": 42, "carried": 3, "already_there": 39, "failed": 0 },
  "verified_by": "sha256 read-back",
  "source_after": "kept",
  "problems": []
}
```

## Rules the tool keeps

1. **Arrival is proven by reading back.** An exit code or a matching file count is not enough.
2. **The source is safe by default.** It is only removed when the commission says so, and only for files whose read-back matched.
3. **Nothing is overwritten silently.** A different file already at the destination stops the job or is kept beside the new one.
4. **A stopped run can continue.** Finished files are not carried twice.
5. **A changed source is caught.** If a file changes during a run, it is hashed again or reported.
6. **Links are recorded, not followed.** Jeffries does not wander outside the source folder.
7. **Secrets stay put.** Files that look like credentials are refused and reported by name only.
8. **Silence is a failure.** A scheduled job that did not run shows up in the next status check.

## Carriers

| Carrier | First version |
| --- | --- |
| **Folder** | Local folders and mounted network drives |
| **Synced folder** | A folder watched by a cloud service. It reports "written locally" and "seen on the other machine" as separate facts |
| **Git** | Commits to a branch and verifies from a fresh clone. Never force-pushes |

## Commands

```text
jeffries plan <commission>      show what would move, change nothing
jeffries run <commission>       carry, verify and write a receipt
jeffries resume <run>           continue a stopped run
jeffries verify <run>           read the destination again and compare
jeffries status                 last run, next run and missed runs for every job
```

## Built with

Python 3 and its standard library where possible. Run state is kept in SQLite. Commissions are YAML, and receipts are JSON. It is developed on Windows first, with Linux and macOS as later targets.

## Open design questions

- How to prove arrival on a second machine without running a service on it.
- How long to keep manifests and receipts.
- Whether a waiting job should be announced by a file, a notification or both.
