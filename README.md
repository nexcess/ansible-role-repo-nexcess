# ansible-role-repo-nexcess

Ansible role that installs Nexcess's private RPM repository on RHEL/CentOS (EL) hosts.

Other roles that install Nexcess-built packages need the host to trust and know about
Nexcess's package mirror first. This role sets that up: it templates a yum repo file and
imports the signing GPG key, so `yum install` can find and verify Nexcess packages.

See [AGENTS.md](AGENTS.md) for the architecture and the caveat around the `nex_zone`
default variable.

## Requirements

RHEL/CentOS (EL) only. The role has no dependencies (see `meta/main.yml`).

## Installation

Add to your `requirements.yml`:

```yaml
- src: https://github.com/nexcess/ansible-role-repo-nexcess.git
  name: nexcess.repo
```

## Usage

```yaml
- hosts: servers
  roles:
    - nexcess.repo
```

## Role variables

See `defaults/main.yml`, or [AGENTS.md](AGENTS.md#file-map) for what each variable controls.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT / BSD
