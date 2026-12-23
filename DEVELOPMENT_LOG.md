# AI Project --- Master Development & Learning Log

**Document version:** 2.0\
**Status:** Updated master log; product design and requirements consolidated\
**Last updated:** 21 December 2026\
**Project stage:** Product discovery and requirements definition; application implementation not yet started

> This is the project's single source of truth for decisions, setup,
> development, testing, debugging, deployment, maintenance, and
> learning. Keep it beginner-friendly and preserve history.

## 1. Permanent logging rules

For every meaningful step, record:

1.  What it is.
2.  What it does.
3.  Why the project needs it.
4.  Why it is being done now or deferred.
5.  Exact commands, code, configuration, and procedure.
6.  Beginner-friendly explanations of command names, flags, letters,
    abbreviations, short codes, symbols, file extensions, and important
    output.
7.  Actual result and exact output when available.
8.  Verification status.
9.  Decisions, alternatives, and reasoning.
10. Outstanding items.

### Status labels

-   **Proposed:** discussed, not carried out.
-   **Executed:** user confirms it was carried out.
-   **Failed:** an attempt did not work; preserve the command and error.
-   **Corrected:** a revised approach followed a failure.
-   **Verified:** the result was checked and the result was supplied or
    observed.
-   **Deferred:** intentionally postponed.
-   **Awaiting verification:** reported completed, but the relevant
    check is outstanding.

Never invent commands, outputs, versions, paths, or verification. If
historical information is unavailable, say so.

### Syntax explanations --- hardlocked

Explain technical shorthand consistently, both retrospectively and for
every future step. A flag can mean different things in different
commands, so explain it in context. Preserve exact commands and outputs.

### Mistakes and recovery history

Keep the correct current procedure first. Record mistakes separately at
the end of the relevant section, including failed commands, exact errors
where available, causes when known, corrections, and verification. Never
erase history or present a failed command as the recommended procedure.

### Version control and document releases

-   Git records meaningful changes as commits. A commit is a saved
    checkpoint with an ID, author, date, and description.
-   Use descriptive commit messages.
-   Push commits to the private GitHub repository once it exists and is
    connected.
-   Number deliberate document releases separately: for example, v1.0,
    v1.1, v1.2, then v2.0 for a major restructure.
-   Do not create a new numbered document release for every tiny edit.
-   Do not claim a file is version-controlled until it has actually been
    committed in Git.
-   Git alone is not an off-computer backup; push to the remote
    repository as well.

## 2. Product vision and scope

### Vision

Build an AI-powered platform that helps small-business owners who are
not technical or comfortable with complicated software to digitise,
operate, manage, and grow their businesses.

**Core philosophy:** The owner should not have to learn complicated
software; the software should understand the owner.

AI is intended to be the primary interface to the underlying business
application, not merely a chatbot over a complicated interface. The
platform should adapt to the business type and show only relevant
capabilities.

### Three broad pillars

1.  **Digital presence first:** business identity and branding help,
    social profiles, content, product photography/presentation,
    captions, scheduling, and publishing.
2.  **Business management, finances, and operations second:**
    products/services, pricing, stock/inventory, suppliers, purchases,
    sales, customers, invoices/receipts, payments, expenses, cash flow,
    profit/loss, reports, accounting/taxation, deadlines, operations,
    and employees where relevant. This is broader than accounting;
    products, stock, and operations matter.
3.  **Website and online infrastructure third/later:** website, domain,
    hosting, catalogue, online ordering, e-commerce, customer chat, and
    payments.

These are broad directions, not a final MVP.

### AI and data-integrity principles

-   AI interprets natural-language requests and asks for missing
    information.
-   AI can coordinate approved operations.
-   The language model must not invent records, balances, or
    calculations.
-   Deterministic application services validate and execute operations.
-   The database is the source of truth.
-   The owner approves consequential actions.
-   Potential inputs: text, voice, images, documents, receipts, and
    invoices.
-   Multilingual and location-aware support is intended from the
    beginning.
-   Separate timely alerts from a persistent **Suggestions &
    Progression** area. Explain recommendations and let the owner
    accept, postpone, or dismiss them.

### Not yet decided

Product name, exact MVP, first target business category, technology
stack, framework, database, AI model/provider, detailed architecture,
integrations, pricing, hosting, deployment, and security implementation
remain open. Do not treat proposals as decisions until the user approves
them.

### Learning and development workflow

The user wants guided incremental development ("vibe coding") while
understanding the work, not blindly accepting large code dumps.

Workflow: understand feature → requirements → design → code → explain
code → test/debug → review → commit.

Work one verified step at a time. Use simple English and explain
technical concepts as if teaching a complete beginner.

### Independent AI review

-   **Sage / ChatGPT:** product thinking, requirements, architecture
    discussions, guidance, teaching, continuity, debugging, and review.
-   **Claude:** independent technical review, codebase analysis,
    implementation assistance, debugging, and security/architecture
    critique.
-   The user/founder makes final decisions. Neither AI is automatically
    authoritative.
-   Investigate disagreements using evidence.
-   User selected Claude Sonnet 5.5, High effort as the default. Use
    Extra for major architecture decisions, security/data-integrity
    audits, major code reviews, and milestone/pre-launch reviews.
    Explicitly tell the user when to switch to Extra and when to return
    to High.
-   At the time of this log's creation, Claude had run out of messages;
    the user intends to use it as an independent checker after usage
    resets.
-   A Sage-like Claude persona may be created later; not current work.

## 3. Development machine and operating environment

### Machine

Reported machine: MacBook Pro, approximately 2018-era; Intel Core i7
6-core 2.2 GHz; 16 GB RAM; Intel x86_64; macOS Sequoia 15.8.3;
approximately 194 GB free storage at initial assessment.

The user may later move to Apple Silicon Mac or Windows. Cross-platform
portability is preferred.

### Shell

-   Shell: `/bin/zsh`.
-   `zsh` is the Z shell, which interprets commands.
-   `/bin` is a standard system directory; `/bin/zsh` is the shell
    program's path.

### Apple Command Line Tools

**Status:** Installed; version and path reported.

-   Path: `/Library/Developer/CommandLineTools`
-   Version: `16.4.0.0.1.1747106510`

These are Apple's command-line developer utilities. The exact
version-check command was not preserved.

### Git

**Status:** Installed; version reported.

-   Version: `2.39.5 (Apple Git-154)`

Git is version-control software. It records project changes and allows
review and restoration of earlier states. `Apple Git-154` identifies
Apple's packaged Git build.

### Python

**Status:** Existing system Python identified; deliberately left
untouched.

-   Version: `3.9.6`

Do not install project packages into the macOS system Python. If Python
is needed, use a separately managed version/environment.

### VS Code

**Status:** Installed; version reported.

-   Version: `1.148.0`
-   Commit/build identifier: `661626d0e72f97806550790a98fb87116c9db825`
-   Architecture: `x64` (64-bit Intel build)

VS Code is the project's code editor.

#### `code` terminal command

Initial error:

``` text
sh: command not found: code
```

Meaning: - `sh` identifies a shell interpreter. - `command not found`
means the shell could not locate an executable named `code`. - VS Code
itself was installed; its terminal launcher was not yet available
through PATH.

Correction in VS Code Command Palette:

``` text
Shell Command: Install 'code' command in PATH
```

-   **Command Palette:** searchable VS Code command menu.
-   **PATH:** environment variable listing folders where the shell
    searches for executable commands.
-   This VS Code command makes the `code` launcher available in the
    terminal.

The user confirmed the launcher became available. Exact verification
output was not preserved.

### Homebrew and Docker

-   **Homebrew:** not installed; deferred. It is a macOS package
    manager.
-   **Docker:** not installed; deferred. It runs applications in
    isolated containers and may be useful later for databases or
    consistent environments.

The decision was to avoid adding either before there is a clear need.

## 4. GitHub account and Git identity

### GitHub

**Status:** Account created and VS Code browser sign-in completed.

-   Username: `DarkPrince94`
-   Commit display name: `Dark Prince`
-   GitHub noreply email privacy enabled.
-   A private GitHub repository has not yet been confirmed created or
    connected.

### Global Git identity

**Status:** Configured and values verified.

Commands:

``` bash
git config --global user.name "Dark Prince"
git config --global user.email "20823878+DarkPrince94@users.noreply.github.com"
```

Explanation: - `git`: runs Git. - `config`: reads or changes Git
settings. - `--global`: applies the setting across the user's
repositories on this computer, unless a repository-specific setting
overrides it. - `user.name`: name recorded as commit author. -
`user.email`: email recorded as commit author. - Quotes keep values
containing spaces together as one argument.

The noreply address lets GitHub associate commits with the account
without exposing the user's personal email in commit metadata.

Verified values:

``` text
user.name=Dark Prince
user.email=20823878+DarkPrince94@users.noreply.github.com
```

The exact command used to display these values was not preserved.

### Default initial branch

**Status:** Configured; current branch verified.

Command:

``` bash
git config --global init.defaultBranch main
```

Explanation: - `config`: changes Git settings. - `--global`: applies
across repositories for this user. - `init`: refers to creating a Git
repository. - `defaultBranch`: setting for the initial branch name. -
`main`: chosen branch name.

A branch is a separate line of project history. `main` is the usual
primary branch name.

This setting affects newly initialised repositories; it does not
automatically rename every existing repository.

Verification command:

``` bash
git branch --show-current
```

-   `branch`: asks Git about branches.
-   `--show-current`: displays the currently checked-out branch.
-   Output: `main`.

## 5. Node.js, fnm, and npm

### Installed versions

**Status:** Installed and verified by reported output.

-   Node.js: `v26.13.1`
-   npm: `11.20.0`
-   fnm: `1.39.0`

Node.js runs JavaScript outside a browser. npm is the package manager
bundled with Node.js; it installs and manages libraries/dependencies.

`fnm` means **Fast Node Manager**. It installs and switches between
Node.js versions.

### Choice of fnm

Selected instead of nvm because fnm is lightweight, cross-platform, and
supports `.nvmrc` version files. This is a tool choice, not a final
application-stack decision.

### fnm installation

A Homebrew-based route was not used. The standalone installer command
was run:

``` bash
curl -fsSL https://fnm.vercel.app/install | bash -s -- --force-no-brew
```

Glossary: - `curl`: command-line tool for retrieving content from a
URL. - `-f`: fail on HTTP errors. - `-s`: silent mode; reduces progress
output. - `-S`: still display errors while using silent mode. - `-L`:
follow redirects. - `|`: pipe; sends the left command's output to the
right command. - `bash`: shell/interpreter. - `-s`: tells Bash to read
commands from standard input. - `--`: separates Bash options from
arguments passed to the script. - `--force-no-brew`: asks the installer
to proceed without Homebrew.

Security note: this downloads and runs a script. Only do this from a
trusted source and understand that it executes code. The endpoint used
was the fnm project's official installer endpoint.

Reported result:

``` text
fnm 1.39.0
```

### fnm shell configuration

The installer added a section to `~/.zshrc`, later changed to enable
automatic switching on directory changes:

``` bash
# fnm
FNM_PATH="/Users/tabishahmed/Library/Application Support/fnm"
if [ -d "$FNM_PATH" ]; then
  export PATH="$FNM_PATH:$PATH"
  eval "$(fnm env --use-on-cd --shell zsh)"
fi
```

Explanation: - `~/.zshrc`: Zsh startup configuration file; `~` means
home directory and the leading `.` makes the file hidden in normal
listings. - `#`: comment marker; the shell does not execute the rest of
that line. - `FNM_PATH`: variable storing fnm's installation path. -
`=`: assigns a value. - `$FNM_PATH`: reads the variable's value. - `if`:
starts a condition. - `[ -d "$FNM_PATH" ]`: checks whether the path
exists and is a directory. - `-d`: directory test in this shell
condition. - `then`: starts commands to run when the condition is
true. - `export`: makes a variable available to programs started by the
shell. - `PATH`: list of folders searched for executable commands. -
`:`: separates folders in PATH. - `$PATH`: current PATH value. - `eval`:
executes the command text produced by the expression. - `$(...)`:
command substitution; runs the command inside and inserts its output. -
`fnm env`: asks fnm to output shell setup. - `--use-on-cd`: enables
automatic version selection when changing directories, based on a
supported version file. - `--shell zsh`: requests setup for Zsh. - `fi`:
closes the `if` condition.

The user ran:

``` bash
source ~/.zshrc
```

-   `source`: reads and runs the file in the current shell session.
-   `~`: home directory.
-   `.zshrc`: Zsh configuration file.

It produced no output or reported error. Then `node -v` returned
`v26.13.1`. A new VS Code terminal was opened and `node -v` again
returned `v26.13.1`.

**Verification boundary:** fnm loading in a new VS Code terminal is
verified. Automatic switching using a project `.nvmrc` or
`.node-version` file has not been tested because neither file exists
yet.

### Install Node LTS

Command:

``` bash
fnm install --lts
```

-   `fnm`: Fast Node Manager.
-   `install`: install a Node version.
-   `--lts`: choose the current Long-Term Support release.
-   **LTS:** Long-Term Support, a release line intended for stable use
    and maintained longer.

Reported versions after installation: Node `v26.13.1`, npm `11.20.0`.

### Select Node version

Failed command:

``` bash
fnm use --lts
```

This option form was rejected by fnm; exact error text was not
preserved.

Corrected command:

``` bash
fnm use 26.13.1
```

-   `use`: activate an installed Node version.
-   `26.13.1`: exact version number.

### Verify Node and npm

Commands:

``` bash
fnm current
which node
which npm
```

-   `current`: asks fnm which version is active.
-   `which`: prints the executable path the shell will use.
-   `node`: Node.js executable.
-   `npm`: npm executable.

Reported output:

``` text
v26.13.1
/Users/tabishahmed/.local/state/fnm_multishells/12913_1795623382528/bin/node
/Users/tabishahmed/.local/state/fnm_multishells/12913_1795623382528/bin/npm
```

Additional command:

``` bash
node -v
```

-   `-v`: in this command, prints the version.
-   Reported output: `v26.13.1`.

The command `fnm default` with no arguments returned `v26.13.1`,
confirming that the default was already set.

### Package manager decision

Use npm initially. Do not add Yarn or pnpm now. Use one package manager
per project and commit its lockfile once a package manifest exists.

-   Yarn and pnpm are alternative JavaScript package managers.
-   A lockfile records exact dependency versions for repeatable
    installs.

`package.json`, a lockfile, and `.nvmrc` have not yet been created.

## 6. Project folder and VS Code workspace

### Project folder

**Status:** Created manually.

-   Name: `AI Project`
-   Location: Desktop
-   Confirmed path:

``` text
/Users/tabishahmed/Desktop/AI Project
```

Commands used:

``` bash
cd ~/Desktop/"AI Project"
pwd
```

Explanation: - `cd`: **change directory**, move the terminal into a
folder. - `~`: current user's home directory. - `/`: separates folder
names in a path. - `"AI Project"`: quotes keep the folder name with its
space together as one path component. - `pwd`: **print working
directory**, display the current folder's full path.

Reported output:

``` text
/Users/tabishahmed/Desktop/AI Project
```

### Open folder in VS Code

Command:

``` bash
code .
```

-   `code`: VS Code terminal launcher.
-   `.`: current folder.

A new VS Code window opened with `AI Project` in Explorer. The user
closed the original window and kept the project window open. The
integrated terminal is the intended terminal for routine project work.

### Workspace Trust

**Status:** User trusted the project folder.

VS Code initially showed Restricted Mode. The user opened the
bottom-left Restricted Mode control → Manage Workspace Trust → selected
**In a trusted folder** and trusted the AI Project folder.

Workspace Trust limits features when a folder is untrusted because
project files may contain executable tasks, scripts, or extension
settings. Trusting the user's own project folder enabled development
features; it does not mean all code or commands are automatically safe.

The folder appeared among trusted folders/workspaces and the Restricted
Mode label disappeared. Trust is folder/workspace-specific.

## 7. Git repository

### Initialise

**Status:** Executed.

Command, run from inside `AI Project`:

``` bash
git init
```

-   `git`: runs Git.
-   `init`: short for **initialise**; creates a repository in the
    current directory.
-   `.git`: hidden directory Git creates to store repository history and
    internal data.

Reported output:

``` text
Initialized empty Git repository in /Users/tabishahmed/Desktop/AI Project/.git/
```

"Empty" means no commits had yet been made; it does not mean the project
folder must contain no files.

### Confirm branch

Command:

``` bash
git branch --show-current
```

-   `branch`: asks Git about branches.
-   `--show-current`: displays the branch currently checked out.

Reported output:

``` text
main
```

The current branch is confirmed as `main`.

A remote GitHub repository has not yet been confirmed created or
connected.

## 8. `.gitignore`

### Creation and content

**Status:** Created and saved; Git recognition verified.

The user created `.gitignore` in the project root using VS Code
Explorer's New File action, pasted the following, and saved with
`Cmd + S`:

``` gitignore
# Private environment files and secrets
.env
.env.*
!.env.example
!.env.template

# Installed dependencies
node_modules/

# macOS system files
.DS_Store

# Log files
*.log
npm-debug.log*

# Generated application files
dist/
build/

# Test output
coverage/
```

`.gitignore` tells Git which untracked files/folders it should normally
leave out of version control.

It helps exclude private environment files, installed dependencies,
macOS clutter, logs, generated build output, and test coverage output.

**Security limitation:** `.gitignore` is not a secret vault. It does not
remove secrets already committed and does not stop a user deliberately
adding a file. Keep secrets out of source code and inspect status before
committing.

### Pattern glossary

-   `#`: comment marker.
-   `.env`: common environment-settings file; may contain secrets.
-   `.env.*`: matches names beginning `.env.`.
-   `!`: negates an ignore rule, making a matching path eligible to be
    included.
-   `!.env.example`: exception for a safe example file.
-   `!.env.template`: exception for a safe template file.
-   `node_modules/`: directory where npm commonly installs packages;
    trailing `/` denotes a directory.
-   `.DS_Store`: macOS Finder metadata file.
-   `*.log`: `*` is a wildcard; matches names ending in `.log`.
-   `npm-debug.log*`: matches filenames beginning with `npm-debug.log`.
-   `dist/`, `build/`: common generated output directories.
-   `coverage/`: common test-coverage output directory.

### Verification

The user ran:

``` bash
git status --short
```

Reported output:

``` text
?? .gitignore
```

Explanation: - `status`: shows changed/untracked files. - `--short`:
compact status display; two hyphens introduce a long-form option. -
`??`: Git short-status code for an untracked file. - `.gitignore`: the
file Git detected.

This confirms Git sees `.gitignore` as a new, untracked file. It has not
yet been staged or committed.

-   **Staging:** selecting changes for the next commit.
-   **Commit:** a saved checkpoint in Git history.

## 9. `.gitattributes`

### Creation and content

**Status:** User reports created and saved; Git recognition check is
pending.

The user created `.gitattributes` in the project root, beside
`.gitignore`, and entered:

``` gitattributes
* text=auto eol=lf
```

### Purpose

`.gitattributes` lets the repository define how Git handles files. This
rule aims to keep text-file line endings consistent across macOS,
Windows, and Linux, avoiding unnecessary changes caused only by
different line-ending conventions.

### Syntax glossary

-   `*`: wildcard pattern applying broadly to paths, subject to Git's
    text detection.
-   `text`: tells Git to treat matching files as text for line-ending
    handling.
-   `auto`: asks Git to detect text files automatically.
-   `eol`: **End Of Line**, the line-ending setting.
-   `lf`: **Line Feed**, the Unix-style line ending commonly used by
    macOS/Linux tools and preferred in repositories.

### Verification still required

The user confirmed creating and saving the file, but has not yet
supplied the result of:

``` bash
git status --short
```

Expected, but not yet observed: `.gitattributes` should appear as
untracked alongside `.gitignore`, if both are in the repository root.

For interpreting status: - `??`: untracked file. - `A`: added file
(meaning depends on which status column it appears in). - `M`: modified
file. - `D`: deleted file.

Git's short status has two columns, so interpret the actual position of
a letter rather than guessing.

## 10. Historical verified state snapshot (25 November 2026; superseded)

> This table records the state at the time of the original November log. It is not the current repository or product status. See Section 13 for the 21 December 2026 update.

  -----------------------------------------------------------------------
  Item                                Current state
  ----------------------------------- -----------------------------------
  Apple Command Line Tools            Installed; version/path reported

  Git                                 Installed; version reported

  System Python                       Version identified; left untouched

  VS Code                             Installed;
                                      version/build/architecture reported

  `code` launcher                     Made available through VS Code
                                      command

  GitHub account                      Created

  VS Code GitHub sign-in              Completed

  Git author identity                 Configured; values verified

  Global default branch               Configured

  fnm                                 Installed; version verified

  Node.js                             `v26.13.1` active/default

  npm                                 `11.20.0`

  fnm startup in new VS Code terminal Verified

  fnm auto-switch using project       Configured, not yet tested
  version file                        

  Project folder                      Created

  VS Code project workspace           Opened and trusted

  Git repository                      Initialised

  Current branch                      `main`, verified

  `.gitignore`                        Created, saved, Git recognition
                                      verified

  `.gitattributes`                    Created and saved; Git recognition
                                      check pending

  `package.json`                      Not created

  Lockfile                            Not created

  `.nvmrc` / `.node-version`          Not created

  Private GitHub repository           Not confirmed created/connected

  Application code                    Not started

  Stack/database/AI provider          Not finalised

  Homebrew/Docker                     Deferred
  -----------------------------------------------------------------------

### Immediate next action

In the VS Code integrated terminal, while inside the `AI Project`
folder, run:

``` bash
git status --short
```

Share the exact output. This will check whether Git sees both
`.gitignore` and `.gitattributes`. Do not stage or commit until the
output has been reviewed.

## 11. Mistakes and recovery history

This section preserves known errors separately from the correct current
procedure.

### 11.1 VS Code `code` launcher initially unavailable

-   Failed command/context: terminal could not find `code`.
-   Exact error: `sh: command not found: code`
-   Meaning: the shell could not locate the launcher in PATH.
-   Correction: VS Code Command Palette →
    `Shell Command: Install 'code' command in PATH`.
-   Result: user confirmed the launcher became available.
-   Exact verification output: not preserved.

### 11.2 Homebrew installation route for fnm

-   A Homebrew-based route was attempted/considered but was not used
    successfully.
-   Exact failed command and error were not preserved.
-   Correction: used the fnm standalone installer with
    `--force-no-brew`.
-   Result: fnm `1.39.0` installed and verified.

### 11.3 fnm version-selection option

-   Failed command: `fnm use --lts`
-   Cause: `use` did not accept `--lts` in that form.
-   Exact error wording: not preserved.
-   Correction: `fnm use 26.13.1`.
-   Verification: `fnm current` returned `v26.13.1`.

### 11.4 VS Code Restricted Mode

-   Initial state: project workspace opened in Restricted Mode.
-   User action: trusted the AI Project folder through Manage Workspace
    Trust.
-   Result: Restricted Mode label disappeared.
-   This was a security setting requiring a user decision, not a
    software defect.

------------------------------------------------------------------------

## 12. Historical future-work list from 25 November 2026 (superseded)

> The following list is preserved as historical context. Repository creation/connection was later completed; consult Section 13 and the current project documents before acting on any item.

1.  Verify `.gitattributes` with `git status --short`.
2.  Decide when to create `.nvmrc` or `.node-version` and test automatic
    fnm switching.
3.  Review `.gitignore` and `.gitattributes` after the application stack
    is selected.
4.  Create a private GitHub repository and connect it.
5.  Add and commit the master log and initial project files, then push
    to GitHub.
6.  Decide the MVP and technical architecture before creating
    application scaffolding.


---

# 13. Project status and scope correction — 21 December 2026

## 13.1 Project identity and separation

- **be.eaze.ness** is the accepted name of the umbrella AI business platform.
- The **AI Social Media & Marketing Platform** is a separate, standalone product being designed to be independently sellable. It may integrate into be.eaze.ness later.
- The marketing product must not depend on be.eaze.ness to operate, and its boundaries/interfaces should make later integration possible without a rebuild.
- Do not confuse the AI Marketing Platform with the core be.eaze.ness business-management product.
- The December 21 discussion explicitly prioritised building the core business-management product first, then returning to the social-media/marketing capability. The marketing product remains a separate product scope, not erased.

## 13.2 Current product-design status

The December 21 discussion has established a substantial onboarding and platform experience. Detailed approved requirements are in `PRODUCT_REQUIREMENTS.md`. Social/marketing exploration and its first-release boundaries are in `SOCIAL_MARKETING_PLATFORM.md`.

Current confirmed design principles:
- The owner describes their business naturally; the AI listens, asks relevant follow-up questions, and organises the information.
- Never assume. Always confirm when information is unclear or when a material setting is being established.
- Use the owner's language and conversational style; do not make onboarding feel like a long form.
- Show step-level and overall progress, but allow pause, resume, and deferral.
- An incomplete setup must not prevent use of unrelated available functionality.
- Personalise the dashboard while keeping platform navigation, settings, and option locations uniform.
- Keep the AI assistant accessible throughout the platform.
- Distinguish operational alerts from in-app business-improvement recommendations.
- Use deterministic application services for calculations and record mutations; AI explains and coordinates but does not invent authoritative data.

## 13.3 Onboarding sequence agreed to date

1. Preferred language is selected before any AI greeting or conversation.
2. AI greets the owner, learns technology comfort/preferences, and can adapt for accessibility or interaction difficulties.
3. Owner describes the first business in their own words.
4. AI establishes what the business does, its products/services, operating models, country and relevant local settings, and approximate size through adaptive conversation.
5. If the owner has not already clearly explained locations, ask whether this same business has other branches/locations. Explain that a branch is another location of the same business.
6. Only after the current business and its branches are understood, ask whether the owner also owns/runs other separate businesses. Explain the distinction.
7. Configure each additional business separately, only after the first business is sufficiently set up.
8. Existing information import is optional and can happen during onboarding or later.
9. Create/adapt the business dashboard when enough confirmed information is available.

This is an adaptive sequence, not a rigid questionnaire. If the owner supplies information early, use it. If the meaning is unclear, ask. Do not repeat questions already answered clearly and confirmed.

## 13.4 Important current boundaries

- Current product design and requirements are not the same as implemented features.
- The repository currently has no application source code or technical application scaffold.
- No technology stack, database, AI provider, deployment design, or final MVP architecture has been approved in the current recovered material.
- Costs/pricing and paid external services were intentionally left out of the initial social-platform scope discussion; costs are for later consideration. Do not invent a cost model.
- The user's latest confirmed design discussion ended after agreeing to conversational business reports. The assistant's next proposed question was recurring/scheduled reports; the user had not yet answered it.

## 13.5 Repository state at time of this update

- Repository: `DarkPrince94/ai-project`
- Default branch: `main`
- Repository is private; read/write access was confirmed in the conversation.
- Before this update, the root contained only `.gitattributes`, `.gitignore`, and `DEVELOPMENT_LOG.md`.
- The old master log's November 25 status incorrectly described the private GitHub repository as not yet confirmed. This has now been superseded by the December 21 repository verification.
- No application implementation was found or represented as implemented.

## 13.6 Logging policy from now on

- Keep this file as the chronological technical/development master log.
- Keep approved product requirements in `PRODUCT_REQUIREMENTS.md`.
- Keep the separate marketing product's scope and exploration in `SOCIAL_MARKETING_PLATFORM.md`.
- Keep decisions, unresolved questions, and changes in `DECISIONS_AND_OPEN_QUESTIONS.md`.
- Keep the conversation-by-conversation evidence and coverage limits in `CONVERSATION_AUDIT.md`.
- Update the relevant documents in the same change whenever a decision is approved or a status changes.
- Label each item as approved, proposed, deferred, implemented, tested, verified, or awaiting verification. Never turn an assistant recommendation into an approved decision without the user's acceptance.
- Preserve superseded decisions as history and clearly identify the current rule.


---

# 14. Brand identity discovery and decision logging — 21 December 2026

## 14.1 Approved brand direction

The user established that be.eaze.ness must always look and feel like **premium global technology**. The product should be effortless and approachable, including for people who are not confident with technology, without diluting the sophistication or quality of the brand.

The user selected **Apple** as the closest reference and approved a combination of two aspects of its presentation:
- understated, minimal elegance for the everyday brand identity;
- bold, high-impact presentation when appropriate, such as product launches and showcases.

This is a reference to qualities and presentation principles. The application itself should remain clean, intuitive, and exceptionally easy to use.

## 14.2 Exploratory colour discussion — not approved

The user explored deep royal blue with beige or brushed copper, followed by darker royal blue with fire orange. Three assistant-proposed examples were shown: #101F46 with #FF5A1F; #17264D with #E94B16; and #0B1740 with #FF6B35. These are examples only. No palette, hex code, orange intensity, colour role, typography, or complete visual system has been approved.

## 14.3 Ongoing decision-sync procedure

For every meaningful project decision:
1. Identify whether it is user-approved, a proposal, an assistant recommendation, rejected, or unresolved.
2. When approved, update the relevant source-of-truth document(s) in the same working session; update the decision register and chronological log where appropriate.
3. Preserve previous decisions when superseded and record the new current rule and reason.
4. Keep product requirements, brand direction, marketing-product scope, and technical implementation records in their appropriate documents.
5. Verify successful repository writes before reporting that the change is saved.
6. On resuming project work, consult the repository's current state before relying on older conversational notes.

**Operational limitation:** This procedure runs when the assistant is actively working in a project conversation with repository access. It is not a background process and cannot write to GitHub while no conversation/tool session is active. The user should not have to repeatedly remind the assistant during active project work.

**Status:** Procedure documented; no external background automation has been configured.


---

# 15. Palette candidates retained for later comparison — 21 December 2026

The user reviewed two combinations side by side and decided to keep both available rather than finalise the brand palette now.

| Candidate | Colours | Status |
|---|---|---|
| Deep Green Luxury | Deep green **#123524**, champagne **#C6B58B**, warm ivory **#F1EEE5** | Exploratory candidate retained |
| Deep Blue Luxury | Almost-black royal blue **#0B1740**, muted champagne **#C5AD80**, absolute black **#000000** | Exploratory candidate retained |

The user has **not** approved either as the final brand palette. Retaining both is the only approved decision at this stage. Exact colour roles, usage ratios, accessibility/contrast rules, and the final palette remain open.

Next design step: apply both candidates to the same representative be.eaze.ness product interface and compare them before requesting a final choice. Do not silently promote either candidate to approved brand tokens.


---


---

# 16. iOS and Android release requirement — 24 December 2026

## 16.1 User-approved requirement

The user explicitly requires be.eaze.ness to be published on **both the Apple App Store (iOS) and Google Play Store (Android)**. This is a standing product and engineering constraint, not an optional future enhancement.

## 16.2 Consequences for project decisions

- Evaluate the technology stack and architecture for both platforms before approval; do not assume a web-only implementation or defer mobile compatibility to a later port.
- Design for touch interaction, supported screen sizes, safe areas, accessibility, localisation (including right-to-left languages where supported), and platform-specific behaviour.
- Plan least-privilege permissions and platform integrations for capabilities such as camera, microphone, photos/files, notifications, and background work only when justified by approved features.
- Treat privacy, security, account/data lifecycle, performance, reliability, and poor-network handling as requirements throughout development.
- Check current Apple App Store Review Guidelines, Google Play policies, SDK/toolchain requirements, declarations, and release processes at the relevant milestones; requirements can change.
- Test actual iOS and Android builds on representative devices/emulators, including install/update, core workflows, denied permissions, network interruption/recovery, and release-build stability.
- Prepare the required store assets, listings, privacy disclosures, declarations, support details, and review access.

## 16.3 Status and limits

**Approved requirement; not implemented or verified.** No framework, language, backend, minimum OS versions, supported device matrix, or release date is selected by this decision. These remain open and must be assessed against both ecosystems before the technical stack is approved. Internal preparation and testing can reduce rejection risk but cannot guarantee App Store or Google Play approval; final acceptance is determined by each store's review process.

## 16.4 Verification rule

When implementation begins, record the exact framework/toolchain and OS versions, current policy documents reviewed, supported-device matrix, test results, build identifiers, privacy/store declarations, and outstanding review risks. Never label the app store-compliant or ready for submission without evidence from the relevant checks.


---

# 17. Preferred logo concept recorded — 24 December 2026

The user reviewed a side-by-side visual exploration of two be.eaze.ness logo directions and said they preferred the **left-hand dragon sigil**.

## 17.1 Preferred direction

- A standalone, symmetrical dragon emblem.
- Core elements: face, neck, and outward/rising wings.
- Desired character: Eastern elegance combined with Western strength; powerful, recognisable, and premium rather than cartoonish.
- The symbol should be identifiable independently of the wordmark and should work at app-icon size.

## 17.2 Status and boundaries

**Status: Preferred concept for refinement; not final logo approval.** The user expressed a preference for this direction, but has not approved the exact generated artwork as the final logo.

The comparison image is exploratory. Its exact geometry, colours, metallic effects, wordmark typography, and tagline are not approved. The abstract alternative was shown but was not selected as the preferred direction.

## 17.3 Next design work

Refine the dragon's silhouette and proportions; reduce unnecessary detail; test the standalone symbol at small sizes and in monochrome; explore appropriate wordmark lockups; and only then prepare production-ready vector artwork. Keep the brand palette unresolved until separately decided.


---

# 18. User feedback on first refined dragon-sigil iteration — 24 December 2026

The user reviewed the first refined dragon-sigil concept and responded: **“i like it.”**

- **Recorded status:** Positive user approval of this iteration as the current preferred visual direction.
- **Not implied:** This does not mean the final production logo, wordmark, palette, complete identity system, or vector artwork has been approved.
- **Next step:** Continue refining from the liked concept and preserve its overall shape and character. Then validate the standalone symbol in monochrome and at app-icon sizes.
- **Generation control:** The user explicitly asked to be told before any logo generation. Before each further generation, describe the proposed changes and wait for the user's go-ahead. Do not generate another iteration merely because refinement is the next design step.

Repository note: This entry records the decision and next-step constraints; it does not claim that production artwork or application implementation exists.


---

# 19. Logo refinement comparison and updated direction — 24 December 2026

The user reviewed three exploratory variations: **Clean & Sharp**, **Elegant & Refined**, and **Bold & Minimal**.

## 19.1 User feedback and current rule

The user identified **Bold & Minimal** as the closest direction among the three, but explicitly said they still preferred the **first refined dragon-sigil concept** over all three variations.

Therefore:
- Keep the first refined dragon as the sole visual baseline.
- Borrow the cleaner, bolder, less cluttered treatment suggested by Bold & Minimal.
- Preserve the original design's face, neck, wings, proportions, personality, and overall silhouette.
- Do not substitute the third variation or create a new dragon concept.
- The frightening crest generated in the intervening iteration was rejected as too scary and is not a reference.

## 19.2 Status and next step

**Status: User-approved refinement direction; artwork remains exploratory and not final.** The three variations do not replace the preferred baseline. Any next refinement should be a careful cleanup of the first refined concept, not a redesign.

The user requires advance notice before each logo generation. Describe the specific proposed changes and wait for explicit approval before generating. No further generation is authorised by this log entry.


---

# 20. Logo direction retained; typography work begins — 24 December 2026

## 20.1 User decision

The user decided to stop further logo-generation iterations and keep the **first refined dragon-sigil concept exactly as created**. The user said it looks good and does not need to be flattened. The later generated alternatives and cleanup attempts are not replacements for this preferred logo.

**Current rule:** Do not generate more logo variations or modify the logo unless the user explicitly reopens logo work. No additional image generation is needed for the current brand task.

## 20.2 Next workstream: typography

Typography is now the active brand-design task. The wordmark typeface and wider product typography system are not yet selected. Explore options in relation to the approved premium global-tech positioning, understated everyday elegance, confident but approachable character, readability, and multilingual support. Treat all proposed fonts and mockups as exploratory until the user approves a choice.

## 20.3 Status

This is a brand-direction decision only. It does not claim that final vector artwork, a complete identity system, or application implementation has been produced.
