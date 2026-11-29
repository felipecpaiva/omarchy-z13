# AGENTS.md

Notes for coding agents working in this repo. People can read it too.

## What this repo is

My research and plan for using Omarchy on the ASUS ROG Flow Z13 (GZ302EA), mostly as a tablet:
touch, rotation, the on-screen keyboard, the lock screen, power, battery and audio. It is mostly
docs, plus a few test scripts under `scripts/`.

To pick the work up again, start at "Where we stopped" in [docs/plan.md](docs/plan.md).

## What goes here

Anything about the Z13 itself: hardware findings, tablet mode, power and battery work, audio, and
the scripts that test them. If a session started somewhere else and the work turns out to be about
the Z13, it still belongs here.

Tooling that is not about this laptop goes elsewhere. If you are not sure which repo a change
belongs in, ask before you open a PR.

## This repo is public

- Scrub before every push: no LAN IPs, hostnames, home directory paths, client names or links to
  private repos.
- Write in the first person, the same way the README is written.
- Every claim says how it was checked: tested on my machine, read from source, or only seen in a
  search result. If something is inferred, say so.
- No em-dashes or en-dashes in any text.

## Making a change

- Open a pull request for every change, from a branch. Do not push to `main`.
- Name the doc or script you changed and what you ran to check it in the PR body.
- Upstream posts (Omarchy issues, ArchWiki edits) are drafted in this repo first. I read the exact
  text before anything goes public.
