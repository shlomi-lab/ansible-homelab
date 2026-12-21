# Ansible Homelab

![Ansible](https://img.shields.io/badge/Ansible-Automation-EE0000?logo=ansible&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-System%20Administration-FCC624?logo=linux&logoColor=black)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

**Ansible playbooks for maintaining Linux hosts in my homelab, designed to run from Semaphore.**

## Playbooks

### `ping.yml`

Connectivity test that verifies Semaphore can reach each host over SSH and that the `ansible` user and key work end to end.

### `patch.yml`

Updates packages on Debian/Ubuntu (`apt`) and RHEL/Oracle/CentOS (`dnf`) hosts.

- Repairs interrupted `dpkg` state before patching Debian-family hosts
- Runs a distribution upgrade and removes unused packages on Debian/Ubuntu
- Upgrades all packages on Red Hat-family hosts
- Reboots only when the operating system requires it and `allow_reboot` is `true`
- Reports whether a reboot was performed

## Requirements

- Ansible control node or Semaphore
- SSH access to the target hosts
- An inventory group named `linux` for `patch.yml`
- Sudo privileges on target hosts (`become: true`)

## Usage

Run `ping.yml` first to verify connectivity.

Run `patch.yml` in Semaphore Dry Run mode before a real patching run. Set `allow_reboot: false` when hosts must not reboot automatically.

## Safety

`patch.yml` performs real package upgrades and may reboot hosts when required and allowed. Review the inventory and Dry Run output before running it against production or important homelab systems.

## License

MIT — see [LICENSE](LICENSE).
