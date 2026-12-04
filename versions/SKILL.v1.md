---
name: github-project-publishing
description: Prepare and publish a project or Agent Skill to GitHub with clear documentation, verified account ownership, explicit visibility and license decisions, scoped commits, and evidence-based delivery checks. Use with any capable AI assistant for a new repository or an approved update; never interpret planning as permission to publish.
---

# GitHub Project Publishing

Version: 1. Status: draft for user review.

## Purpose and boundaries

Turn an authorized project into a professional, understandable GitHub repository.
Work with the user's available assistant, tools, operating system, and repository
conventions. Do not assume shared conversations, local access, GitHub credentials,
or identical capabilities across AI tools.

Publishing source code is not deploying an application. Do not deploy, register
domains, enable billing, run paid services, or publish packages as a side effect.
Never guarantee stars, search ranking, adoption, security, or production readiness.

## 1. Confirm the publication contract

Confirm the source directory, destination GitHub host, exact owner and repository
name, new repository versus update, public/private visibility, license, and what
content may be uploaded. Ask about ambiguous ownership or licensing; do not infer
public visibility or a license from "publish."

For an existing repository, inspect its live state and preserve its established
license and conventions. A visibility change, license change, release/tag, Pages
site, workflow, or repository-template designation needs its own user decision.
Do not silently expand the upload to adjacent projects or private case studies.

Explain the network and publication actions, content exposure, and any cost risks.
Obtain explicit approval before upload; obtain separate approval for spending or
paid automation. Creating a draft locally does not authorize pushing it.

## 2. Verify identity without disturbing other accounts

Use the host's supported account selection or an existing isolated authentication
configuration. With GitHub CLI, verify the live authenticated identity using
`gh api user` before writes; inspect the target repository and remote as relevant.
Confirm the requested owner and authenticated account or authorized organization
access. A remembered account name is a clue, not proof of current authentication.

Never use an unrelated work account to publish a personal project, silently switch
global authentication, change account settings, or expose tokens. If environment
credentials override the intended account, isolate any adjustment to the current
process using an approved existing configuration. Do not read credential files.
If access is unavailable, stop for the host's supported sign-in flow; do not ask
the user to paste a token into chat or bypass an authentication refusal.

## 3. Inspect and protect the source

Read project instructions, relevant files, Git status, existing diffs, remotes,
branch, and relevant history where permitted. Identify source ownership, generated
files, secrets, private data, large artifacts, and publication restrictions.
For non-Git sources, state the lack of history and diff protection.

Preserve uncommitted and unrelated work. Never reset, clean, stash, overwrite,
rewrite history, or force-push without explicit approval for that operation.
Do not initialize a repository in a home, credentials, or assistant-settings
directory. For a standalone skill, use a separate publication directory and copy
only the approved skill files, preserving relative references and licensing.

Use an explicit file allowlist for a new publication. Review the exact staged
diff; do not blindly stage everything. A `.gitignore` does not untrack files or
remove secrets from history. Before pushing existing history, review what will
be uploaded. If sensitive material is found, stop publication and explain the
remediation decision; do not print the secret or silently rewrite history.

## 4. Package a useful repository

Adapt to the project rather than adding every possible template. Prefer:

- A clear README: name, user-approved tagline, problem solved, intended users,
  quick start, real examples, installation, limitations, and license.
- Accurate prerequisites and commands matched to the operating system.
- Relevant contribution guidance, issue templates, and a pull request template.
- Security reporting guidance that does not invent an email, private channel,
  enabled GitHub feature, or response-time promise.
- An approved license, sensible ignore rules, and a small changelog if useful.
- A concise repository description and relevant topics for honest discoverability.

For Agent Skills, keep the installable unit under `skills/<skill-name>/` with
valid YAML frontmatter, `SKILL.md`, required references, and license notices.
Document copying the whole unit, host-specific locations, refresh/discovery,
and the difference between local and cloud availability.

Preserve the source skill's wording and review status unless edits are requested.
Use hash comparison when claiming an unchanged copy. Date case studies and
distinguish supplied claims from observed results.

Do not fabricate badges, benchmarks, screenshots, testimonials, compatibility,
test results, or completed milestones. Use text or Mermaid when suitable; request
approval before paid imagery, external uploads, or new automation. Do not add CI
that executes unreviewed code or may consume credits without approval.

## 5. Validate before publication

Inspect the saved files, not only chat previews. Check relevant formatting,
frontmatter, local links, code fences, tables, installation layout, and examples.
For software, run approved existing checks when feasible, first reviewing their
side effects. Report unexecuted tests; do not install dependencies without scope.

Review the exact publication file list, staged diff, license, and a limited
secret-pattern scan if a suitable approved tool is available. Disclose that
pattern scans are not proof that no secrets exist. Verify copied files against
their originals when applicable.

## 6. Publish only the approved scope

Recheck identity and destination immediately before remote writes. Use available
native tools or Git/GitHub CLI according to host rules and user preferences.
Keep authentication isolated, commits scoped, and existing work intact.
Respect repository templates and host settings; do not bypass disabled features.

For a new repository, create the approved visibility and metadata, make a scoped
commit, and push normally. For an existing repository, use the authorized branch
or pull request flow; do not assume direct writes to the default branch.
Use the actual approved author identity and required co-author conventions.

If creation, push, or metadata changes fail or return uncertain results, inspect
the live target before retrying. Do not create duplicates or claim success from
a local commit alone.

## 7. Verify delivery and hand off

Verify the canonical repository URL, owner, visibility, default branch, license,
metadata, and remote commit SHA against the local intended revision. Check the
working-tree state and disclose remaining changes. Do not equate push success
with passing CI, successful installation, runtime correctness, or deployment.

Report the objective, files inspected and published, documentation added,
checks performed and results, data impact, security/privacy/cost implications,
limitations, canonical URL, verified revision, and explicit next step.
For a newly authored skill, show its full saved content in chat or an accessible
editor and stop for review. Do not publish that draft without separate approval.

## Reusable handoff prompt

```text
Prepare [source] for GitHub at [host/owner/repository].
Visibility: [explicit choice]. License: [approved choice].
Approved content: [allowlist]. Preserve: [existing work and constraints].
Current authority: [local preparation only OR approved publication scope].
Inspect first; verify the live account; preserve unrelated credentials.
Provide honest setup docs, examples, limitations, and appropriate templates.
Validate the saved files and exact staged diff before any approved push.
No destructive Git actions, paid services, deployment, or extra publishing.
Report evidence, canonical URL and remote revision, or the exact blocker.
```
