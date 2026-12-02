# Archon factory

This directory configures [Archon](https://archon.diy)'s bundled SDLC queues for this
repository. With the two gates of the `vbc-factory` pack from
[`vbc-it/archon-factory`](https://github.com/vbc-it/archon-factory) they take an issue a
maintainer opens to a reviewed pull request:

1. `archon-intake` triages the issue and labels it with its route (`archon-ready`,
   `archon-plan`, `archon-investigate`, `archon-needs-contract`, `archon-blocked`).
2. `archon-build-queue` implements it in a worktree, runs the local checks in
   [`engineering.md`](engineering.md), opens a draft pull request and reviews it.
3. `vbc-factory-ready-gate` keeps the pull request in draft until the `ci / check`
   job is green at its head, and marks it ready only then.
4. `vbc-factory-review-gate` hands the pull request to the merge queue only once
   GitHub reports its required reviews as given (`reviewDecision` is `APPROVED`).
5. `archon-merge-queue` reads CI. Red that the change caused goes back to the build
   queue. It merges nothing on its own: `merge_lane` is `manual`, so it asks a
   maintainer, and `main` needs one approving review.

An issue from anyone not in `sdlc/policy/maintainers.json` gets
`archon-needs-maintainer` and starts nothing until a maintainer adds `archon-triage`.

## Files

| Path | Purpose |
|---|---|
| `packs/sdlc.yaml` | Settings of the bundled pack: CI source, lanes, protected paths. |
| `sdlc/policy/maintainers.json` | Whose issues are triaged and whose reviews count. Keep it equal to `CODEOWNERS`. |
| `sdlc/policy/*.md` | This repository's additions to the pack's triage, rulings, review and merge policy. |
| `engineering.md` | The checks a run makes before its work is pushed. |

The files come from the profile `profiles/ansible-collection` in `vbc-it/archon-factory`.
In each Markdown file the part above `<!-- factory:profile:end -->` is the profile and
stays identical to it; change it there. The part below, "This repository", is this
repository's own. The gates are not copied here: runs and bindings read them from a
checkout of `vbc-it/archon-factory`.

Archon reads the settings and policy files from `origin/main`. A change to them takes
effect once it is merged.

## Host setup

The queues run on one host that has Archon, `uv`, `pre-commit`, a checkout of
`vbc-it/archon-factory` (here `~/projects/archon-factory`), and the Molecule drivers:

- **Vagrant** with a provider for the `beegfs`, `doca` and `multirail` scenarios:
  libvirt on Linux, VirtualBox on Apple Silicon. The boxes come from the public
  Vagrant registry.
- **Podman** only if the host should run the `slurm` scenarios. Runs leave them to CI
  (see `sdlc/policy/rulings.md`): they need the internal Artifactory Slurm repository,
  which has x86_64 packages only.

No registry login is needed. Runs do not use direnv, so put the variables `.envrc`
sets on Apple Silicon into `~/.archon/.env`:

```bash
DISABLE_SLURM_JOB_CONTAINER=true
VAGRANT_PROVIDER=virtualbox
VAGRANT_ALMA10_BOX=bento/almalinux-10.1
VAGRANT_ALMA9_BOX=bento/almalinux-9.7
VAGRANT_PROVIDER_ARGS="check_guest_additions = false"
VAGRANT_PROVIDER_ARGS_2="check_guest_additions = false"
VAGRANT_EXPERIMENTAL=disks
```

Keep them in line with `.envrc`. Each scenario starts a VM with 2 to 4 GB of memory,
so size the build limit to the host.

Nothing starts until the trigger bindings are registered. From a checkout that tracks
`main`:

```bash
archon validate workflows
(cd ~/projects/archon-factory && archon workflow test vbc-factory)   # the gates' fixtures
archon trigger whoami
archon pack bindings sdlc \
  --repo github.com/CLIP-HPC/ansible-collection-hpc \
  --host "$(hostname -s)" --run-as <id from whoami> \
  --cwd "$PWD" --out ~/.archon/bindings/ansible-collection-hpc \
  --only intake,intake-issues,intake-labels,build-queue,build-after-intake,build-after-answer,build-pick,build-pick-after-build,merge-queue,merge-after-build,merge-after-checks,merge-after-answer,merge-pick,build-after-merge-return,discoveries
```

The gates are added to the generated bindings by hand. Every gate binding launches its
workflow with the workflow source `~/projects/archon-factory`.

- **Ready gate.** A run-ended binding that starts `vbc-factory-ready-gate` when
  `archon-build-queue` ends `ready`, mapping `number` from the build run, and a
  `check.changed` wake binding for its `checks` wait. Both set the input
  `required_checks` to `ci / check`, the job of the shared `ansible-collection.yml`
  workflow that sums up the others and reports on every pull request.
- **Review gate.** It sits between the build and the merge queue, so two generated
  bindings change and one is added:
  - `merge-after-build-ready`: launch `vbc-factory-review-gate` instead of
    `archon-merge-queue`, map `number` from the build run as the ready gate's binding
    does, and set `merge_queue_binding` to the absolute path of the `merge-queue`
    binding file.
  - A new fire-only binding with the same shape as the `merge-queue` binding that
    launches `vbc-factory-review-gate` with the inputs `repo_host`, `repo_path` and
    `merge_queue_binding`.
  - `merge-pick`: set its `merge_queue_binding` input to that review-gate binding
    file. Every 30 minutes the backstop then starts the review gate, not the merge
    queue, for each item the merge stage has. That is how an approval given later
    reaches the merge queue.

  `require_review` stays `true`: `main` requires a review. Give the review-gate
  bindings their own resource, such as
  `vbc-factory:github.com/CLIP-HPC/ansible-collection-hpc:review-gate`, so a gate pass
  never waits behind the merge run it starts. The pack's guide at
  <https://archon.diy/guides/sdlc-operations/> explains how to register bindings and
  how many runs to allow at once.

The wake watcher and timer jobs record the Archon binary's versioned path. After an
Archon upgrade, install them again:

```bash
ARCHON_WEBHOOK_SOURCES=$HOME/.archon/sources.json archon workflow wake schedule install
archon trigger schedule install --config <each timer binding file>
```

## Operating it

```bash
archon workflow attention          # what waits for a person
archon state get work/<issue>      # where an issue stands
archon workflow run vbc-factory-ready-gate --workflow-source ~/projects/archon-factory \
  --input number=<issue> --input required_checks="ci / check" --item issue-<issue>
archon workflow run vbc-factory-review-gate --workflow-source ~/projects/archon-factory \
  --input number=<issue> --input merge_queue_binding=<merge-queue binding file> \
  --item issue-<issue>
```

To stop work on an issue, cancel its run with
`archon workflow cancel --item issue-<issue>`, or answer its question with `park`.
