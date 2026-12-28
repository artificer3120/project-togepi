<!-- handwrite-ok -->
# Project Jeffries

Project Jeffries is a file transport system for an AI workspace: the folders, machines and cloud storage where a person and their AI agents work side by side. It moves files between those places, proves they arrived, and leaves a receipt that both the person and the agents can read.

The name comes from the Jeffries tubes in *Star Trek*: the crawlspaces that run between a starship's compartments. This project builds the passages, not the rooms.

## The problem

I keep working files across two computers, a synced cloud folder and several Git repositories. Files get moved by hand, by scheduled scripts and by the AI agents I work with. Things go wrong in ordinary ways:

- A copy goes stale and nobody notices.
- A transfer stops halfway, and starting over means guessing what already moved.
- A scheduled job misses a night and leaves no sign that it did.
- A script reports success because it ran, not because the files arrived.
- An agent finishes its work in one place, and the next agent can't tell what was handed over.

Sync tools hide these failures. Plain copy commands don't record them.

## What it does

Each job is a **commission**: a short file that says what to carry, where to, what to do on the way, and what must stay behind. Jeffries then:

1. **Lists** every file with its size and SHA-256 hash.
2. **Carries** them to the destination in resumable batches.
3. **Reads them back** from the destination and compares the hashes.
4. **Writes a receipt** showing what arrived, what was skipped and what failed.
5. **Removes the source only when asked,** and only after the read-back matches.

A person or an AI agent can start a job and pick up its receipt. The carrying itself is ordinary, repeatable code, so no AI model runs during a transfer.

## What already exists

Two private prototypes run on my own computer. They show the approach works, and they are the starting point for a clean public version.

| Prototype | What it has shown |
| --- | --- |
| **Nightly capture** | Archives changed folders each night and reuses the rest. On 27 December 2026 it checked 1,107 packages, wrote 2 new archives and reused 1,105. Its build passed 12 of 12 tests. |
| **Large snapshot** | Carried an encrypted incremental snapshot to two private Git hosts on 14 December 2026. A fresh clone verified all 715 files, and sample files were rebuilt from it. |

They also show what is missing. Each was written for one job, on one computer, with its own settings. Neither has been proven between two machines, and a missed night leaves no report.

## What this project builds

One general tool from those two single-purpose ones: a shared core, one commission format, one receipt format, and plug-in carriers for local folders, synced folders and Git. See [DESIGN.md](DESIGN.md) and [WORKPLAN.md](WORKPLAN.md).

## Intended use

- Handing files between me and my AI agents, across my own machines and accounts.
- Open-source release under the MIT license, for anyone with the same problem.

## Not part of this project

- Training, testing, hosting or serving AI models, or preparing training data. Agents use Jeffries; Jeffries does not run them.
- Client work, or files belonging to anyone else.
- Storing passwords, keys or tokens. Jeffries uses credentials already set up on the computer and never writes them to a file, a log or a receipt.
- Two-way sync. Every job has one direction.

## Ownership

I own this project and direct the work. The private prototypes were built with AI coding assistance, mainly from OpenAI models. The public version starts from their design, and any prototype code brought in gets reviewed for secrets and personal paths first.
