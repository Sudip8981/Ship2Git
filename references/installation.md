# Installation and discovery

Install Ship2Git's seven package files into a directory named
`github-project-publishing`. The source repository folder may be named `Ship2Git`;
the installed name must match the skill identifier in `SKILL.md`.

No executable install script, API key, package installation, or pre-approved
shell permission is included. The commands below are examples for a separately
authorized local copy, not commands automatically run by the skill.

## Obtain an authorized local copy

1. Obtain the Ship2Git repository from a source you have verified. When a public
   repository is available, use its **Code > Download ZIP** option and extract the
   archive, or use your usual Git client to clone it into a separate `Ship2Git`
   directory. This draft does not claim that a public repository already exists.
2. Locate the package root: `README.md`, `SKILL.md`, `CHANGELOG.md`, and `LICENSE`
   must be directly inside it, alongside `references` and `versions`.
3. Use that directory as the source. A clone can be named `Ship2Git`; an extracted
   archive might be `Ship2Git-main`. Change only the source path in an example to
   match your actual location; no source-folder rename is necessary.

Downloading or cloning is a separate network action. The local copy examples do
not download anything, initialize Git, change authentication, or install tools.

## Supported-location guidance

Use only a location your host/version actually supports:

| Host | Personal location | Project location |
| --- | --- | --- |
| GitHub Copilot, where supported | `~/.copilot/skills/github-project-publishing/` | `<project>/.github/skills/github-project-publishing/` |
| Claude Code, where supported | `~/.claude/skills/github-project-publishing/` | `<project>/.claude/skills/github-project-publishing/` |
| Other assistants, including ChatGPT | Only a product-documented location/import, if supported | No Ship2Git-specific route validated |

`~` means your home directory; `<project>` is a repository you are authorized to
modify. Review project-level instructions before committing them for collaborators.
Personal skills on a laptop are not automatically available to remote/cloud agents.

As recorded on 2026-12-04, Copilot discovery and activation passed in the tested
local environment. Claude and ChatGPT remain pending independent validation.
Claude Code paths are not instructions for every Claude product, and ChatGPT
must not be treated as Codex. See the [validation scope](../README.md#host-compatibility-and-validation-status).

## Mandatory checks before copying

Complete these checks before using either a file manager or the examples below:

1. Inspect the source and confirm the seven-file package listed in the
   [README](../README.md#documentation-and-package-structure). Review its contents;
   preserve `LICENSE`, `references`, and `versions`.
2. Check both full absolute paths, all their existing ancestors, and every source
   file/directory to be copied. Stop for symbolic links, junctions/reparse points,
   dangling links, unexpected file types, or paths you cannot safely inspect.
   Do not follow links outside the authorized source.
3. Ensure source and destination are different and neither is inside the other.
   Resolve `.` and `..` before comparison; consider case-insensitive paths where
   applicable. If overlap cannot be ruled out, stop.
4. Refuse an existing destination, including an empty directory or dangling link.
   For an update, compare installed files and obtain approval for exact
   replacements instead of overlaying or deleting the installation.
5. Confirm the intended host and personal/project scope. Authorize creation of
   that destination and the seven-file copy. Do not copy `.git`, adjacent projects,
   credentials, or other repository-only material.

These are mandatory manual preconditions, not capabilities supplied by a
security sandbox. The examples add overlap and overwrite guards but do not
replace a complete linked-path/ancestor review. Avoid concurrent changes to the
source or destination while copying.

## Manual installation on any platform

Create a new destination named `github-project-publishing` under your chosen
supported skills directory. Copy the seven files, preserving the `references`
and `versions` subdirectories, **directly into that destination**.

For example, copy the contents of `Ship2Git`, not the containing `Ship2Git`
directory itself. The result must be
`<skills-directory>/github-project-publishing/SKILL.md`, not
`<skills-directory>/github-project-publishing/Ship2Git/SKILL.md` or
`<skills-directory>/github-project-publishing/github-project-publishing/SKILL.md`.
Compare the copied files with their source before first use.

### Windows PowerShell example

After the mandatory checks, use an explicit source path. This example assumes
`C:\Downloads\Ship2Git` and a new personal Copilot destination. For an extracted
archive, change the source to its actual path, such as `C:\Downloads\Ship2Git-main`.
It does not depend on your current working directory.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $source = [IO.Path]::GetFullPath('C:\Downloads\Ship2Git').TrimEnd('\')
    $parent = Join-Path $HOME '.copilot\skills'
    $target = [IO.Path]::GetFullPath(
        (Join-Path $parent 'github-project-publishing')
    ).TrimEnd('\')
    $comparison = [StringComparison]::OrdinalIgnoreCase
    if ($source.Equals($target, $comparison) -or
        $source.StartsWith($target + '\', $comparison) -or
        $target.StartsWith($source + '\', $comparison)) {
        throw 'Source and destination overlap'
    }
    if (Test-Path -LiteralPath $target) {
        throw 'Installation exists; compare and preserve local changes first'
    }
    $files = @(
        'README.md', 'SKILL.md', 'CHANGELOG.md', 'LICENSE',
        'references\installation.md',
        'references\project-types-and-scenarios.md', 'versions\SKILL.v1.md'
    )
    foreach ($relative in $files) {
        $item = Get-Item -LiteralPath (Join-Path $source $relative) -Force
        if ($item.PSIsContainer -or
            ($item.Attributes -band [IO.FileAttributes]::ReparsePoint)) {
            throw 'Expected an ordinary source file'
        }
    }
    New-Item -ItemType Directory -Path $parent -Force | Out-Null
    New-Item -ItemType Directory -Path $target | Out-Null
    New-Item -ItemType Directory -Path (Join-Path $target 'references'),
        (Join-Path $target 'versions') | Out-Null
    foreach ($relative in $files) {
        $from = Join-Path $source $relative
        $to = Join-Path $target $relative
        Copy-Item -LiteralPath $from -Destination $to
        if ((Get-FileHash -LiteralPath $from).Hash -ne
            (Get-FileHash -LiteralPath $to).Hash) {
            throw 'Copied file differs from source; stop and inspect'
        }
    }
    'Seven files copied and compared; host discovery still needs confirmation.'
}
```

The target directory is created without `-Force`, so an existing entry, including
a dangling target link, must not be reused. The earlier manual ancestor checks
remain necessary. Only the seven named files are copied, not a clone's `.git`.
For Command Prompt users, use File Explorer for this copy or translate using
verified Windows paths; do not paste PowerShell syntax into `cmd.exe`.

### macOS or Linux shell example

After the same mandatory checks, use a POSIX-compatible shell. Change
`$HOME/Downloads/Ship2Git` to the actual absolute source path if necessary.
The subshell confines error-handling settings and refusal exits to this example.

```sh
(
    set -eu
    source_dir="$HOME/Downloads/Ship2Git"
    parent="$HOME/.copilot/skills"
    target="$parent/github-project-publishing"
    case "$source_dir/" in
        "$target/"*) printf '%s\n' "Source and destination overlap" >&2; exit 1 ;;
    esac
    case "$target/" in
        "$source_dir/"*) printf '%s\n' "Source and destination overlap" >&2; exit 1 ;;
    esac
    if [ -e "$target" ] || [ -L "$target" ]; then
        printf '%s\n' "Installation exists; compare local changes first" >&2
        exit 1
    fi
    files='README.md SKILL.md CHANGELOG.md LICENSE
references/installation.md references/project-types-and-scenarios.md
versions/SKILL.v1.md'
    for file in $files; do
        if [ ! -f "$source_dir/$file" ] || [ -L "$source_dir/$file" ]; then
            printf '%s\n' "Expected an ordinary source file: $file" >&2
            exit 1
        fi
    done
    mkdir -p "$parent"
    mkdir "$target"
    mkdir "$target/references" "$target/versions"
    for file in $files; do
        cp "$source_dir/$file" "$target/$file"
        if ! cmp -s "$source_dir/$file" "$target/$file"; then
            printf '%s\n' "Copied file differs from source; stop and inspect" >&2
            exit 1
        fi
    done
    printf '%s\n' "Seven files copied and compared; confirm host discovery next."
)
```

Change the destination deliberately for another host or project installation.
If either example fails after creating part of the destination, stop and inspect
that partial copy. Do not rerun it as an overwrite, automatically delete it, or
claim installation success.

These revised examples have been statically reviewed, not executed as part of
this documentation update. They do not establish installation success or behavior
on each OS. Previously verified Copilot discovery/activation is separate evidence,
not a test of these copy examples.

## Discovery and first use

Start a new session or use the host's documented refresh method. Ask the assistant
to list its available skills and confirm `github-project-publishing` is discovered.
Then request: "Use github-project-publishing in Prepare mode to explain its
workflow. Do not change files, execute commands, or access GitHub."

Folder existence and valid Markdown do not establish discovery or activation.
If unavailable, inspect the host's supported format, nesting, settings, and policy;
do not invent an activation command. If the host supports no skills, the user may
provide the instructions and relevant references as ordinary context, subject to
that host's instruction hierarchy and permissions. Do not claim native activation
or assume that manual context sharing provides local filesystem or GitHub access.
