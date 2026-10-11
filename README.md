# Ansible Role: traefik

[![Lint](https://github.com/dcjulian29/ansible-role-traefik/actions/workflows/lint.yml/badge.svg)](https://github.com/dcjulian29/ansible-role-traefik/actions/workflows/lint.yml) [![GitHub Issues](https://img.shields.io/github/issues-raw/dcjulian29/ansible-role-traefik.svg)](https://github.com/dcjulian29/ansible-role-traefik/issues)

This an Ansible role to install Traefik, a modern reverse proxy and load balancer that can be configured statically and dynamically.

## Requirements

- Active Internet Connection.

## Installation

To use, use `requirements.yml` with the following git source:

```yaml
---
roles:
- name: dcjulian29.traefik
  src: https://github.com/dcjulian29/ansible-role-traefik.git
  ```

Then download it with `ansible-galaxy`:

```shell
ansible-galaxy install -r requirements.yml
```

## Additional entrypoints

Besides `web` (`:80`) and `websecure` (`:443`), `traefik_entrypoints` adds
entrypoints that each publish one port, bound to loopback unless `address` says
otherwise. This is useful for a local proxy such as `tailscale serve` that
forwards to traefik over plain HTTP:

```yaml
traefik_entrypoints:
  - name: tailnet               # referenced by routers.<name>.entrypoints
    port: 2283                  # same port inside the container and on the host
    address: 127.0.0.1          # default; use 0.0.0.0 to reach the LAN
    trusted_ips: [127.0.0.1/32] # optional; no forwardedHeaders when empty
    redirect_to: websecure      # optional; redirect every request over https
```

Port `8080` (the insecure API/dashboard) is published only when
`traefik_dashboard_insecure` is true.

## Dependencies

- Ansible Role: `dcjulian29.docker`
- Ansible Role: `geerlingguy.pip`
