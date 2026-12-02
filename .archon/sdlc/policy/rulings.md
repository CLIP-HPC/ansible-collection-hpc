# Rulings

Standing answers for factory runs. They replace the interactive confirmations
`AGENTS.md` asks of an agent working with a developer.

- **May a run create a branch, commit, push and open a draft pull request without
  asking?** Yes. An issue a maintainer opened or promoted, and that intake routed, is
  the authorization. The run uses the branch Archon gave it and asks for neither a
  branch name nor a ticket number. When the issue names an `RFC-<n>` or `ISD-<n>`
  identifier, commit subjects and the pull request title carry it as a prefix.
- **May a run merge, tag or release?** No. Those are a maintainer's actions.
- **May a run edit `CHANGELOG.md` or the `galaxy.yml` version?** No. Both change only
  in a release. An acceptance criterion that asks for a changelog entry is answered in
  the pull request description instead.
- **Commit style?** One line, `type(scope): description`, where the scope is the role
  name or `collection`. Every commit leaves the role and its Molecule scenarios
  runnable.
- **Which Molecule scenarios does a run execute before it pushes?** Those in
  `.archon/engineering.md`, except the ones this repository's part below leaves to CI.
  The pull request description lists every scenario left to CI.
- **May a run add a Molecule scenario?** Yes, when the item needs one. It adds the
  scenario to `.github/molecule-scenarios.yml` in the same pull request, which makes
  it a protected-path change a maintainer approves.
- **May a run change another role to make its own change work?** No. It records the
  overlap as a discovery and stops on it.

<!-- factory:profile:end -->

## This repository

- **Scenarios a run never executes.** `slurm/rhel9` and `slurm/rhel10`. Their prepare
  step installs Slurm from the internal Artifactory repository
  `artifactory.imp.ac.at/localSLURM`, which has x86_64 packages only, and they start a
  six-container Podman cluster with fixed container and network names. CI runs them
  on its self-hosted runner. The pull request description lists them as left to CI.
- **Changelog and version.** `AGENTS.md` asks every change that ships to bump
  `version` in `galaxy.yml` and add a `vX.Y.Z` section to `CHANGELOG.rst` (this
  repository's changelog; the profile's `CHANGELOG.md` means this file). The ruling
  above still holds for a run: it changes neither file and writes the proposed
  version (patch, minor, or major for a **Breaking:** change) and the changelog
  bullets, prefixed with the role name, into the pull request description. A
  maintainer adds them before merging.
- **New scenarios.** A scenario here is a directory
  `extensions/molecule/<role>/<platform>/` that CI discovers with `molecule list`;
  there is no `.github/molecule-scenarios.yml` to update. The pull request description
  names a new scenario.
