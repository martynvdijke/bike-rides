# bike-rides

A personal collection of bike rides: routes, ride records, and the notes that
go with them.

## Status

Scaffolding only. No ride data has been added yet — the repository currently
contains just this README and shared repository hygiene configuration.

## Structure (placeholder)

The layout below is the intended shape as rides are added; none of these
folders exist yet.

| Path | Purpose |
| --- | --- |
| `rides/` | One entry per ride (date, route, distance, notes) |
| `data/` | Raw route files such as GPX tracks, if kept in the repo |
| `docs/` | Optional longer write-ups |

Keep recorded data factual: actual dates, routes, and distances, with no
estimated or invented entries.

## Pre-commit hooks

The repository uses the hooks in `.pre-commit-config.yaml`, run with
[prek](https://github.com/j178/prek) (a drop-in `pre-commit` replacement).

```bash
# install the runner (pick one)
uv tool install prek
# or: pipx install prek

# enable the hooks for this clone
prek install

# run every hook against all files now
prek run --all-files
```

Plain `pre-commit` works too:

```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

## Contributing

- Keep changes small and focused.
- Run the pre-commit hooks before pushing; CI also runs a stale-branch cleanup
  workflow.
- Add ride data only when it is real and can be attributed.
