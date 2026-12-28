<!-- handwrite-ok -->
# Project Jeffries: Work Plan

Each stage is a working piece with a test that decides whether it is done. All test files are made up.

| Stage | Build | Done when |
| --- | --- | --- |
| **1. Core** | Commission reader, manifest, folder carrier, read-back, receipt | A 100-file folder arrives, every hash matches, and a damaged copy is caught |
| **2. Safety** | Conflicts, secret refusal, links, free-space limits, removal after verification | Each rule in the design has a test that fails when the rule is broken |
| **3. Resume** | Saved run state, `resume`, sources that change mid-run | A run killed halfway finishes without carrying any file twice |
| **4. Git carrier** | Commit, push, verify from a fresh clone | A clone rebuilds the source exactly, and nothing is force-pushed |
| **5. Schedule and status** | Scheduled runs, `status`, missed-run reports | A skipped night appears in the next `status` |
| **6. Second machine** | Synced-folder carrier, arrival check | The receipt separates "sent" from "arrived" and proves both |
| **7. Release** | Install steps, user guide, sample commissions | Someone else can install it and run the sample from the guide alone |

## How the work runs

1. I write or approve the design for a stage.
2. Claude builds it against that design.
3. I run it, test it on made-up files, and judge the result.
4. A short handoff note in this folder says what is done and what comes next.

## First session

**Stage 1.** Build the commission reader, the manifest and the folder carrier, with a test that changes one byte in a copied file and expects the read-back to catch it.

## Where it stands

Planning. No code is in this folder yet.
