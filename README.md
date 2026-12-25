# 3D Printing & Design

Parametric OpenSCAD models for 3D printing, with print notes and scripts that check the rendered meshes. The models are practical parts for one person's garden, RC planes, 10-inch home-lab rack and desk. It is a personal collection: dimensions fit the owner's hardware, and most projects say which values to measure and change before printing your own.

Direction, backlog and open decisions are in [docs/ROADMAP.md](docs/ROADMAP.md). Open work is tracked in [issues](https://github.com/codestuffio/3d-printing-and-design/issues) and on the [roadmap project board](https://github.com/orgs/codestuffio/projects/34) (visible to org members). Agent conventions are in [AGENTS.md](AGENTS.md).

## Status (2026-12-25)

- Active at hobby pace. 24 project folders under `projects/` and 23 design briefs under `docs/proposals/`.
- The last commit on `main` is from 2026-11-03. Two pull requests are open: [#21](https://github.com/codestuffio/3d-printing-and-design/pull/21) (planter stand crossbar) and [#28](https://github.com/codestuffio/3d-printing-and-design/pull/28) (ten more briefs).
- Most projects are modelled and checked digitally only. Their READMEs say that fit, strength and usefulness are unverified until printed. No file in the repo records which parts have been printed and fit-tested; that is tracked in [#33](https://github.com/codestuffio/3d-printing-and-design/issues/33).
- Nothing is deployed and there is no CI. The repo has no dependencies beyond OpenSCAD and the Python standard library.

## Layout

```
projects/<name>/
  <name>.scad       # source, parameters at the top
  README.md         # what it is, what to measure, print settings, how it was checked
  preview.png       # render of the part or assembly (most projects)
  validate.py       # mesh and parameter checks (some projects)
  exports/          # generated .stl / .3mf, gitignored by default

docs/proposals/      # dated design briefs, one per idea, written before any CAD
docs/ROADMAP.md      # goals, backlog status, open questions
scripts/             # shared mesh validators used by several projects
libraries/           # shared OpenSCAD libraries as git submodules (none added yet)
```

## Projects

"Checks" names the repeatable digital check a project has. It says nothing about whether the part has been printed.

| Project | Area | Added | Checks |
| --- | --- | --- | --- |
| [pump-switch-box](projects/pump-switch-box/) | Garden | 2026-07-11 | None. No README yet ([#32](https://github.com/codestuffio/3d-printing-and-design/issues/32)) |
| [sprayer-nozzle-small](projects/sprayer-nozzle-small/) | Garden | 2026-07-11 | None. No README yet ([#32](https://github.com/codestuffio/3d-printing-and-design/issues/32)) |
| [garden-stake-cap](projects/garden-stake-cap/README.md) | Garden | 2026-08-23 | None |
| [magnet-plate-holder](projects/magnet-plate-holder/README.md) | Workshop | 2026-09-22 | None |
| [subaru-visor-mount](projects/subaru-visor-mount/README.md) | Car | 2026-09-22 | None |
| [desktop-rc-plane-stand](projects/desktop-rc-plane-stand/README.md) | RC plane | 2026-09-26 | Fit samples |
| [fixed-x-rc-plane-stand](projects/fixed-x-rc-plane-stand/README.md) | RC plane | 2026-09-26 | Fit samples |
| [sliding-x-rc-plane-stand](projects/sliding-x-rc-plane-stand/README.md) | RC plane | 2026-10-02 | `scripts/validate_sliding_rc_stand.py` |
| [rack-service-loop-saddle](projects/rack-service-loop-saddle/README.md) | Rack | 2026-10-04 | Mounting coupon |
| [rack-adapter-locator-cradle](projects/rack-adapter-locator-cradle/README.md) | Rack | 2026-10-09 | Contact and mounting coupons |
| [control-throw-ruler-holder](projects/control-throw-ruler-holder/README.md) | RC plane | 2026-10-11 | Socket coupon |
| [paper-stack-corner-jogger](projects/paper-stack-corner-jogger/README.md) | Desk | 2026-10-11 | None |
| [single-cell-plug-pusher](projects/single-cell-plug-pusher/README.md) | Garden | 2026-10-13 | Contact coupon |
| [rj45-latch-release-paddle](projects/rj45-latch-release-paddle/README.md) | Rack | 2026-10-13 | Contact coupon |
| [wing-root-lead-keeper](projects/wing-root-lead-keeper/README.md) | RC plane | 2026-10-15 | Contact coupon |
| [partial-pot-rim-soil-shield](projects/partial-pot-rim-soil-shield/README.md) | Garden | 2026-10-20 | `validate.py`, contact coupon |
| [desk-headphone-hook](projects/desk-headphone-hook/README.md) | Desk | 2026-10-23 | `validate.py`, thread and screw samples |
| [desk-headphone-hook-watch](projects/desk-headphone-hook-watch/README.md) | Desk | 2026-10-23 | `validate.py`, fit sample |
| [open-slot-leaf-propagation-support](projects/open-slot-leaf-propagation-support/README.md) | Garden | 2026-10-23 | `scripts/validate_pr16_tools.py`, contact coupon |
| [single-jack-bench-termination-nest](projects/single-jack-bench-termination-nest/README.md) | Rack | 2026-10-23 | `scripts/validate_pr16_tools.py`, contact coupon |
| [lift-off-hinge-taping-rests](projects/lift-off-hinge-taping-rests/README.md) | RC plane | 2026-10-23 | `scripts/validate_pr16_tools.py`, contact coupon |
| [rc-hardware-cassette](projects/rc-hardware-cassette/README.md) | RC plane | 2026-10-30 | `validate.py`, unit tests, tray and lid coupons |
| [clevis-threading-grip](projects/clevis-threading-grip/README.md) | RC plane | 2026-10-31 | `validate.py`, unit tests, contact coupon |
| [three-pin-sowing-dibber](projects/three-pin-sowing-dibber/README.md) | Garden | 2026-11-02 | `validate.py`, unit tests, one-pin coupon |

## Rendering exports

Requires the `openscad` CLI on PATH. The general form is:

```
openscad -o projects/<name>/exports/<name>.stl projects/<name>/<name>.scad
```

Many projects export several parts from one source with `-D 'part="..."'`. Each project README lists its exact commands. Render times vary; the sliding stand README warns that its hubs can take several minutes.

`exports/` is gitignored, so a fresh clone has no STLs for most projects. Exceptions exist today: the two desk headphone hook projects carry committed print bundles under `exports/`, and four older projects (garden-stake-cap, magnet-plate-holder, pump-switch-box, sprayer-nozzle-small) keep STLs beside the source. Whether to keep committing binaries is undecided ([#31](https://github.com/codestuffio/3d-printing-and-design/issues/31)).

## Validating

The validators render through OpenSCAD and then check the ASCII STL meshes (closed, consistently wound, connected) and each model's parameter assertions. They need Python 3.9 or newer and an OpenSCAD build with ASCII STL export. All of them accept `--openscad PATH` to choose the executable; project READMEs note that OpenSCAD 2021.01 was used on the owner's Mac because the PATH entry failed at startup there.

```sh
# Shared validators, run from the repository root
python3 scripts/validate_sliding_rc_stand.py     # both sliding RC stand hubs
python3 scripts/validate_pr16_tools.py           # leaf support, jack nest, hinge-taping rests

# Per-project validators
python3 projects/rc-hardware-cassette/validate.py
python3 projects/clevis-threading-grip/validate.py
python3 projects/three-pin-sowing-dibber/validate.py
python3 projects/partial-pot-rim-soil-shield/validate.py
python3 projects/desk-headphone-hook/validate.py
python3 projects/desk-headphone-hook-watch/validate.py
```

Tests of the validators themselves need only Python:

```sh
python3 -m unittest discover -s scripts -p 'test_validate*.py'
python3 -B -m unittest discover -s projects/rc-hardware-cassette -p 'test_*.py'
python3 -B -m unittest discover -s projects/clevis-threading-grip -p 'test_*.py'
```

These commands come from the project READMEs. None were run when this README was written on 2026-12-25. A passing validator means the mesh is sound and the parameters are consistent. It does not show that the part fits, holds a load or is worth printing.

## How a design gets made

The history from October 2026 shows one workflow, and new work should follow it:

1. A dated brief goes into `docs/proposals/`. It names the task, compares the print with an ordinary alternative (a cardboard jig, a clothespin, a commercial part) and says when to skip the print.
2. The owner approves a brief before any CAD is written.
3. The project is modelled with a fit coupon: a small part that tests the critical dimension before the full print.
4. A validator or documented OpenSCAD commands check the mesh. The project README records what was checked and what remains physically unverified.

## Adding a shared library

No project uses a shared library yet. To add one:

```
git submodule add https://github.com/BelfrySCAD/BOSL2.git libraries/BOSL2
```

Then in a `.scad` file: `include <BOSL2/std.scad>` (with `-I libraries` passed to openscad, or a symlink/`OPENSCADPATH` set to `libraries`).

## License

The licence for this repo is not yet chosen. The [LICENSE](LICENSE) file is the stock Apache-2.0 text added when the repo was created; the owner has not confirmed it for the designs or the scripts. The decision is tracked in [#34](https://github.com/codestuffio/3d-printing-and-design/issues/34).
