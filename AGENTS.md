# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md



## Repository-specific

### Purpose

This formula installs the Nessus Agent. The `nessus-agent` state includes `nessus-agent.windows` when `os_family` is `Windows`, and `nessus-agent.elx` on every other OS family. On Linux, `nessus-agent.elx.install` installs the RPM from `package_url`, symlinks the agent's `logs` and `tmp` directories to `/var/log/nessus/logs` and `/var/tmp/nessus`, and adds an `/etc/tmpfiles.d/nessus_agent.conf` entry. `nessus-agent.elx.configure` removes stale `*.db` files, runs `nessuscli agent link` with `nessus_server`, `nessus_key`, `nessus_port`, and `nessus_groups`, and starts the service. On Windows, `nessus-agent.windows` installs the winrepo package named by `package`, optionally pinned by `version`. Both platforms accept `log_config`, which edits the agent's `log.json`. All keys come from the `nessus-agent:lookup` pillar. CI tests Linux on AlmaLinux 8 and 9, and Windows on `windows-2019` and `windows-2022`.

### Formula-specific files

- `nessus-agent/elx/` and `nessus-agent/windows/`: each directory has its own `map.jinja` with its own defaults. `elx/map.jinja` sets `package`, `sbin_file`, `nessus_server`, `nessus_key`, `nessus_port`, `nessus_groups`, and `log_config`. `windows/map.jinja` sets `package`, `version`, and `log_config`.
- `docs/StorageUsage-Linux.md`: free-space guidance for the Linux agent, linked from `README.md`.
- `tests/pillar/test-nessus-agent/`: the only test pillar. It sets only Linux keys, and both CI jobs use it.

### Deviations from the salt-formula profile

- The formula has no `libmapstack.jinja` and no `parameters/` directory. Each `map.jinja` builds its map with `salt['pillar.get']('nessus-agent:lookup', default=defaults, merge=True)`, so the profile's Parameters section does not apply. Put new defaults in the `defaults` block of the matching `map.jinja`.
- There is no `<formula>:lookup` versus `<formula>` split: only the `nessus-agent:lookup` pillar is read.
