# ansible-role-repo-nexcess

Ansible role that installs Nexcess's private RPM repository on RHEL/CentOS (EL) hosts.

## Architecture in a paragraph

Other roles need to `yum install` Nexcess-built packages, and that requires the host to
trust and know about Nexcess's package mirror first — this role exists to set that up as a
standalone, dependency-free step. It does two things: template a yum `.repo` file into
`/etc/yum.repos.d/`, then import the GPG key that signs the packages served from that repo.
`meta/main.yml` declares no role dependencies, so this is a leaf role: anything that installs
Nexcess packages should run this role first, not the other way around. The mirror URL hardcoded
in `templates/nexcess.repo.j2`'s `baseurl`, and the GPG key URL default in `defaults/main.yml`,
both point at the `us-midwest-1` zone; `nex_zone` is also defined in `defaults/main.yml` but
nothing in the role interpolates it, so changing it has no effect on the rendered repo file.

## File map

```
defaults/
  main.yml           # repo file path, GPG key URL, gpgcheck/enabled flags, and the unused nex_zone default
meta/
  main.yml           # Galaxy metadata; no role dependencies
tasks/
  main.yml           # templates the repo file, then imports the GPG key
templates/
  nexcess.repo.j2    # renders /etc/yum.repos.d/nexcess.repo
README.md
```

## Commands

This role has no CI workflow, lint config, or Molecule test scenario. Validate changes by hand:

```bash
ansible-playbook --syntax-check -i <inventory> <playbook-that-includes-this-role>
```

## Conventions

- `README.md` states the license as `MIT / BSD`; `meta/main.yml` says `MIT` and no `LICENSE`
  file exists in the repo. Likely an unedited `ansible-galaxy role init` placeholder rather than
  a real dual-license — confirm before relying on either.
- RHEL/CentOS (EL) only — the role has no OS guard in `tasks/main.yml`, so including it on a
  non-EL host will fail at the `rpm_key` task.
- `nex_zone` in `defaults/main.yml` is not wired to anything; don't assume overriding it changes
  which mirror the role points at. Update `templates/nexcess.repo.j2`'s `baseurl` (and the
  `nexcess_repo_gpg_key_url` default) directly if the mirror needs to change.

## See also

- [README.md](README.md) — usage and installation
