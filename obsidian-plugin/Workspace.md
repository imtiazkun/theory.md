Everything theory.md adds to Obsidian's window that other notes don't cover.

## On launch

**UI-1.** When Obsidian launches, Graph view opens in a tab and becomes the active tab. When a Graph view tab is already open from the last session, that tab becomes active, and no second one opens. Other tabs from the last session stay open behind it. `Index.md` no longer opens on launch. Why: the graph shows the whole model and how its notes link, which is the right first look at the theory.

**UI-32.** When Obsidian launches, both sidebars are expanded. The left sidebar shows the file explorer. The right sidebar shows the Comments view (UI-23) as its active tab. Why: the engineer must see the model's folders and the team's open discussions beside the graph from the start.

**UI-33.** UI-1 and UI-32 run once per launch, after Obsidian has restored the last layout. They never run when the plugin is turned on mid-session, when a vault is reopened in the same window, or when the window gets focus. Why: turning the plugin on must not take the engineer away from their note, and a sidebar the engineer changed must stay that way until the next launch.

**UI-34.** When the Graph view core plugin is off, `Index.md` opens instead, as the active tab. UI-32 still applies. When there is no `Index.md` either, no tab opens. Why: SET-23 lets the engineer turn Graph view off, and a launch must never fail because of it.

**UI-35.** On a first load (SET-20), Setup vault opens `_welcome.md` or `Index.md` after Graph view, as SET-10 says, and that note becomes the active tab. UI-32 still applies. Why: a new engineer must read the welcome first.

## Compile bar

**UI-2.** A floating bar at the bottom right of the editor holds the sync status, a commit button and a compile button, in that order (PULL-9 in [[Pull]]). The sync status shows even when the vault has no `origin`. Settings can hide the bar.

**UI-20.** When the active note is a model folder's `index.md`, the bar also shows an Expand button beside the commit button (see [[Expand]]).

**UI-13.** While the bar shows, Obsidian's status bar moves to the bottom left of the editor. When the bar hides or the plugin turns off, the status bar goes back. Why: the bar and the status bar must never cover each other.

**UI-45.** Every page theory.md opens in a tab (the compile report, the Create PR page, the Commit page and the Repositories page) leaves room below its content for the bar, so scrolling to the end shows its last button clear of the bar. Why: the bar floats over the editor, and must never hide a page's Create, Commit or other button.

**UI-3.** The compile button's state, checked in this order:
1. **Hidden**: the vault isn't set up, or the bar is turned off.
2. **Checking the model…**: the question pass runs (CMP-99). Tooltip: "Claude is reading the model for questions before it reads the code."
3. **Compiling…**: a compile runs. Tooltip: "A compile is running. Click to follow it."
4. **Set up Compile**: no project folder is set. Tooltip: "Choose the project folder this model compiles into."
5. **Compile**: revisions are pending. A badge shows how many, in the accent colour. Tooltip: "Compile N new revisions into the code."
6. **Last compile failed**: nothing is pending and the newest report failed. Tooltip: "Click to see what went wrong."
7. **Up to date**: nothing to do. Tooltip: "Every committed revision is compiled." followed by "Commit changes to the model to compile them." when no file has uncommitted changes.

**UI-4.** When files have uncommitted changes, the tooltip adds that they won't be compiled.

**UI-17.** While a permission card waits, the compile button says "Claude is asking (1:47)", counting down with the card. Clicking it opens the compile report at the card. Why: the engineer may be editing a note with the report tab hidden.

## Commit history

**UI-5.** The right sidebar shows the active note's commits, newest first: subject, author, relative time and short hash. It follows renames.

**UI-31.** Clicking a commit opens it on the Commit page, read-only, with its diff (see CMT-25 to CMT-29 in [[Commit]]).

**UI-6.** When the note has uncommitted changes, it says "Uncommitted changes" and offers "Commit…".

**UI-7.** A note without commits shows "No commits yet for this note." A vault that isn't set up shows a Setup vault button.

**UI-14.** With no note open, it says "Open a note to see its commit history."

**UI-15.** The view has a Refresh action. Why: git can change outside Obsidian, and the view must be refreshable by hand.

## Ribbon and status bar

**UI-8.** A Repositories button in the ribbon opens the Repositories page (see [[Repositories]]). The ribbon has no Compile button. Compile starts from the floating bar or the command "Compile" (CMP-1). Why: one Compile button is enough, and two in one window make the engineer wonder whether they differ.

**UI-43.** theory.md sets the left ribbon to this order, top to bottom:
1. Open graph view
2. Open quick switcher
3. Insert template
4. Open command palette
5. Repositories (UI-8)

Buttons from other plugins come after these, in Obsidian's order. The order is set on first load (SET-20) and by the command "Use theory.md's core plugins" (SET-25), never at any other time. An order the engineer changes afterwards stays as they left it. Why: the graph is the first look at the model (UI-1), and the same order on every machine lets engineers guide each other.

**UI-44.** When the ribbon order can't be set, the ribbon stays in Obsidian's order and nothing else changes. Why: Obsidian keeps the ribbon order in its own layout, with no public API, and a layout change must never stop the first load.

**UI-9.** The status bar shows "Compiling…" while a compile runs.

## Commands

**UI-10.** The commands are: Setup vault, Show commit history, Compile, Build, Show compile report, Commit current note, Show repositories, Pull now, Comment on selection, Show comments, Use theory.md's core plugins, New repository. There are no others.

## Hidden folders

**UI-11.** Folders whose name starts with `_` are greyed out and listed last in the file explorer. Why: they hold helpers like templates, not theory.

**UI-12.** Hidden folders are still committed and must not be sent to Claude.

**UI-22.** Hidden notes, whose name starts with `_`, are still committed and must not be sent to Claude. They are not greyed out or moved in the file explorer. Why: the welcome note must be easy to find, yet it is not theory.

## Index and instructions files

**UI-19.** In the file explorer, `index.md` and `instructions.md` at the vault root and directly inside a model folder are shown in bold, with an icon to the left of the name: a house for index, a scroll for instructions. Names match ignoring case. Why: they are the entry point and the rules of each part of the model, and must be found at a glance.

**UI-40.** In the file explorer, each model folder (REPO-2 in [[Repositories]]) shows the commit history icon to the left of its name. It's the same icon as the commit history view in the right sidebar (UI-5): Lucide's `history`. It sits where the index and instructions icons sit (UI-19), at the same size, in the text colour. The folder's name keeps its normal weight. Why: a model folder is the theory of one repository, and it must stand out from plain folders of notes.

**UI-41.** A folder counts as a model folder only while the project folder holds a git repository with exactly its name, matching case. A folder at the vault root with no such repository, and every folder below the root, shows no icon. When no project folder is set, no folder shows the icon. Why: the icon must say the folder has code behind it, never guess.

**UI-42.** The icons are worked out from the project folder each time, never stored. They refresh when the plugin loads, when the project folder setting changes, after New repository and Add model folder (REPO-13, REPO-16), and when the Repositories page refreshes (REPO-12). They are display only. They never write to a file and never change how the file explorer sorts, as UI-30 says for the change dots.

## Graph view

**UI-36.** theory.md adds three colour groups to Graph view's settings, in this order:

| Notes | Query | Colour |
|---|---|---|
| Templates | `path:_templates/` | grey |
| Index files | `file:/^index\.md$/` | blue |
| Instructions files | `file:/^instructions\.md$/` | green |

Names match ignoring case. Why: templates are not theory (SET-12) and must not look like part of the model. There is one index and one instructions file per model folder, and as plain dots they crowd the graph with nodes that all look alike.

**UI-37.** Templates come first because Graph view uses the first group that matches. `_templates/index.md` and `_templates/instructions.md` therefore stay grey. Why: they are templates, not a model folder's entry or rules.

**UI-38.** The groups are added on first load (SET-20) and by the command "Use theory.md's core plugins" (SET-25), never at any other time. A group whose query is already there is left as it is, with the engineer's colour. Every other group the engineer made is kept, after theory.md's groups. Why: Graph view's settings belong to the engineer after the first load, as SET-23 says for core plugins.

**UI-39.** Colour groups only use public settings. They never draw on the graph and never change a note. Why: Graph view must never break because of theory.md.

## Change dots

**UI-24.** In the file explorer, a coloured dot to the right of a file's name shows where the file stands:
- An orange dot: the file has uncommitted changes, or git doesn't track it yet. Tooltip: "Uncommitted changes".
- An accent-coloured dot: the file is committed and changed since the last compile marker, or there is no marker yet (HDR-6). Tooltip: "Committed, waiting for a compile".
- No dot: the file is committed and compiled.

Why: the engineer must see at a glance what is unsigned and what the code doesn't follow yet, without opening every note.

**UI-25.** A file with both shows only the orange dot. Its tooltip says "Uncommitted changes. Earlier changes are waiting for a compile." Why: committing comes first, so that is the step to show.

**UI-26.** A folder shows a dot when any file inside it has one, at any depth, with orange winning over the accent colour. It shows whether the folder is open or collapsed. Why: a collapsed folder must not hide work.

**UI-27.** Files that are never sent to Claude never show the accent-coloured dot: hidden notes, files in hidden folders and the root Instructions. They still show the orange dot. Why: they never wait for a compile, so the dot would never go away.

**UI-28.** Dot folders and their files never show in the file explorer, so they never show a dot (see [[Concepts]]).

**UI-29.** The dots are worked out from git each time, never stored. They refresh when a file changes, and after a commit, a compile, a pull and when Obsidian's window gets focus.

**UI-30.** The dots are display only. They never write to a file and never change how the file explorer sorts.

## Compile History

**UI-16.** Beside commit history in the right sidebar, the compile history lists every compile: when, by whom, and its estimated cost (REP-57), compile and build together. Hovering the cost shows the compile and build apart, and their four token parts.

**UI-18.** Each compile in that list shows the state of its pull requests: none, draft, open, merged or closed. With several repositories, it shows each one. The states refresh as REP-34 in [[Compile report]] says.

**UI-21.** The compile history has a Refresh action. It refreshes the pull request states at once (REP-34).

## Comments

**UI-23.** The right sidebar has a Comments view beside commit history and compile history. It shows the comments on every note (see [[Comments]]).