# Contributing

## Local gate

```bash
make setup   # installs pinned tools (prefer a venv)
make ci      # lint + syntax + molecule
```

## Rules

- Roles must stay idempotent; second converge = 0 changes (Molecule checks this).
- `building_sensor_zone` is per inventory group (group_vars/zone_a.yml, zone_b.yml), never global.
- Simulation agent is lab-only: real sensor drivers plug in behind its interface.
- Conventional commits; update CHANGELOG.md for user-visible changes.

- CI (GitHub/GitLab) calls only Makefile targets (`make lint syntax`, `make molecule`); change lint/syntax/molecule commands only in the Makefile.
