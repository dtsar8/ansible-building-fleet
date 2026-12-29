# Changelog

## [Unreleased]

### Added
- Roles: common (packages, common_timezone, users, identity config), network (netplan DHCP/static), mqtt_agent (simulation agent + systemd unit), monitoring (node_exporter unit/config).
- dev inventory with zones zone_a/zone_b; per-group building_sensor_zone.
- Molecule scenario (Docker driver, Debian): converge, idempotence, verify.
- Makefile (setup/lint/syntax/molecule/deploy-check/ci), pinned requirements.txt, CONTRIBUTING.md.

### Planned (not implemented)
- Python dynamic inventory and preflight validator.
- GitLab/GitHub CI pipelines for this repo (local Molecule gate implemented).
- Real sensor drivers (DHT22/BME280/Arduino serial).
