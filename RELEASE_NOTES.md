# AgentTeam 0.10.0

Open AgentTeam → Licenses for the app license, bundled library notices, Chromium notices, terminal component licenses, and Windows installer terms. The notices also point to the license files for bundled skills and team packs.

## Earlier release notes: 0.9.0

Codex reviewers can read their assigned task folders without receiving write access, and an empty findings list can satisfy a review contract.

- **Read-only reviewers:** task-scoped Codex reviewers receive a read-only shell limited to their assigned folders, with network disabled. Mixed read and write folders do not gain an ungranted shell.
- **Clean reviews:** a review can report no findings without failing its output contract; its verdict still determines whether it approves.
- **Local development servers:** on macOS, eligible task-scoped Codex shell runs can use loopback while other network access remains blocked.

Task-scoped Codex remains refused on platforms whose read boundary has not been verified. Installers are unsigned unless signing credentials are configured; macOS may ask you to approve an unsigned build and grant protected-folder access again.

## Earlier release notes: 0.8.0

The lead confirms what a request leaves open before any work starts, task-scoped Codex runs can execute Node inside a read boundary, and every provider run records how it was launched.

- **Planner reading:** a program request shows the lead's reading of it (languages, digits of pi, expected output, folder) in the setup card. Anything the text leaves open is a question with a suggested answer, and Start stays disabled until each is answered. Answers survive a restart.
- **Codex read boundary:** task-scoped Codex runs on macOS read and write only their task folders plus the Node install they need to execute (`node`, builds, tests); other user folders, `.git`, shared scratch folders (`/tmp`, `/var/tmp`) and symlinks that leave a task folder are refused. Checked against the installed Codex with model-free sandbox probes (`AGENTTEAM_BOUNDARY_PROBE=1`). Where the boundary is unverified (Codex on Linux and Windows) a scoped launch is refused with the reason; `AGENTTEAM_UNVERIFIED_SANDBOX=1` opts in. Local test servers stay unavailable inside the Codex sandbox, and the run is told so.
- **Launch record:** every provider run records its effective launch (executable, arguments, folder, sandbox, read and write roots, model, effort, resumed session, names of environment variables set), redacted, under Launch in the Inspector.
- **Changed files from Git:** specialist and required-review routing uses the files a task actually changed in Git, not only the ones it declared, so a task that omits its file list cannot skip a files-only review rule.
- **Team Assistant folders:** a proposal can attach a folder that does not exist yet; applying it checks the parent with the system first, then creates it.
- **Worktrees:** the automatic worktree setting also applies to projects assigned to a team and to the Wolfram sample.
- **One status vocabulary:** canvas cards, task rows, Projects, Inspector and Recovery show the same states (queued, running, waiting for you, blocked, failed, done), and a selected project is named in one bar above every work view.
- **Limits in one place:** the agent editor and each project show the effective limits for that work and which one binds, with a link to where each is set.
- **Code viewer:** syntax highlighting for Kotlin, Scala, Dart, Objective-C, Swift, Ruby, Lua, Perl, R, Julia, Haskell, Groovy, PowerShell, Protobuf, ini/properties and PHP, loaded on demand.
- **Release checks:** the preflight now builds, packages, inspects and launches the installers the same way the release does, so an installer problem fails before a tag instead of after it.
- **Windows/Linux CI:** Windows path handling in folder checks and tests, and steadier desktop specs on hosted runners.

Verification: the real Wolfram kernel smoke test passes (`AGENTTEAM_WOLFRAM_SMOKE=1`). Installers are unsigned unless signing credentials are configured.

## Earlier release notes: 0.7.0

Folders macOS protects no longer fail work silently. Before any provider call, AgentTeam checks that it can really read or write each project folder, from the app and from the processes it launches.

- **Folder check before launch:** every path that starts work (chat, delegated work, project Start, setup, Retry and Resume, Team Assistant apply) checks the folder first. A refused folder blocks the work with the fix and spends no provider call. Answers survive a restart. A system prompt nobody has answered yet shows as waiting and never holds up other work.
- **Default project folder:** with nothing attached, the setup card proposes `~/AgentTeam Projects/<request>`, which macOS does not protect. Choose project folder and Browse use the system folder picker. The app now explains its folder use when macOS asks for Desktop, Documents, Downloads, removable or network volumes.
- **Recovery:** a run that reports a permission error makes AgentTeam check that folder and offers the folder fix instead of another identical attempt. A correction round refused by its folder keeps the reviewers' findings and goes on when the folder is allowed.
- **Quieter failures:** one failure wave posts one message instead of one per sweep. Unexpected backend errors are recorded with secrets redacted, at most once a minute per route, and listed under System in every team's Inspector.
- **Program requests to the Team Assistant:** a request such as "make a program in Python, C++ and TypeScript that computes pi" sent to the Team Assistant now prepares on the active team's lead, with workers, reviewers and the folder question filled in. Before, the setup card had no folder field and Start stayed disabled.
- **Setup card placement:** an unfinished project's setup card sits under the newest reply in the chat instead of above the whole history, and a request cancelled before it ran no longer leaves a card behind. Inbox items of a chat-started project open that chat instead of Projects, where chat projects are not listed.
- **Diagnostics:** `node src/cli.ts folder-probe <path> [--write]` prints what the app would see for a folder.

Installers are unsigned unless signing credentials are configured. An unsigned Mac build is a new app to macOS after each update, so macOS asks again about protected folders.

## Earlier release notes: 0.6.0

Program requests now prepare an implementation, execution and review plan before starting providers. Choose one project folder, inspect the output precision and reviewers, then start the saved assignment.

- **Reliable setup:** role-specific capability checks, durable acceptance criteria and typed Recovery actions preserve the request through folder repair and restart.
- **Observed execution:** current source snapshots are independently compiled/run under mandatory OS confinement. Evidence records commands, exit status, output and source hashes; provider claims cannot satisfy the execution gate.
- **Required reviews:** designated read-only reviewers approve the exact verified source. Corrections create fresh execution/review evidence, stop at the configured round limit, and invalidate approval when source or reviewer permissions change.
- **Interface:** one setup card, execution evidence and bounded review history replace duplicated recovery text. Large Team Assistant catalogs retain valid structured context, and user-entered file checks remain enforced.

Native verifier fixtures cover Python, JavaScript, TypeScript and C++ on macOS and Linux, including real confinement probes. Windows execution verification returns a typed unavailable result. Installers remain unsigned unless signing credentials are configured.

## Earlier release notes: 0.5.0

Assign simple file tasks directly to the team, see concrete setup blockers, and review changes reliably in large folders.

- **Simple tasks:** choose existing agents and a folder, then start independent assignments. The Report for duty preset declares and verifies one text file per agent. Assign to team carries a chat draft into the same task form; Team Assistant proposals can start those assignments too.
- **Runtime setup:** detected installations, sign-in state, model choices, task folders and supported file tools are checked before execution. Setup failures keep the saved assignment available for repair and retry.
- **Delegation:** parent agents wait for required children, reviews and current file evidence before completing. Nested failures name the actual worker and cause, and ordinary waits are distinct from interrupted work.
- **Diff:** shallow files stay visible beside large child projects, external edits refresh automatically, and files missing from an incomplete historical baseline are labelled Not compared with a neutral preview.
- **Activity:** one elapsed activity indicator replaces invented percentages and finish-time estimates. Empty projects say No tasks assigned.
- **Polish:** current-project context follows task selection, effective-instruction previews match runtime guidance, and Sublime settings paths follow the selected platform.

Verification before release: macOS backend tests **588 passed, 1 opt-in skip**; desktop workflows **81/81 passed**. Live provider compatibility and the Windows installed-app Diff workflow were not revalidated. Installers are unsigned unless signing credentials are configured; native Windows filesystem isolation remains unavailable on unsupported hosts.

## Earlier release notes: 0.4.1

Complete installer releases for macOS, Windows, and Linux. Installers are staged in a draft release, checked for completeness, and published together with SHA256 checksums. Preflight waits for every installer build and checks individual steps before allowing a release.

The desktop application retains the features in 0.4.0. Installers are unsigned unless signing credentials are configured. Windows and Linux desktop UI tests remain outside the release workflow.

## Earlier release notes: 0.4.0

A built-in terminal.

## What's new in 0.4.0

- Terminal tab: your own shell in a real terminal (xterm.js with node-pty), true color, clickable links (Cmd/Ctrl+click), search (Cmd/Ctrl+F), several sessions side by side as sub-tabs, start in your home folder or any agent's folder, optional copy on select, and a Nerd-Font-ready font stack on a dark canvas that matches the code editor.
- The terminal runs with your own permissions; AgentTeam's agent locks, folder leases and access rules do not apply to it. Every shell is closed when you quit.
- Verification on macOS: backend suite **491 passed, 1 skipped**; desktop workflows **71/71**, including a terminal round trip; a packaged arm64 build opened a working shell.

Installers are unsigned and the macOS app is not notarized. Your OS may ask you to approve the application. Windows and Linux installers are best effort: their test suites still have known failures, and the terminal is untested there.

## Earlier release notes: 0.3.0

Diff review and editor polish; one light theme.

### What's new in 0.3.0

- Diff: a changed-files rail beside the selected file, new files shown as one green addition, redundant Git headers hidden, compact file/hunk navigation and compare controls, and wider side-by-side columns. Keyboard navigation keeps focus in the diff.
- Editor: a Sublime-style status footer with cursor position, indentation and language.
- Appearance: Sand Ink is the only theme; an earlier dark or system choice moves to it. The code editor keeps its own dark canvas.
- Six more bundled skills for your agents: React Expert, Code Documenter, Webapp Testing (Anthropic), UI/UX Pro Max, Bash Defensive Patterns, and AgentTeam's own Electron Desktop skill. Each is pinned to its upstream revision with its license.
- Fixed: choosing the theme from the desktop shell threw an error.
- Releases publish as soon as the macOS builds pass; Windows and Linux installers are attached afterwards when they build.
- Verification on macOS: backend suite **483 passed, 1 skipped**; desktop workflows **70/70**. Live provider compatibility was not exercised.

Installers are unsigned and the macOS app is not notarized. Your OS may ask you to approve the application. Windows and Linux installers are best effort: their test suites still have known failures.

## Earlier release notes: 0.2.3

Editor and theme update.

### What's new in 0.2.3

- Dark mode uses Burgundy Rose and light mode uses Sand Ink; native window colors match the selected theme from launch. Contrast checks cover both palettes.
- The built-in editor reads Sublime Text's global `Preferences.sublime-settings` and the selected workspace's matching `.sublime-project` settings. Supported settings are font size, tab width, tabs versus spaces, word wrap and rulers. Project `folders`, packages and color schemes are not imported, so editor preferences never silently grant workspace access.
- Sublime-style editor defaults and file editing are covered by desktop tests for tabs, indentation, multiple selections, find/replace, wrapping, save/undo, Markdown preview and project-specific settings.
- `npm run test:ui` now builds the production renderer before launching desktop tests, preventing stale UI bundles from giving false results.
- Verification on macOS: backend suite **483 passed, 1 skipped**; desktop workflows **70/70**. MCP connection/grant and ACP protocol fixture workflows passed; live provider compatibility was not exercised.

Installers are unsigned and the macOS app is not notarized. Your OS may ask you to approve the application.

## Earlier release notes: 0.2.2

Project workspace and workflow reliability release.

### What's new in 0.2.2

- Keep work in the selected project across the four main views: Layout, Chat, Files and Diff. Switch with `Cmd/Ctrl+1–4`; `Cmd/Ctrl+Shift+P` opens the command palette, and quick search can narrow to files or chats.
- Use the Chat view as a team conversation list: personal chats appear first, followed by agent roots and their agent-to-agent subchats. Add your own comments to group conversations and invite more agents.
- Open and edit project files in the Files view, including plain folders that are not Git repositories. Review pending edits and suggested changes in Diff without requiring Git.
- Review project communication and results through the project trace, with a conversation graph, event timeline, task reports and produced files.
- See task progress based on actual evidence. A failed attempt can be explicitly linked to a successful replacement while keeping its report; undoing the link restores its attention state and dependency gate.
- See reported token usage and configured execution limits by project. Provider subscription quotas remain unavailable when the provider does not report them.

Installers are unsigned and the macOS app is not notarized. Your OS may ask you to approve the application.

## Earlier release notes: 0.2.1

Reliability and workflow update for macOS, Windows and Linux.

## 0.2.1 changes

- Fix unsigned macOS installer generation when signing secrets are unset.
- Harden repository operations by neutralizing attached-repository clean/smudge filters and repository-local credential helpers.
- Improve Windows portability in Git configuration, workspace paths and process fixtures; expose provider failures more clearly in conversations.
- Refine parallel and pipeline workflows, group advanced agent setup options, and add a local-sockets example with a TypeScript server and C++/Python clients.
- Preserve the existing orchestration, access-control and durable-execution limits described below; examples remain fixture-tested and are not evidence of live-provider compatibility.

This release's installers are unsigned and the macOS app is not notarized. Your OS may ask you to approve the application.

## Product capabilities

## Highlights

- Teams and projects are separate. A team is the persistent org of agents (lead, workers, reviewers, adjudicators with roles, models, links, rules, required reviews and caps); a project is one unit of work assigned to a team (goal, workspace, tasks, stage gates) and runs on the team's existing agents; a workflow graph is an executable step graph inside a project. The Saved teams library has an "Example teams" section with the plan → implement → review pipeline team, the Wolfram-validated reasoning team and a new product feature team, each with its shape, an org-chart preview and Insert (configure worker counts and models, model check at insert, no project created). "Assign project" in the Projects pane (formerly Workflows) and in the team menu creates a paused project for the active team; models are verified again for every project. Team templates use schema v3 (agent role types and a project profile; v1/v2 files still import). The one-shot `/samples/wolfram-validated-reasoning` and `/pipelines` routes remain for compatibility.
- The canvas Arrange lays the team out as a top-down org chart (leads on top, reports centered below, siblings spaced by subtree width, no overlaps, the Team Assistant aside) and runs automatically for inserted and new teams; manual positions are kept until you click Arrange.

- Active-team switcher: one team or workflow set is shown at a time, named in the top bar with status and running/attention counts; other teams' running work and inbox items stay visible and opening one switches the team. Example teams, templates and packs create their own team. Existing data becomes the "Main team" without migration (records without a team belong to Main). Cross-team links need an explicit choice; all policy (permissions, locks, limits, gates, scheduling) stays global.

- Flexible three-pane workspace, opening with canvas in the center and conversation on the right.
- Contextual connection editor: assign tasks, ask for advice, request reviews or send updates.
- Enter sends chat; Shift+Enter adds a newline.
- Agent profiles with model/effort, skills, persistent instructions and concurrent-invocation limits.
- Directed communication graph, activity indicators and directional transfer animation.
- Workflow scheduler with dependencies, pause, retry and cancellation.
- Exclusive shared-folder locks, configurable priorities and waiting-time fairness.
- Guided parallel workflows with a coordinating agent and resource-specific concurrency settings.
- Explicit access inventory, bounded typed file previews (text, JSON, CSV, images, PDF), live refresh after external edits, and Sublime Text defaults with configurable editor paths.
- Git workflow: branch switch with safety confirmations, fetch, fast-forward pull, push with explicit set-upstream (never force), commit history, pull-request compare links (no hosting API calls), confirmed merge/rebase with a chosen branch (never forced), rename pairing when staging, and merge/rebase conflict resolution.
- Team settings (roles, worker counts with retire/reinstate, model re-check) and a project lifecycle (complete, archive, reopen, detach only the folders a project attached; free-form task dependencies).
- Light theme (Settings → Appearance: System, Light, Dark) and a diagnostic bundle "Save as…" through the desktop main process.
- 28 bundled skills and separate discovery of installed harness skills.
- Required validation gate: tasks that require validation wait for an immutable record of a real Wolfram kernel run with passing assertions for their exact inputs (at most two concurrent runs). Projects of the Wolfram-validated reasoning team use it and start paused.
- Per-workflow limits (runtime, turns, handoffs, retries, spawned agents, reported tokens, children, delegation depth) that pause the workflow and abort running tasks when tripped, plus backend-enforced task completion checks.
- Code review with staged/unstaged and branch compare views, line comments that go outdated when code changes, per-file reviewed marks and an approve/request-changes decision.
- Portable team templates with export/import, atomic insertion with ID remapping, four bundled starter teams and three example teams; template schema v2 keeps canvas groups and v3 adds role types and a project profile (v1/v2 files still import).
- Team packs: versioned manifests with attribution, pack and companion-skill licenses checked separately, pinned skills, harness/tool/model compatibility, a grant-acknowledged atomic install and explicit three-way updates that never overwrite local edits. Bundled Swift development pack (skeleton).
- Multi-stage pipeline team (Opus planner, Sonnet integrator over 1-5 implementation and 1-5 fix workers, Fable adjudicator over parallel Codex/Fable reviewers, Fable reporter) whose projects run plan → implement → parallel reviews → separate adjudication → fixes → final reviews → report, each paused behind a verified resume gate, with immutable handoff notes in a scrollable history. Fixture-tested only.
- Task settings editors: validation requirement, completion checks, retry policy, state/context settings, shared-state field definitions and checkpoint restore, and in-place rule editing.
- Runtime diagnostics, reset/rescan, a capability table for each adapter, and a readiness gate that holds direct-CLI work until runtime discovery has settled.
- Provider timeouts and output limits configurable through `AGENTTEAM_{CHAT,TASK}_*` environment variables.
- Isolated Git worktrees: create, attach, optional setup command, inventory, archive and remove without losing uncommitted work.
- Development-server preview: per-folder settings, readiness checks, bounded logs, process-tree stop, and an isolated preview with viewport sizes and console errors.
- Role presets (coordinator, implementer, reviewer, adjudicator), specialist rules matched on text, tags or changed-file globs with visible ties, and mandatory required reviews that block dependent tasks until the reviewer approves the exact result.
- Shared workflow state and artifacts: typed, permissioned, versioned fields with conflict detection, state committed atomically with task completion and carried in checkpoints, and a size-limited untrusted context for downstream tasks.
- Run inspector: correlated timeline with filters, "why is this waiting?" explanations, transfer details, routing/access previews, a fixture-only team playground with run comparison, and a redacted diagnostic export.
- Saved workspace layouts, an attention inbox, canvas groups and hierarchy navigation, keyboard shortcuts and accessibility improvements.
- Team Assistant change proposals with a reviewable diff, significance flags, user-only approval/apply (bound to the exact operations), staleness detection, atomic apply with rollback and an audit trail; explicit session ownership (team, embedded chat, CLI, native app).
- Skills, tools and knowledge: on-demand skill selection with recorded reasons and context cost, user-accepted skill updates, an effective-instructions preview, an MCP tool registry with grants and a metadata-only connection test, and cited knowledge sources from attached folders.
- File-level access rules and exclusions, one queue ordering for tasks and chat runs with visible wait reasons, per-task declared lock paths, guided parallel assignments with conflict detection, per-repository Git serialization across worktrees, and draining leases after a crash.
- Executable workflow graphs: task, command, condition, human-input, fan-out/join and bounded-loop steps with static validation, confirmed and confined command steps, an immutable executed path and retry from the failed step.
- Durable checkpoints and an effect ledger: interrupted tasks resume after a restart without re-running completed work; uncertain external effects wait for your decision; permission requests survive a restart; per-task retry policy with backoff.

## Install and first run

Choose the archive/installer for your OS and CPU architecture. Execution is on by default: queued work can start as soon as a provider runtime is found, so use Settings Pause first if you do not want that. Existing provider installations are detected automatically. Authenticate your provider tools separately; Settings provides Pause/Resume controls and manual executable overrides. ACP v1 connections are optional and currently validated with protocol fixtures.

These installers are unsigned and the macOS app is not notarized. Your OS may ask you to approve the application. See README for platform-specific installation and provider configuration.

## Important limitations

Direct Claude and Codex CLI runs receive run-scoped AgentTeam teammate tools. Built-in file tools require an attached unrestricted workspace and role-granted access; live provider authentication and subscription compatibility remain unverified. ACP does not yet expose teammate tools or granted provider MCP servers. Provider-native subagents remain outside AgentTeam's limits. Wolfram uses a local LLMSynthesize bridge requiring Wolfram LLM configuration. The Team Assistant can propose configuration changes; you review and apply them in the Assistant changes pane (it cannot apply them itself). CLI view shows resume commands rather than an embedded terminal. Native provider-app opening is implemented for macOS.

Attached-folder access rules and resource locks govern AgentTeam operations. They do not sandbox external editors, native apps or independently launched CLI sessions. The Access pane distinguishes provider access from AgentTeam access.

Restart recovery is fixture- and crash-simulation-tested; resuming a provider session has not been verified against live providers. Worktree and development-server handling is verified on macOS only, and servers that daemonize themselves are not stopped. The validation gate and the Wolfram-validated team's projects were tested with a fake kernel; the opt-in real-kernel smoke test has not been run, and nothing has run against live providers. None of the example teams (pipeline, Wolfram-validated, product feature) or their projects has run against live providers; the pipeline team's default model ids and Codex's "max" effort are unconfirmed. Token usage appears only when providers report it, and cost is shown as unavailable. Windows command-shim launching is fixture-tested only. There are no versioned database migrations or backup/restore tools yet.

Provider runtimes, accounts and subscriptions are not included. Pull is fast-forward only by default; merges/rebases need an explicit confirmation and are never forced; pull-request status is recorded manually. See the repository README for all current limits and test instructions.
