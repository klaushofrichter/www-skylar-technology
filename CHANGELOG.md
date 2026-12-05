# Changelog

Versions are **generated at deploy time**, not carried in the sources: a merge
into `production` is tagged `vYYYY.MM.DD.N`, where `N` counts that day's
releases. Nothing needs bumping and nothing can be forgotten.

Each release's notes start with the commits since the previous one (each
commit's subject and message), followed by anything curated under Unreleased below.
The full history lives on
the [releases page](https://github.com/klaushofrichter/www-skylar-technology/releases);
this file is where notes are written *before* a release, not an archive of them.

<!-- Anything written under Unreleased is added to the next release's
     notes. Keep prose out of it unless you mean it to be published. -->
## [Unreleased]

- Release notes now open with "What changed": every commit since the previous release, its subject in bold and its message below (`scripts/release-notes.sh`, from kube-setup's repository baseline, requirement 8). They replace the plain list of commit titles; notes written here follow under "Notes".

