# Changelog

All notable changes to @madnessengineering/cartogomancy will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.7.1] - 2026-12-29

First npm release since 0.4.2: it also carries 0.5.0 through 0.7.0, which
were never published.

### Fixed
- 🔑 **Logins saved before 0.4.1 crashed every command** - 0.4.1 renamed the
  key the config store is encrypted with, so an older store decrypted to
  garbage and the CLI threw a `SyntaxError` before doing anything. It now reads
  such a store with the old key and rewrites it under the current one.
- 🐍 **The published package had no Python pass** - `python_analyzer.py` was
  missing from `files`, and the CLI skips the pass when the analyzer is absent,
  so an npm install scanned Python repos as empty, with no error.
- 📤 **Upload output** - every upload printed "Created", including a project
  going from v2 to v3; it now prints `Created v1` or `New version vN`. A 413
  always claimed a 10 MB maximum; it now reports the size sent, and whether the
  API or a proxy in front of it refused it (nginx's 1 MB default was refusing
  1.6 MB cities).

## [0.7.0] - 2026-09-16

### Fixed
- 📜 **Git metrics for submodule files** - `GitAnalyzer` resolved every path
  against the parent repo, where a submodule is a gitlink with no history, so
  submodule files reported zero commits. It now asks git which repo owns each
  directory (cached per directory; handles nested submodules and monorepos
  without parsing .gitmodules).
  - Inventorium: SwarmDesk 0/111 → 109/111, Alloydesk 0/14 → 14/14.
  - This changed the answer, not just the coverage: `SwarmDesk/swarmdesk.js`
    is the codebase's largest hotspot (369 commits × 2094 complexity) and was
    scoring zero.

### Added
- 🎯 **Per-class metrics for the code city** - derived from data already in the
  document, but a viewer should not have to join three sections to ask what to
  look at:
  - `hotspot` — commitCount × complexity. Complexity only costs where you keep
    coming back.
  - `influence` / `exportCount` — how many places import this file.
  - `orphanCount` / `orphanShare` — exports nobody imports. Surfaced, never
    prescribed: dead code and deliberately parked code are indistinguishable to
    a scanner.

## [0.6.0] - 2026-09-16

### Added
- 🗺️ **`cartogomancy .` just works** - no `--include`, no knowing which analyzer
  handles which language. The scannable universe is discovered from
  `git ls-files --recurse-submodules`: submodules come along automatically and
  `.gitignore` does the excluding, so the scope cannot go stale the way a
  hand-written directory list does.
  - Both analyzers share that one tracked set, so they cannot disagree on scope.
  - The python pass is skipped entirely when the universe holds no `.py`.
  - Prints what it decided — file count, directories, per-language split.
  - Not a git repo? Falls back to the previous recursive walk. Explicit
    `--include` behaves exactly as before.

### Changed
- Default scope on Inventorium went from 357 files (the old include list caught
  `src` only) to 558 — 595 classes vs 523, finding `Alloydesk/`, the root-level
  configs, and `backend/` without being told.

## [0.5.0] - 2026-09-16

### Added
- 🐍 **Python is a first-class language** - `python_analyzer.py` is now wired into
  the main CLI instead of being a hand-run sidecar. A mixed repo produces ONE
  document; `project.languages` records which analyzers contributed.
  - Runs once at the project root, so `filePath` stays root-relative — that is
    what joins a todo's `metadata.files` to a building in the 3D city.
  - `--include` / `--exclude` are applied to its results by the same rule the JS
    walker uses (exclude if the path contains the pattern, include if it starts
    with one), so both halves of a polyglot scan obey one set of rules.
  - `--no-python` skips the pass. A missing `python3` or analyzer is logged and
    the JS scan continues — a JavaScript project never fails for want of Python.
  - Verified on Omnispindle (81 .py files): 376 entries with the default
    excludes, 563 when tests are allowed, matching the standalone analyzer.

## [0.2.0] - 2025-01-01

### Added
- 🔐 **Auth0 Authentication** - OAuth Device Flow for secure CLI authentication
  - `login` command - Authenticate with SwarmDesk account
  - `logout` command - Clear stored credentials
  - `whoami` command - Check current login status
  - Auto-refresh token handling prevents session expiration
  - Secure token storage in `~/.config` with encryption

- ☁️ **Cloud Upload** - Upload UML data directly to SwarmDesk account
  - `--upload` flag - Analyze and upload in one command
  - `upload <file>` command - Upload existing UML JSON files
  - Automatic update-or-create logic (updates existing projects by name)
  - 10MB file size limit with helpful error messages
  - Integration with TUI mode - prompts after analysis

- 📤 **Backend API** - New upload endpoint
  - `POST /api/uml-data/upload` - Upload pre-generated UML data
  - Stores in user's personal MongoDB database
  - Returns dashboard URL and project stats
  - Proper error handling (401, 413, 500)

- 📚 **Documentation**
  - Cloud Integration section in README
  - Updated help text with new commands
  - Security notes about token storage

### Changed
- Updated dependencies: Added `axios`, `conf`, `open`
- Enhanced TUI mode with upload prompts
- Help text now includes auth commands

### Security
- Tokens stored with encryption using `conf` library
- Auto-refresh with 5-minute buffer before expiry
- HTTPS-only API communication
- OAuth Device Flow follows Auth0 best practices
- No password storage - refresh tokens only

## [0.1.0] - 2024-12-31

### Added
- Initial release with TUI and CLI modes
- TypeScript AST parsing for accurate code analysis
- Dependency graph generation
- External library detection and stub classes
- GitHub repository cloning and analysis
- Interactive TUI with project suggestions
- Real-time progress indicators
- ASCII art city preview
- React component detection
- Complexity metrics and code quality analysis
- Batch project analysis in TUI mode

---

🧙‍♂️ From the Mad Laboratory with ❤️
