# Ansible Role iptables_basic

Ansible role to manage iptables rules in runtime and restore them during boot process unsing `iptables-persistent`.

What this role can do:

* install iptables, iptables-persistent packages
* update runtime iptables rules
* create `rules.v4` file for `iptables-restore`

## Requirements

None

## Role Variables

Check out [defaults/main.yml](defaults/main.yml) for reference and examples.

## Dependencies

None

## Installation

TODO

## Example Playbook

```yaml
---
- name: Setup iptables
  hosts: vpn-01*
  roles:
    - role: hatifnatt.iptables_basic
      become: true
```

## License

MIT

## TODO

* improve README !
* add examples
