# Changelog

## Version 2 - 2026-12-04

Status: Draft for user review.

Earlier Version 2 preparation, before final licensing confirmation:

- Adds independently invocable Prepare, Publish, and Verify modes.
- Introduces a two-phase workflow with one explicit exact-plan publication
  approval, followed by routine execution; material changes require new approval.
- Detects project types and tailors packaging instead of forcing software layouts.
- Expands ownership, asset, dataset, model, attribution, and redistribution checks.
- Documents local/remote Git scenarios, dirty worktrees, remote divergence,
  protected branches, exposed secrets, and uncertain operation results.
- Adds platform-aware tool selection, installation guidance, and invocation examples.
- Standardizes remote verification with evidence and explicit statuses, separately
  reporting publication, CI, installation, runtime, and deployment.
- Preserves Version 1 safety gates, identity isolation, allowlists, and honest claims.
- Adds Ship2Git branding, the root README, precise source/install layout guidance,
  full newly reachable history review, and partial-publication recovery steps.
- Clarifies that one publication approval never bypasses host confirmations,
  organizational policy, permissions, or security controls.
- Resolves the repository-wrapper versus installable-unit distinction.
- Binds identity checks to the target host and distinguishes Git transport
  credentials, effective push URLs, explicit refs, and applicable permissions.
- Adds review of untrusted instructions, linked/hidden content, submodules, LFS,
  hooks, filters, and potentially unapproved execution or transfer side effects.
- Documents safe new-install/update boundaries and pending release/license
  decisions without selecting a license or claiming live publication tests.
- Makes POSIX copy refusals return failure and reject dangling target symlinks.

The [Version 1 backup](versions/SKILL.v1.md) is byte-identical to the inspected
original. This changelog does not claim successful host discovery, runtime
evaluation, or any GitHub publication of Version 2.

### MIT licensing and release preparation - 2026-12-04

- Records the owner's confirmation of full licensing authority over all six
  original package files, the MIT selection, and intended public GitHub visibility.
- Adds the standard [MIT License](LICENSE) with the confirmed notice:
  `Copyright (c) 2026 sudip8981`.
- Updates the README license summary, link, and package inventory.
- Preserves the main skill, both references, and the Version 1 archive unchanged.
  Version 2 remains a review draft; no GitHub publication is performed by this
  local preparation.

### Professional documentation improvement - 2026-12-04

This subsequent documentation-only update records existing validation evidence;
it does not change the skill's technical behavior or add host compatibility.

- Reorders the README around benefits, intended users, validation status,
  installation, a safe Prepare-first quick start, modes, and a fictional worked
  example with a publication scope, risks, and explicit approval gate.
- Records previously verified Copilot discovery and activation in the tested
  local environment; keeps Claude and ChatGPT pending independent validation.
  Distinguishes Claude Code locations from other Claude products and ChatGPT
  from Codex without claiming new installation or publication tests.
- Adds contribution, help, and sanitized reporting guidance without inventing
  enabled repository features, private channels, contact details, or response times.
- Updates installation guidance for a `Ship2Git` checkout or extracted archive,
  preserving the installed identifier `github-project-publishing`, mandatory
  linked-path and overlap checks, overwrite refusals, and whole-package layout.
  Copy examples name the seven package files and exclude Git metadata; they
  are statically reviewed examples, not executed installation tests.
- Changes only README.md, references/installation.md, and this changelog.
  Preserves SKILL.md, LICENSE, references/project-types-and-scenarios.md, and the
  Version 1 archive byte-for-byte, including the MIT copyright notice.
- Keeps Version 2 a draft for user review. No repository creation, commit, push,
  release, or publication is performed.
