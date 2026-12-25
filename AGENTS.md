# AGENTS.md

Parametric OpenSCAD models for 3D printing, with Python scripts that check rendered meshes. No application code, no dependencies, no CI, nothing deployed. [README.md](README.md) has the project index and commands; [docs/ROADMAP.md](docs/ROADMAP.md) has goals, the proposal backlog and open decisions.

## Layout

- `projects/<name>/`: one design. Source is `<name>.scad`; the folder also holds a README, previews, coupons and sometimes `validate.py`.
- `docs/proposals/YYYY-MM-DD-<topic>.md`: design briefs written before any CAD.
- `scripts/`: mesh validators shared by several projects. Project validators import `resolve_openscad` and `check_mesh` from `scripts/validate_sliding_rc_stand.py`, so changing those functions affects every validator.
- `libraries/`: shared OpenSCAD libraries as git submodules. Empty today.

## Conventions

- Millimetres throughout.
- Parameters go at the top of each `.scad` file. No magic numbers inline.
- Each project README records what the part is for, which dimensions the user must measure, print settings (layer height, infill, orientation, supports, material), the export commands, and what was checked.
- Say plainly what is unverified. A rendered mesh is not evidence of fit, strength or usefulness. Do not write that a part was printed or fits unless the owner said so.
- Include a fit coupon for any dimension that must match real hardware.
- Design original geometry. Do not add downloaded meshes without recording their author, source URL and licence in the project README.
- `projects/*/exports/` is gitignored. Do not force-add STLs or zips; the exports policy is undecided (see the roadmap).
- Commit messages follow the history: `feat: add <thing>` for a project, `docs: propose <thing>` for a brief. One project or one brief per pull request.

## Commands

Rendering needs the `openscad` CLI. Validators need Python 3.9+ and an OpenSCAD build with ASCII STL export, and accept `--openscad PATH`.

```sh
openscad -o projects/<name>/exports/<name>.stl projects/<name>/<name>.scad
python3 scripts/validate_sliding_rc_stand.py
python3 scripts/validate_pr16_tools.py
python3 projects/<name>/validate.py
python3 -m unittest discover -s scripts -p 'test_validate*.py'   # Python only
```

Full renders can take minutes per part. Validators write to a fresh temporary directory and do not replace existing exports.

## What needs the owner

- Approval of a brief before any CAD is written. Every brief says so.
- Measurements of real hardware, and any print or fit test.
- Whether to commit exports, which licence applies, and whether an unbuilt brief is still wanted.
- Merging a pull request that adds or changes a model. There is no branch protection or required check, so nothing else stops an unreviewed design reaching `main`.
