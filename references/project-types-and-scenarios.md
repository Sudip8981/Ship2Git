# Project types and repository scenarios

Apply with [the main skill](../SKILL.md). These are decision guides, not shell
permissions or approval to execute project code.

## Detect the project before choosing packaging

Use authorized files and project instructions as evidence. Multiple rows may
apply. A filename is a clue, not proof; do not execute scripts or import code to
identify the project. Ask only if uncertainty affects publication or checks.

| Type | Typical evidence | Relevant packaging and validation |
| --- | --- | --- |
| Software applications and libraries | Build manifests, source, tests, entry points | Setup, supported runtime, API/use examples, actual test commands; no package-registry release implied |
| AI and machine learning | Inference/training code, notebooks, model or dataset references | Model/data provenance and licenses, hardware, cost/privacy limits, reproducibility; exclude weights/data unless specifically cleared |
| Agent Skills and AI instructions | `SKILL.md`, frontmatter, references, prompt files | Whole installable unit, relative links, license notices, host locations, discovery limits; no fabricated activation claim |
| Documentation and knowledge bases | Markdown, navigation, source citations | Navigation, authorship, attribution, link checks, scope and freshness; no invented software runtime |
| Web applications and UI | Routes, UI components, assets, frontend manifests | Local preview/build guidance, asset rights, environment examples; authorized screenshots only; publication is not web deployment |
| Automation and scripts | Shell scripts, jobs, configuration | Platform/prerequisites, inputs, outputs, side effects, permissions, safe examples; inspect before running |
| Templates and developer resources | Placeholders, scaffolds, reusable configs | Customization steps, substitution checks, limitations, and examples; repository-template designation is separate |
| Other or mixed projects | Several of the above or nonstandard content | State evidence, combine only relevant sections, and identify unknowns instead of imposing a software template |

Document actual checks; do not add dependencies, workflows, screenshots, or sample
data simply to make the repository look complete.

## Select the Git scenario

### 1. New project without Git initialization

In Prepare, inspect the non-Git source and approved destination; propose ignore
rules, a file allowlist, license, default branch, and initial publication history.
Do not initialize Git in a home, credentials, or assistant-settings root.
After exact-plan approval, initialize only the intended project/publication
directory, stage explicit paths, inspect the actual diff, commit, create the
approved remote if needed, and push normally. Creation order may follow tool
requirements, but must remain inside the approved plan.

### 2. Existing local Git repository

Inspect status, branch, remotes, index, relevant diffs, and all outgoing commits.
Review every commit and file change the proposed tip makes newly reachable from
the destination branch relative to its verified remote tip, including merged
side-branch ancestry, historical file contents, renames, and deleted files.
For a new branch, inspect the proposed tip's complete ancestry. A latest-commit
review, final snapshot, or tip-to-tip diff alone is insufficient. Missing or
shallow history blocks publication until authorized inspection is complete.
An allowlist for the new commit does not restrict older reachable history.
Do not replace an existing remote or change author identity globally. Preserve
history unless a separately approved plan explicitly changes it.
Inspect separate push URLs and refspecs, not just the fetch remote. Use explicit
approved branch refs and check automatic tag, mirror, and submodule settings so
an ordinary push cannot silently publish additional refs or repositories.

### 3. Existing GitHub repository

Read live metadata, default/protected branch rules where accessible, target refs,
contents, license, and contribution conventions during authorized preflight.
Never infer nonexistence from an authentication, permission, or ambiguous lookup
failure. Distinguish an empty repository from one with commits. Record the
expected branch base in the plan; never blindly overwrite remote contents.

### 4. Uncommitted or already-staged local changes

Separate approved publication changes from unrelated work. Read both staged and
unstaged diffs; preserve the index and worktree. If pre-existing staged changes
cannot be safely separated, stop for a decision or propose an isolated publication
copy with its own explicit allowlist. Do not silently include, unstage, stash, or
discard the user's work. Approval for a new snapshot must explain any omitted
history and must not hide a leak or ownership issue.

### 5. Remote has newer or divergent commits

Inspect live refs and compare ancestry with available Git objects; an authorized
fetch may be needed during Publish preflight and updates local tracking refs.
Do not rely only on stale local tracking branches. Preserve remote work; propose
a specific integration or branch/PR plan. Do not automatically pull, merge, or
rebase. If the remote base changes after approval, stop and revise the plan.
A normal non-force push is a guard, not permission to skip the base comparison.

### 6. Push rejection or uncertain creation/push result

Before any retry, inspect live repository existence, owner, branch SHA, and
contents with the intended identity. If the intended result already exists,
verify it instead of repeating the write. If not, diagnose permissions, branch
rules, size limits, or divergence without bypassing restrictions. Resume only if
the action still matches the approved plan; otherwise obtain revised approval.
If live state cannot be read, report Blocked and do not retry blindly.

For a partially completed publication:

1. Reconcile the approved plan with the local commit, worktree/index, and live
   repository identity, visibility, branches, full SHAs, file contents, and metadata.
   Record each step as completed, incomplete, or uncertain using observed evidence;
   never treat a tool receipt as proof of completion.
2. If repository creation succeeded but push did not, reuse the verified intended
   repository. Confirm that it is the approved target and has no conflicting work;
   do not create a duplicate or assume an unexpected existing repository is yours.
3. If the intended commit already exists locally, reuse it rather than committing
   the same changes again. If the live branch already matches the intended commit
   and contents, skip the push. If only approved metadata remains, update only that
   metadata. Do not repeat successful steps or delete a partial repository to restart.
4. Resume an incomplete push only if the remote base, identity, contents, and plan
   still match approval. Stop for unexpected commits, mismatches, sensitive findings,
   or changed scope and obtain revised approval where appropriate. If a necessary
   observation is unavailable, report Blocked rather than guessing.
5. Verify the final live result and disclose any incomplete steps. In Verify mode,
   only report the recovery plan; performing remaining writes requires Publish
   mode and a still-valid exact-plan approval.

### 7. Secrets in current files

Stop publication. Do not print or upload the secret. Explain the affected scope
without disclosing its value, recommend provider-side revocation/rotation where
appropriate, and request approval for local remediation. Inspect tracked status
and outgoing history before considering a later push. Redaction in a report is
not remediation of the source.

### 8. Secrets in Git history

Deleting the current file or adding an ignore rule does not remove old content.
Stop publication and advise appropriate credential revocation/rotation. History
rewriting or a separately prepared clean snapshot requires specific approval and
rights/provenance review; it is not a routine publishing step. Existing remote
copies, forks, caches, and clones may remain exposed. Never claim complete removal
from merely rewriting local history.

### 9. Existing branches and protected default branches

Preserve the current branch and uncommitted changes. Follow repository policy and
the approved target. Use an authorized feature branch and pull request if direct
default-branch updates are restricted. If that path was not approved, revise the
plan instead of bypassing protection or silently choosing another branch.
Verify the pushed branch/PR head separately from merge status and default branch.

### 10. Non-Git source directories

Treat folder contents as the source, not a clean Git worktree. Check nested
repositories, generated files, hidden configuration, credentials, and adjacent
projects without expanding the authorized scope. Prefer a separate publication
directory when the source includes assistant settings or other private material.
Plan an explicit snapshot; do not recursively upload a parent directory.
State that pre-existing history and Git-based change protection are unavailable.

## Linked content and execution side effects

- Inspect hidden and tracked-but-ignored content as well as visible files.
  Notebook outputs, local configuration, logs, database snapshots, and generated
  artifacts can contain private information even when their source code does not.
- Inventory symbolic links and Windows junctions/reparse points without following
  them outside the authorized source. Do not recursively copy linked content
  blindly. Stop for a decision if its inclusion or target cannot be safely reviewed.
- Review submodule URLs and pinned commits and any nested repositories. A parent
  push does not publish an unavailable submodule; nested `.git` content must not
  be accidentally bundled. Do not initialize, fetch, or recursively push them
  without scope and access approval.
- Git LFS pointers are not the underlying objects. Confirm that referenced objects,
  licensing, availability, access, size limits, and possible transfer/storage costs
  are covered before claiming a complete publication. Do not silently add LFS,
  upload large assets, or enable paid storage to bypass a rejection.
- Review relevant hooks and filters before staging, checking out, testing, or
  pushing. These operations can execute code or contact services. Do not bypass
  organization-required controls, execute unreviewed automation, or disable hooks
  globally; stop and agree on a safe scoped path when their effects are unapproved.

## Approval consistency check

Before asking for publication approval, confirm that the file manifest, outgoing
history, identity, destination, license, branch plan, and evidence agree. After
approval, routine approved staging/commit/push/verification needs no conversational
reconfirmation. Host permission dialogs still apply. New sensitive findings,
changed remote bases, added files, rights uncertainty, or destructive operations
stop the routine flow; approval of a general publishing goal is not a waiver.
