# Engineering conventions for factory runs

`AGENTS.md` is the full policy. This file is the short list a run follows before its
work is pushed. Answers to what a run may do without asking are in
`.archon/sdlc/policy/rulings.md`.

## Checks before a push

1. Prepare the environment once per checkout:

   ```bash
   uv sync --locked
   source .venv/bin/activate
   export ANSIBLE_HOME="$PWD/.ansible" ANSIBLE_LOCAL_TEMP="$PWD/.ansible/tmp"
   ```

   Molecule's docker driver talks to the daemon `DOCKER_HOST` names, or
   `/var/run/docker.sock` without it. It ignores `docker context`. Check that daemon
   before the first scenario:

   ```bash
   echo "DOCKER_HOST=${DOCKER_HOST:-unset}"
   docker info --format '{{.ServerVersion}} {{.Architecture}}'
   ```

   The factory host sets `DOCKER_HOST` for runs. Do not change it in a run.

2. Run `pre-commit run --all-files`. Every hook must pass; commit what a hook fixed.
3. For each role with a changed file under `roles/<role>/`, run every scenario that
   `.github/molecule-scenarios.yml` lists for the role, except the ones `rulings.md`
   leaves to CI:

   ```bash
   cd roles/<role>
   INSTANCE_ID="$(openssl rand -hex 4)" timeout 3600 molecule test -s <scenario> \
     2>&1 | tee "$ARTIFACTS_DIR/molecule_<role>_<scenario>.log"
   ```

   Run the scenarios one after another in the foreground. A role that is not listed in
   that file runs all of its scenarios. On an arm64 host the amd64 test images run under
   emulation, so a scenario can take several times as long as in CI. That is expected,
   not a hang.
4. A scenario passes only when its log shows no `fatal:` line, no testinfra `FAILED` or
   `ERROR`, and `changed=0` in the idempotence step.
5. A broken host is not a scenario result. When `docker info` fails, the daemon reports
   an error, or `timeout` ends a scenario, do not push and do not leave the scenario to
   CI. Stop the round and report the command, the error and the log, so a maintainer
   can repair the host.
6. An `exec format error` means the daemon cannot run the image's platform. Check
   `DOCKER_HOST` first: it usually points at the wrong daemon. Only when the daemon
   `DOCKER_HOST` names cannot run the image either, record the exact error and leave
   the scenario to CI.

## What the run records

`implementation.md` gets a section "Local checks" with, for each scenario: the command,
the commit it ran at, and passed, failed, left to CI (with the rule), or not runnable on
this host (with the error). The pull request description repeats it as a checklist.

## Conventions reviewers check first

- Variables are named `role_<rolename>_...` and every one is in `defaults/main.yml`.
- Modules are called by their fully qualified name.
- A change to one role touches no other role.
- A new behaviour comes with a testinfra assertion and a README entry.

<!-- factory:profile:end -->

## This repository

The steps above assume Docker and Molecule scenarios inside each role. This collection
differs in both, and where it does, this part is what a run follows.

- **Environment.** After step 1, also source `ansible.env` from the repository root,
  as CI does through `molecule_env_file`:

  ```bash
  . ./ansible.env
  ```

  It sets `ANSIBLE_ROLES_PATH`, `ANSIBLE_LIBRARY` and `ANSIBLE_FILTER_PLUGINS` for
  Molecule. The Vagrant variables that `.envrc` sets on Apple Silicon
  (`VAGRANT_PROVIDER`, `VAGRANT_ALMA9_BOX`, `VAGRANT_ALMA10_BOX`,
  `VAGRANT_PROVIDER_ARGS`, `VAGRANT_PROVIDER_ARGS_2`, `VAGRANT_EXPERIMENTAL`,
  `DISABLE_SLURM_JOB_CONTAINER`) come from the factory host. Do not change them in a
  run. `pre-commit` is not in `pyproject.toml`; the host provides it.
- **Drivers.** No scenario uses Docker. `beegfs`, `doca` and `multirail` use Molecule's
  `vagrant` driver (libvirt, or the provider `VAGRANT_PROVIDER` names); `slurm` builds
  its cluster from Podman containers. In place of the `docker info` check of step 1,
  check what the changed role's scenarios need before the first one:

  ```bash
  vagrant --version && echo "VAGRANT_PROVIDER=${VAGRANT_PROVIDER:-libvirt}"   # beegfs, doca, multirail
  podman info --format '{{.Host.Arch}}'                                    # slurm
  ```

  Step 5 applies to them: a failing `vagrant`, provider or `podman` is a broken host,
  not a scenario result. Step 6 does not apply to the Vagrant scenarios: on Apple
  Silicon the boxes are arm64 and run natively.
- **Where the scenarios are.** Scenarios live in `extensions/molecule/<role>/<platform>/`
  and run from the repository root, not from `roles/<role>`. There is no
  `.github/molecule-scenarios.yml`: like CI, a run executes every scenario that
  `molecule list` reports for a changed role, except the ones `rulings.md` leaves to
  CI. Step 3's command becomes:

  ```bash
  molecule dependency -s <role>/<platform>
  timeout 3600 molecule test -s <role>/<platform> \
    2>&1 | tee "$ARTIFACTS_DIR/molecule_<role>_<platform>.log"
  ```

  Changed files in `extensions/molecule/` outside a role's directory, in `plugins/`,
  `tests/requirements.yml`, `pyproject.toml`, `uv.lock` or `ansible.env` make CI run
  every role's scenarios, and a run does the same. In CI a `doca` scenario takes about
  20 minutes.
- **Roles without a scenario.** `dell_dsu`, `rdma_exporter`, `rocev2` and
  `smartctl_exporter` have none. For them `implementation.md` records "no Molecule
  scenario", and the run adds `ansible-playbook --syntax-check` for each changed
  playbook in `playbooks/`.
- **Assertions.** The scenarios verify with Ansible, not testinfra: assertions are
  tasks in `extensions/molecule/<role>/playbooks/verify.yml` (for `slurm` also in
  `playbooks/tests/`). Where the profile says testinfra, it means these. A failed
  assertion shows as a `fatal:` line.
- **Variable names.** Role variables are prefixed with the role name only, such as
  `slurm_cgroup_config` or `beegfs_enable_quota` (`AGENTS.md`), not
  `role_<rolename>_`.
