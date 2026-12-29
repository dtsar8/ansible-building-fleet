# ansible-building-fleet

Ansible-Baseline für Hosts in einem Gebäude (Räume/Werkstätten als Zonen):
Netzwerk (DHCP/statisch), Benutzer/Hardening-Basis, MQTT-Sensoragent (Labor-Simulation),
Monitoring-Unit. Getestet mit Molecule (Docker), Lint und Syntax in der lokalen CI-Gate.

## Schnellstart

```bash
make setup    # gepinnte Tools installieren (venv empfohlen)
make ci       # lint + syntax + molecule
```

## Begriffe

- **Zone** = Ansible-Inventargruppe (`zone_a`, `zone_b`); `building_sensor_zone` wird pro Gruppe gesetzt (`group_vars/zone_a.yml`).
- **Node** = `inventory_hostname` eines Hosts.
- **Host** = verwaltetes Gerät allgemein.

## Umgesetzt

- Rollen: `common` (Pakete, Zeitzone, Benutzer `sensoragent`, Knotenkonfiguration), `network` (Netplan DHCP/statisch per `network_net_mode`), `mqtt_agent` (Simulationsagent: deterministische Klimawerte als JSON, systemd-Unit; kein Broker nötig), `monitoring` (node_exporter-Unit/-Config).
- Molecule-Szenario (Docker/Debian): Converge, Idempotenz-Prüfung, Verify-Asserts.
- Makefile-Gate: `lint`, `syntax`, `molecule`, `deploy-check`, `ci`.

## Geplant (nicht umgesetzt)

- Python: dynamisches Inventory (YAML/CSV) und Preflight-Validator (SSH/NTP/MQTT-Port/Platz).
- Echte Sensortreiber (DHT22/BME280/Arduino seriell) hinter derselben Agenten-Schnittstelle.
- Repository-CI ist konfiguriert und grün: GitHub Actions Run 52534053068 (lint-syntax + molecule), lokales GitLab Pipeline 9 auf Jetson (lint-syntax + molecule).

## Nachweis für v1

- [ ] `make ci` grün auf sauberer Umgebung
- [ ] Zweiter Converge-Lauf ohne Änderungen (Molecule-Idempotenz)
- [ ] Deploy-Check gegen einen simulierten Host dokumentiert

---

## English (additional)

Ansible baseline for building hosts grouped by zone (rooms/workshops): network (DHCP/static),
users/base hardening, MQTT sensor agent (lab simulation), monitoring unit. Tested with Molecule
(Docker), lint and syntax via the local `make ci` gate.

Implemented: four roles (common, network, mqtt_agent, monitoring), dev inventory with zones,
Molecule scenario with idempotence check, Makefile gate. Planned: Python dynamic inventory and
preflight validator, real sensor drivers, repository CI pipelines.
