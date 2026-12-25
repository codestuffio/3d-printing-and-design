# Roadmap

Last reviewed: 2026-12-25. Written from the repository, its pull requests and its history. Anything marked "inferred" is a reading of that evidence, not something the owner has stated. Decisions only the owner can make are under [Open questions for the owner](#open-questions-for-the-owner).

## Goals

Stated in the repo:

- Keep OpenSCAD sources and print-ready exports for 3D printing projects (README, since the first commit).
- One project per folder, millimetres throughout, parameters at the top of each `.scad`, a README with print settings per project (CLAUDE.md).

Inferred from the projects, briefs and pull requests:

- A personal library of practical parametric prints for the owner's garden, RC planes, 10-inch home-lab rack and desk. Every project sits in one of those areas or is a one-off repair or mount.
- Agent-written CAD with evidence. From 2026-10-04 an agent wrote a design brief, the owner approved it, and an agent wrote the model with a fit coupon and a mesh validator before anything was printed. 13 of the 23 briefs on `main` became projects this way.
- Shareable print bundles. The two desk headphone hook projects commit zipped STL bundles, which suggests handing models to other people.

## Non-goals

- Not a product, a model marketplace listing or a content site. Nothing is deployed.
- No load ratings or fit guarantees. Project READMEs state that dimensions are examples and that physical fit is unverified until a coupon is printed.
- Inferred: not printing for its own sake. Every brief compares the print with an ordinary alternative and says when to skip it.
- Inferred: no dependency on downloaded geometry. Briefs and READMEs describe the designs as original and parametric.

## Now

Work that protects existing designs or unblocks everything else.

| Item | Issue | Who |
| --- | --- | --- |
| Push or discard the projects that exist only on the owner's machine | [#29](https://github.com/codestuffio/3d-printing-and-design/issues/29) | Owner |
| Merge or close PR #21 and PR #28; decide the fate of the unbuilt briefs | [#30](https://github.com/codestuffio/3d-printing-and-design/issues/30) | Owner |
| Decide the exports policy and make `.gitignore`, the agent files and the tree agree | [#31](https://github.com/codestuffio/3d-printing-and-design/issues/31) | Owner decides, agent applies |

## Next

| Item | Issue | Who |
| --- | --- | --- |
| Write READMEs for `pump-switch-box` and `sprayer-nozzle-small` | [#32](https://github.com/codestuffio/3d-printing-and-design/issues/32) | Agent |
| Record which projects have been printed and fit-tested | [#33](https://github.com/codestuffio/3d-printing-and-design/issues/33) | Owner supplies, agent records |
| Settle the licence for the designs and record the source of third-party reference geometry | [#34](https://github.com/codestuffio/3d-printing-and-design/issues/34) | Owner |

## Later

No issues yet. Open one when the item becomes real work.

- Build the approved briefs from the backlog below, one project per pull request, following the brief, coupon, validator workflow in the README.
- Move the mesh checks shared by several validators (`check_mesh`, `resolve_openscad` in `scripts/validate_sliding_rc_stand.py`) into a named shared module. Today three project validators import from a script named after one project.
- A CI job for the validator tests that need only Python. There is no CI today, and the full validators need OpenSCAD, so decide first whether a hobby repo wants it.
- Branch cleanup: 26 remote branches besides `main`, 24 of them from merged or closed pull requests. Delete-branch-on-merge is off.

## Proposal backlog

23 briefs are on `main`. "Built" means a project folder exists; it does not mean the part was printed.

| Brief | Area | Status | Evidence |
| --- | --- | --- | --- |
| [2026-10-04 rack service-loop saddle](proposals/2026-10-04-rack-service-loop-saddle.md) | Rack | Built | [projects/rack-service-loop-saddle](../projects/rack-service-loop-saddle/), PR #5 |
| [2026-10-05 RC wing-fastener bench dock](proposals/2026-10-05-rc-wing-fastener-bench-dock.md) | RC plane | Not built | No project folder |
| [2026-10-06 single-card next-action perch](proposals/2026-10-06-single-card-next-action-perch.md) | Desk | Not built | No project folder |
| [2026-10-07 open seed-sowing chute](proposals/2026-10-07-open-seed-sowing-chute.md) | Garden | Not built | No project folder |
| [2026-10-09 rack adapter locator cradle](proposals/2026-10-09-rack-adapter-locator-cradle.md) | Rack | Built | [projects/rack-adapter-locator-cradle](../projects/rack-adapter-locator-cradle/), PR #9 |
| [2026-10-10 control-throw ruler holder](proposals/2026-10-10-control-throw-ruler-holder.md) | RC plane | Built | [projects/control-throw-ruler-holder](../projects/control-throw-ruler-holder/), PR #11 |
| [2026-10-11 paper-stack corner jogger](proposals/2026-10-11-paper-stack-corner-jogger.md) | Desk | Built | [projects/paper-stack-corner-jogger](../projects/paper-stack-corner-jogger/), PR #11 |
| [2026-10-12 single-cell plug pusher](proposals/2026-10-12-single-cell-plug-pusher.md) | Garden | Built | [projects/single-cell-plug-pusher](../projects/single-cell-plug-pusher/), PR #11 |
| [2026-10-13 RJ45 latch-release paddle](proposals/2026-10-13-rj45-latch-release-paddle.md) | Rack | Built | [projects/rj45-latch-release-paddle](../projects/rj45-latch-release-paddle/), PR #11 |
| [2026-10-15 wing-root lead keeper](proposals/2026-10-15-wing-root-lead-keeper.md) | RC plane | Built | [projects/wing-root-lead-keeper](../projects/wing-root-lead-keeper/), PR #14 |
| [2026-10-17 partial pot-rim soil shield](proposals/2026-10-17-partial-pot-rim-soil-shield.md) | Garden | Built | [projects/partial-pot-rim-soil-shield](../projects/partial-pot-rim-soil-shield/), PR #15 |
| [2026-10-21 open-slot leaf-propagation support](proposals/2026-10-21-open-slot-leaf-propagation-support.md) | Garden | Built | [projects/open-slot-leaf-propagation-support](../projects/open-slot-leaf-propagation-support/), PR #17 |
| [2026-10-22 single-jack bench termination nest](proposals/2026-10-22-single-jack-bench-termination-nest.md) | Rack | Built | [projects/single-jack-bench-termination-nest](../projects/single-jack-bench-termination-nest/), PR #17 |
| [2026-10-23 lift-off hinge-taping rests](proposals/2026-10-23-lift-off-hinge-taping-rests.md) | RC plane | Built | [projects/lift-off-hinge-taping-rests](../projects/lift-off-hinge-taping-rests/), PR #17 |
| [2026-10-24 card-lip desktop sweep pan](proposals/2026-10-24-card-lip-desktop-sweep-pan.md) | Desk | Not built | No project folder |
| [2026-10-25 seed-tray rinse-drain stands](proposals/2026-10-25-seed-tray-rinse-drain-stands.md) | Garden | Not built | No project folder |
| [2026-10-26 split shelf cable-slot liner](proposals/2026-10-26-split-shelf-cable-slot-liner.md) | Rack | Not built | No project folder |
| [2026-10-27 servo-eyelet insertion puck](proposals/2026-10-27-servo-eyelet-insertion-puck.md) | RC plane | Not built | No project folder |
| [2026-10-28 replacement tape-dispenser core](proposals/2026-10-28-replacement-tape-dispenser-core.md) | Desk | Not built | No project folder |
| [2026-10-29 emitter catch-vessel rim guide](proposals/2026-10-29-emitter-catch-vessel-rim-guide.md) | Garden | Not built | No project folder |
| [2026-10-30 rack hardware service cassette](proposals/2026-10-30-rack-hardware-service-cassette.md) | Rack | Not built as proposed | [projects/rc-hardware-cassette](../projects/rc-hardware-cassette/) (PR #22) is a four-compartment cassette for RC hardware added the same day. Inferred to be the adapted result; its README does not cite the brief |
| [2026-10-31 single-fitting clevis threading grip](proposals/2026-10-31-single-fitting-clevis-threading-grip.md) | RC plane | Built | [projects/clevis-threading-grip](../projects/clevis-threading-grip/), PR #24 |
| [2026-11-02 three-pin sowing dibber](proposals/2026-11-02-three-pin-sowing-dibber.md) | Garden | Built | [projects/three-pin-sowing-dibber](../projects/three-pin-sowing-dibber/), PR #27 |

Not on `main`:

- PR #28 (open) holds ten more briefs dated 2026-11-03 to 2026-11-12. None is built.
- PR #25 (stamp cartridge change bridge) and PR #8 (wobble potato desktop rocker) were closed without merging. Treat both as rejected.

Nothing in the repo says whether a "Not built" brief is still wanted or was passed over. Do not start CAD from one without the owner's approval, which each brief requires.

## Tracker reconciliation

The repo had no issues before 2026-12-25, so no issue was stale. The open pull requests are the only tracker items that predate this review.

| Item | State in the tracker | What the code shows | Evidence |
| --- | --- | --- | --- |
| PR #21 planter stand crossbar | Open since 2026-10-28, no review activity | Complete project folder with source, README, previews and an interference check. Mergeable. Waits on the owner; three dimensions are flagged as estimates in its README | Branch `aw-/planter-pot-stand-design-b57e68` |
| PR #28 maintenance and measurement tool briefs | Open since 2026-11-03, last pushed 2026-11-12 | Ten proposal files, documentation only. Mergeable. Waits on the owner | Branch `codex/daily-rack-proposal-2026-11-03` |
| Daily proposal run | Not tracked anywhere | One brief a day from 2026-10-04 to 2026-11-12, then nothing | Commit dates on `main` and PR #28 |

## Open questions for the owner

1. Is the daily proposal run meant to resume, or was stopping it on 2026-11-12 deliberate? Ten briefs on `main` and ten in PR #28 are unbuilt.
2. Which unbuilt briefs are rejected and which are still wanted? Marking each one lets an agent pick up the wanted ones.
3. Commit print-ready STLs and zips, or not? CLAUDE.md and `.gitignore` say no, yet the two desk headphone hook projects commit bundles under `exports/` and four older projects keep STLs beside the source. See [#31](https://github.com/codestuffio/3d-printing-and-design/issues/31).
4. Which designs have been printed and fit-tested? No README records it. See [#33](https://github.com/codestuffio/3d-printing-and-design/issues/33).
5. What licence should the designs carry? Not yet chosen. LICENSE is the stock Apache-2.0 text from when the repo was created, a software licence; the README previously suggested CC-BY-SA. See [#34](https://github.com/codestuffio/3d-printing-and-design/issues/34).
6. Should this public repo carry agent memory configuration? It was left out of this review's changes pending that decision.
7. Is `projects/magnet-plate-holder.zip` still needed? It duplicates the folder beside it and contains macOS metadata entries.
