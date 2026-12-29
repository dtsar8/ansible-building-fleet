# ansible-building-fleet

Status: geplant (Skelett, erster Commit).

Ansible-Flotten-Baseline für gebäudeähnliche Hosts in Zonen (Räume/Werkstätten): common/Hardening, Netzwerk (DHCP/statisch), MQTT-Sensoragent, node_exporter. Python: dynamisches Inventory aus YAML/CSV, Preflight-Validator (SSH/NTP/MQTT-Port/Platte).

CI (lokales GitLab + GitHub): ansible-lint -> Molecule -> Idempotenz -> Deploy-Check (--check --diff).

Nacheiskriterien für v1: grüne CI, idempotenter zweiter Lauf, Runbook, ADR.

Das Demo beginnt mit simulierten Knoten in Docker; echte Raspberry-Pi-Knoten folgen später.

---

## English (additional)

Status: planned (skeleton, first commit). See the German section above for scope and evidence criteria; the English summary follows the same structure (scope, CI stages, evidence criteria before any v1 claim).
