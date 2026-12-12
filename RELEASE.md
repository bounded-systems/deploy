# Releasing bounded.tools DNS

Bobby, 2026-12-12: deploy needs "a separate release structure". Changing public DNS is a release. It is his word, not a PR's lane claim.

## What a release is

A release applies `state/bounded.tools.dns.json` at one commit of `main` to live Cloudflare DNS, and tags that commit `dns-<UTC date>-<run number>`.

- **PRs collect on main.** A PR edits the desired state. Merging it changes nothing live: `main` only says what DNS should be. PRs merge on green like any PR here, after `pr-claim` and `standard`.
- **The release takes everything since the last `dns-*` tag.** Every `apply` run, dry or real, lists the commits since the last `dns-*` tag in its summary, and prints the plan: the creates, updates and deletes that applying `main` would make.
- **The gate is Bobby's approval of that one run.** A real apply (`apply=true`) enters the `cloudflare-apply` Environment, and its required reviewer is Bobby. The OIDC broker mints a DNS-edit token only for a run that passed that gate. Nothing is applied unattended.
- **The record is the tag.** When the gated apply succeeds, a separate job tags the applied commit. The next release lists what came after it.

## What a release is not

- **No lane claim.** A release is a dispatched run, not a PR, so `pr-claim` never sees it.
- **No sweep.** No sweep or front-desk lane dispatches `apply`. Only a person does.
- **No auto-merge.** This repo leaves the org's auto-merge lane: `.github/workflows/auto-merge.yml` is removed. That lane never armed here, because this repo's broker deployment has no `pr-arm` door. Adding one would widen what that broker mints, and a DNS change should not merge with no one looking anyway. Green PRs are merged by the session or person who opened them.

## How to release

1. Dispatch `apply` with no inputs. This is the dry run: read the plan and the list of commits it carries.
2. Dispatch `apply` with `apply=true`, plus `allow_delete=true` only if the plan deletes something you mean to delete.
3. Approve the `cloudflare-apply` deployment. That approval is the release word.
4. The `tag` job records `dns-<date>-<run>` on the applied commit.

## Later (not in this change)

- **A Face ID gate, like keeper-deploy.** The gate would become a keeper passkey ceremony bound to the run and commit, instead of an Environment reviewer click. That needs the keeper to accept a request from this repo and this repo's broker to trust the redeemed authorization. Both change keeper's trust boundary, so that is Bobby's call before anyone builds it.
