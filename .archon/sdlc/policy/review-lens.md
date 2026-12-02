# Review lens conduct

Additions to the SDLC pack's default review-lens conduct.

- **Scratch installs.** `uv sync --locked`, then `source .venv/bin/activate`. Molecule
  needs Docker and a unique `INSTANCE_ID` per run.
- **The bar.** A change that breaks a rule in `AGENTS.md` is a blocking finding. So is
  any of these:
  - no passing Molecule run recorded in `implementation.md` for a changed role at the
    pull request's head, unless the record says why the scenario cannot run on this
    host under `.archon/engineering.md` rule 6 or is left to CI under `rulings.md`. A
    failed daemon or a timed-out scenario does not count as cannot run;
  - a password or token in a command line, a log line or a diff, or a task that handles
    one without `no_log: true`;
  - a role variable that is defined but unused, missing from `defaults/main.yml`, or
    missing from the role's `README.md`;
  - new or changed behaviour with no testinfra assertion that fails without it;
  - a module or keyword that needs a newer ansible-core than `meta/runtime.yml` allows;
  - a templated systemd unit started without a `daemon_reload` first, or a task that
    fails in check mode on a host where the install phase has not run;
  - a real hostname, address or account in role defaults.

<!-- factory:profile:end -->

## This repository

- **Molecule record.** Scenarios are in `extensions/molecule/<role>/<platform>/` and
  verify with Ansible assertions, not testinfra (see `.archon/engineering.md`). A
  changed role without a scenario (`dell_dsu`, `rdma_exporter`, `rocev2`,
  `smartctl_exporter`) needs no Molecule record; `implementation.md` says it has none.
  `slurm/rhel9` and `slurm/rhel10` are left to CI under `rulings.md`.
- **Variable names.** Role variables are prefixed with the role name, such as
  `slurm_...`, not `role_<rolename>_...`.
- **Release notes.** A shipping change whose pull request description proposes no
  version and no `CHANGELOG.rst` bullets gets a finding. A run that edits `galaxy.yml`
  or `CHANGELOG.rst` itself gets a blocking one.
