# Ship2Git

**GitHub Project Publishing**

Version 2 - Draft for user review.

Ship2Git is a reusable Agent Skill that helps an AI assistant prepare a project
for GitHub, publish only an approved scope, and verify the actual remote result.

- Turn a publishing goal into a clear plan, file manifest, and acceptance checks.
- Choose documentation and checks that fit the project instead of adding every
  possible template.
- Get an evidence-based handoff that distinguishes publication from installation,
  CI, application correctness, and deployment.

Start with [installation and a safe quick start](#installation-and-safe-quick-start).
Read [the skill](SKILL.md) when you need the full operating instructions.

## What Ship2Git does and who it helps

Ship2Git gives developers and maintainers a repeatable workflow for publishing
software, libraries, AI projects, Agent Skills, documentation, websites, scripts,
and reusable resources. It helps both first-time publishers who need a clear
sequence and experienced users who want explicit scope and verifiable results.

The assistant adapts to the project, operating system, available tools, and
authentication methods. It does not assume access to another assistant's files,
conversations, credentials, or local environment. It is instructions for a capable
assistant, not a standalone publishing application.

**Ship2Git** is the project name. The technical skill identifier and installed
directory name remain **`github-project-publishing`**.

## Host compatibility and validation status

Status recorded on **2026-12-04**:

| Host | Ship2Git validation status | Scope and limitation |
| --- | --- | --- |
| GitHub Copilot | Discovery and activation verified in the tested local environment | This does not establish support across every Copilot surface/version, a fresh installation, or end-to-end publication and recovery. |
| Claude | Pending independent validation | Documented filesystem locations apply to Claude Code only; they are not instructions for every Claude product. |
| ChatGPT | Pending independent validation | No Ship2Git-specific native installation/import route has been validated. ChatGPT and Codex are different products; do not assume shared paths or capabilities. |

Portable instructions and valid Markdown do not guarantee host compatibility.
The [installation guide](references/installation.md) explains supported-location
guidance and how to distinguish file placement from actual discovery.

## Installation and safe quick start

1. Obtain an authorized repository copy or extract its archive. The source folder
   may be named `Ship2Git` or `Ship2Git-main`; it must contain `SKILL.md` and this
   README directly inside it.
2. Follow the [installation guide](references/installation.md). Check for linked
   or overlapping paths, refuse an existing destination, and copy all seven
   package files without copying Git metadata or unrelated files.
3. Use a host-supported destination named `github-project-publishing`. For
   personal Copilot use, this is `~/.copilot/skills/github-project-publishing/`;
   on Windows it is typically
   `C:\Users\<you>\.copilot\skills\github-project-publishing\`.
4. Start a new assistant session or use its documented refresh method. Confirm
   that `github-project-publishing` appears in its available skills before use.

The installed file must be
`<skills-directory>/github-project-publishing/SKILL.md`, not
`<skills-directory>/github-project-publishing/Ship2Git/SKILL.md` or another nested
copy. Source-folder naming does not change the technical identifier.

Begin with a local, read-only Prepare request. Replace the placeholder with a
project you are authorized to inspect:

```text
Use github-project-publishing in Prepare mode for [local project path].
Inspect it read-only and propose a publication plan with a file allowlist,
risks, and acceptance checks. Do not edit files, execute project code,
access GitHub, commit, or push.
```

Expect a proposed scope and explicit unknowns, not a publication claim. Inspect
the report before authorizing any preparation changes or moving to Publish.

## Prepare, Publish, and Verify

| Mode | What happens | Boundary |
| --- | --- | --- |
| **Prepare** | Inspect locally, identify the project type, prepare authorized documentation, validate contents, and propose a publication plan | Local-only; no commits, pushes, or remote writes. A read-only request also prohibits edits. |
| **Publish** | Perform authorized read-only preflight, request explicit approval of the exact plan, then execute approved steps and verify delivery | No commits or remote writes before exact-plan approval. Stop for changed scope, unmet gates, or uncertain remote state. |
| **Verify** | Inspect the authorized live repository and available local evidence | Read-only; no repairs, commits, retries of writes, or publication actions. |

Request any mode independently. Verification reports **Verified**, **Failed**,
**Not checked**, or **Blocked**, with evidence and limitations.

For a prepared project, request preflight and the plan first:

```text
Use github-project-publishing in Publish mode for [prepared project]
at [host/owner/repository]. Perform read-only identity and remote preflight,
then present the exact plan for approval before any commit or remote write.
```

```text
Use github-project-publishing in Verify mode for [repository URL].
Read-only compare it with [expected revision/manifest].
Report evidence and unknowns. Do not change anything.
```

## Worked example: a fictional documentation project

**Illustrative only:** the project, findings, and proposed output below are
fictional. They are not an execution log, test result, or publication.

User request:

```text
Use github-project-publishing in Prepare mode for C:\Projects\weather-notes.
Inspect read-only and plan a public GitHub repository under [approved owner].
Do not edit files, execute project code, access GitHub, commit, or push.
```

Illustrative plan:

| Part | Proposed result |
| --- | --- |
| Publication scope | `README.md`, `LICENSE`, and `docs/usage.md` only |
| Exclusions | `.env`, private notes, local exports, and unrelated files |
| Risks identified | The fictional `.env` may contain credentials; exclusion alone would not remove it from existing Git history. Ownership of the proposed documentation still needs confirmation. |
| Unverified facts | Live account, repository availability, creation permissions, and remote state have not been checked in local-only Prepare. |
| Acceptance checks | Review ownership and license, inspect every outgoing file and commit where applicable, approve the manifest, and later compare the remote result with the approved revision. |
| Approval gate | Stop after the plan. Authorize read-only Publish preflight separately, then approve the exact publication plan before any commit or remote write. |

The exact plan must identify the host, owner/repository, visibility, authenticated
identity, included/excluded files, outgoing history, license, commit/push scope,
risks, and uncertainties. A general request to publish is not approval of an
unspecified plan.

## Security safeguards and limitations

The skill requires the assistant to:

- Verify the actual GitHub identity, owner, permissions, destination, and remote
  result; distinguish CLI identity from Git transport credentials.
- Preserve uncommitted and unrelated work; use explicit file allowlists and inspect
  staged changes rather than blindly using `git add .`.
- Review all commits and file changes newly reachable from the destination branch,
  not just the current files or latest commit.
- Protect secrets and private data; never request passwords or access tokens in
  chat or silently switch global authentication.
- Stop for unresolved ownership or redistribution rights, sensitive findings,
  or uncertain remote state.
- Avoid reset, clean, stash, force-push, or history rewriting without specific
  approval; inspect partial results before resuming only unfinished approved steps.

Material scope changes need renewed approval. Sensitive-data remediation, license
or visibility changes, destructive Git actions, history rewriting, paid services,
and deployment require separate specific approval. Routine steps within an
approved exact plan do not need repeated conversational approval, but approval
never overrides host confirmations, organizational policies, permissions, or
security controls.

Ship2Git is instructions, not a publishing application or security sandbox.
It does not supply credentials, install tools automatically, bypass permissions,
deploy applications, publish packages, or activate paid services as a side effect.
Spending and out-of-scope actions are never implicitly approved.

It does not guarantee stars, reach, security, compatibility, or production
readiness. Remote publication is distinct from passing CI, successful
installation, correct runtime behavior, and deployment. Checks must be reported
honestly; these examples are not runtime test results.

## Documentation and package structure

The package root contains `README.md` and `SKILL.md` as siblings. A single-skill
repository can use that root as the installable unit; `skills/<skill-name>/` is
an optional wrapper for a larger repository, not an extra installation layer.
An installed personal copy is not itself a separate Git publication checkout.

```text
README.md
SKILL.md
CHANGELOG.md
LICENSE
references/
  installation.md
  project-types-and-scenarios.md
versions/
  SKILL.v1.md
```

Use [the main skill](SKILL.md) for the operating contract,
[installation and discovery](references/installation.md) for setup, and
[project types and repository scenarios](references/project-types-and-scenarios.md)
for edge cases. The [publication section](SKILL.md#6-publish-only-the-approved-scope)
and [recovery guide](references/project-types-and-scenarios.md#6-push-rejection-or-uncertain-creationpush-result)
explain partial-publication handling.

## Contribution, help, and reporting

Focused documentation fixes, clearer examples, and reproducible host reports are
useful contributions. Explain the problem, proposed scope, changed files, checks,
and limitations. Preserve the Version 1 archive and distinguish new evidence from
untested compatibility claims. Contribute only material you have the right to
share. Identify any applicable third-party licenses or restrictions.

Use the repository's Issues tab for non-sensitive questions or bug reports **if
it is enabled**. Use a pull request if the repository accepts that contribution
route. If a route is unavailable, follow contact instructions actually provided
by the maintainer; no alternative address or channel is claimed here.

Include the host/product and version, operating system, skill version, sanitized
reproduction steps, authorized scope, expected versus actual behavior, and relevant
non-sensitive evidence. Remove credentials, private paths, and personal or
organizational data from reports.

Do not publish secrets or sensitive vulnerability details in an issue or pull
request. Use only a maintainer-confirmed private reporting route. If none is
announced, do not upload sensitive details or assume private vulnerability
reporting is enabled. This draft does not promise Discussions, a private channel,
a response time, or a support commitment.

## License and changelog

This review draft is licensed under the [MIT License](LICENSE). Personal and
commercial use, modification, redistribution, and incorporation into other
projects are permitted subject to its terms, including retaining the copyright
and permission notices in copies or substantial portions. The package is
provided "AS IS", without warranty; see the license for the complete terms.

Copyright (c) 2026 sudip8981

See the [changelog](CHANGELOG.md) and [unchanged Version 1 archive](versions/SKILL.v1.md)
for the skill's evolution. Version 2 remains a draft for user review. Public
GitHub visibility is approved, but this documentation does not establish
publication; uploading requires an approved exact plan and current preflight.
