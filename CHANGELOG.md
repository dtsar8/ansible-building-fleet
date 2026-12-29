# Changelog

## [Unreleased]

### Added
- Roles: common (packages, common_timezone, users, identity config), network (netplan DHCP/static), mqtt_agent (simulation agent + systemd unit), monitoring (node_exporter unit/config).
- dev inventory with zones zone_a/zone_b; per-group building_sensor_zone.
- Molecule scenario (Docker driver, Debian): converge, idempotence, verify.
- Makefile (setup/lint/syntax/molecule/deploy-check/ci), pinned requirements.txt, CONTRIBUTING.md.

- Repository CI: .github/workflows/ci.yml and .gitlab-ci.yml calling `make lint syntax molecule`.

### Planned (not implemented)
- Python dynamic inventory and preflight validator.
- Repository CI configured (GitHub Actions + local GitLab via `make ci`).
- Real sensor drivers (DHT22/BME280/Arduino serial).
