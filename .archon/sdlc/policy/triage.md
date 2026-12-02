# Triage policy

Additions to the SDLC pack's default triage policy. `AGENTS.md` and `README.md` are
this project's direction documents.

- **Ready.** An item is ready when it names the role it changes and the behaviour a
  playbook or host shows afterwards. A bug also needs a way to recognise the fix: a
  reproduction, a failing Molecule scenario or a log.
- **One role per item.** An item that needs changes in several roles is planned, and
  the plan says why one pull request is right or how the item splits per role.
- **Needs a maintainer's ruling.** Unless `rulings.md` or the item already records
  one, these wait for a maintainer:
  - a change to a path that `.archon/packs/sdlc.yaml` lists as protected;
  - a new role;
  - renaming or removing a role variable, changing a default, or dropping a platform;
  - excluding a role or scenario from CI.
- **Human-only items.** Releases, tags, the `galaxy.yml` version, `CHANGELOG.md`
  entries and repository settings are a maintainer's work, never a run's. An item that
  only asks for them waits for a maintainer.
- **Not build work.** An evaluation, a design question or a note with no outcome to
  deliver is not routed to the build queue. It waits for a maintainer, with the
  decision it needs named.

<!-- factory:profile:end -->

## This repository

- **Roles.** `beegfs`, `dell_dsu`, `doca`, `multirail`, `rdma_exporter`, `rocev2`,
  `slurm` and `smartctl_exporter`. A change to a collection plugin in `plugins/` or a
  playbook in `playbooks/` names that file in place of a role.
