The compile report is how Claude talks back to the engineer. Why: questions and failures must reach a human without touching the model.

## When it opens

**REP-1.** The report opens in its own tab when a compile starts. The command "Show compile report" and the compile state icon in a note's header also open it.

**REP-2.** With no reports yet, it says "No compiles yet. Commit your changes to the model, then click Compile."

## Layout

**REP-3.** At the top, a dropdown lists past compiles, newest first, with a Compile button beside it.

**REP-12.** The report's Compile button is disabled while a compile runs. Why: only one compile may run at a time (see [[Compile]]).

**REP-4.** Below, in this order:
1. the status and the revision range (`from → to`, with `start` on the first compile)
2. Cancel while running, or Clear highlights when this compile's failure is shown in the notes
3. the summary
4. Problems
5. "Notes changed in this compile", only on a failed compile whose problems have no anchors
6. "Questions about the model"
7. "Changes to the code"
8. "Revisions compiled": subject, author, date and short hash
9. "Activity", folded, except while a permission card waits

**REP-5.** A section with nothing in it is left out.

## Questions

**REP-6.** Each question links to the notes it refers to. Clicking a link opens the note.

**REP-7.** The engineer answers a question by editing the model and compiling again, never in chat. Why: the answer must be in the model for the next reader.

## Suggestions

A suggestion is ideation for the engineer. It is never model text. Why: the words in the model must always be written by a person (see INV-11 in [[Model protection]]).

**REP-16.** Each question has a Suggest button below Reply.

**REP-17.** Suggest sends Claude Code this context and nothing else: the question, its anchors, the current text of every note the question names (uncommitted edits included), and the compile's summary. Why: the suggestion must fit the note as the engineer sees it now.

**REP-18.** Suggest runs Claude Code with no tools, using the model and effort in the Writing row of [[Settings]] (CFG-41). Claude reads nothing beyond that context and writes nothing.

**REP-19.** While Claude works, the button says "Suggesting…" and is disabled. One question has at most one suggestion at a time.

**REP-20.** The suggestion appears under its question. It shows the note and heading it is for, the suggested text in an editable box, and one sentence on why. The engineer may edit the text in the box.

**REP-21.** Accept copies the box's text to the clipboard and opens the note at the spot the question is about, the same way Reply does. It shows "Suggestion copied. Write it in the note in your own words." Accept must never write to a note.

**REP-22.** Reject removes the suggestion.

**REP-23.** A suggestion lives only on screen. It is never saved in the report, in plugin data or in the vault. Closing the report discards it.

**REP-24.** When Claude Code fails or gives no suggestion, the box shows "Couldn't get a suggestion: {reason}" and Suggest works again.

## Problems

**REP-8.** Each problem shows its text and links to its anchors. Clicking a link jumps to the spot. See [[Failure overlay]].

## Activity log

**REP-9.** Activity lists Claude's tool calls, one line each ("Tool: detail"), live while the compile runs. It keeps the last 500 lines.

## Permission cards

**REP-13.** A permission request (see [[Compile]]) appears as a card in Activity, at the point where Claude asked. While a card waits, Activity is open and scrolled to the card.

**REP-14.** The Deny button counts down the time left, from "Deny (2:00)" to "Deny (0:00)". At zero, the request is denied.

**REP-15.** Once answered, the card becomes one line in Activity: "Allowed: {command}", "Always allowed: {command}", "Denied: {command}", "Timed out: {command}" or "Withdrawn: {command}". The answer is kept with the report. Why keep withdrawn cards: the log must show every request Claude made, even one nobody answered.

## Pull requests

**REP-25.** A build that reached the end of an epic shows a Create PR button for its epic branches (BLD-17 in [[Build]]), even when it skipped sub-issues (BLD-28). One issue and each sub-issue get their pull request from the build itself (BLD-14, BLD-16).

**REP-26.** Create PR opens the Create PR page in a new tab. The page has one section per repository with commits:
- the repository name and `{compile branch} → {base}`
- the commits on the compile branch
- Base, a dropdown of the remote's branches, set to the compile branch's base
- Draft, a toggle, off by default
- Reviewers, GitHub usernames separated by commas, empty by default
- that repository's Title and Body

The page has no shared Title or Body. Why: each repository refers to the epic differently (REP-27), and each pull request is reviewed on its own, so one body can't fit them all.

**REP-27.** Every Title defaults to the epic's title. A repository's Body defaults to "Closes #{epic number}" in the epic's repository, and "Part of {owner}/{name}#{epic number}" in the others (BLD-26 in [[Build]]).

**REP-28.** Each Body box has a generate button with a sparkle, the same as the commit message (CMT-7). It runs Claude Code with no tools, using the model and effort in the Writing row of [[Settings]] (CFG-41). Claude gets the compile's summary, the revisions compiled, the problems and questions still open, and the changes for that repository. The generated text replaces the box's text, and the engineer may edit it. Why no tools: the body is drawn from the report, and generating it must never change code or model.

**REP-29.** Create pushes each compile branch to its repository's `origin` and opens a pull request with `gh`, using that section's title, body, base, draft and reviewers. Once every pull request exists, each body gets a footer linking the vault revisions compiled and the pull requests in the other repositories. Why: a reviewer of one repository must find the rest of the same compile.

**REP-30.** A repository without a GitHub `origin`, or a machine without a logged-in `gh`, shows the reason in its section and has no Create. The other repositories still work.

**REP-31.** When a repository fails, its section shows "Couldn't create the pull request: {reason}" and keeps its fields, so Create can be tried again. Pull requests already created stay.

**REP-58.** A repository whose compile branch already has a pull request on GitHub, open, draft or merged, gets no form and no Create. Its section says "Already has a pull request ({state}): {link}", a notice says the same, and the report keeps that pull request as if Create PR had opened it (REP-32). The page checks when it opens, and again when Create fails, so a pull request opened meanwhile, by a teammate or by hand, is shown instead of the error. A closed pull request doesn't count, so Create can open a new one. Why: GitHub refuses a second pull request from a branch, and the engineer must reach the one that exists, not read GitHub's error.

**REP-32.** Once pull requests exist, the report lists each one with its repository, link and state: draft, open, merged or closed. The state refreshes as REP-34 says. Create PR is then hidden for those repositories.

**REP-40.** A compile that created issues lists them, the epic first, each with its repository, number, title, link and build state (BLD-3).

**REP-41.** A recompiled compile's report says "Recompiled on {date}" with a link to the new report. It offers no Build and no Recompile. Each of its issues shows where it went: "continued", or "closed".

**REP-42.** A recompile's report says "Recompiles the compile of {date}" with a link to the earlier report. Its issue list marks each issue as new or continued, and lists the closed ones after it.

**REP-43.** The report lists the code each repository was read at: its name, the branch and the short commit, linked to that commit on GitHub. When a commit came from the last fetch or a local branch (CMP-87 in [[Compile]]), the line says so. Why: when a problem says the code lacks something, the engineer must see which commit Claude looked at.

**REP-33.** Text on the Create PR page goes only to GitHub. It is never written into the vault. Closing the page discards unsent text.

## Pull request states

**REP-34.** The plugin asks GitHub for pull request states at these moments, and only then:
- when a report opens, or the report view switches to another report
- when the compile history opens
- when the compile history's Refresh action is clicked (UI-21)
- when the Obsidian window gets focus back

Why focus: the engineer merges a pull request in the browser, then comes back to Obsidian, and the state must be right by then.

**REP-35.** A refresh checks only pull requests whose saved state is draft or open, across every report. Merged and closed pull requests are never checked again. Why: those states never change, and each check is a call to GitHub.

**REP-36.** The plugin never checks on a timer. Why: polling would call `gh` all day while nobody looks.

**REP-37.** One refresh runs at a time, and it checks its pull requests side by side, not one after another. A focus refresh is skipped when the last refresh finished less than 30 seconds ago. The Refresh action is never skipped. Why: switching windows quickly must not start a flood of calls.

**REP-38.** A state that changed is saved in its report and redrawn at once in every view that shows it: the report, the compile history and the Repositories page.

**REP-39.** When a check fails, for example offline or with `gh` logged out, the pull request keeps its last saved state. The failure is shown nowhere. Why: a stale state is better than an error the engineer can't act on from here.

## Where reports live

**REP-10.** Each compile that Claude ran has a shared report in `.compiles/` at the vault root, one file per compile, and its Activity log beside it (REP-53). Everything else stays in the plugin's data file, `.obsidian/plugins/theory-md/data.json`, which git ignores:
- permission answers (REP-15)
- pull request states (REP-34 to REP-39)
- the report of a compile that was cancelled, couldn't start, or is still running (CMP-18, CMP-19, CMP-20)

Why: permission answers show one engineer's Allowed commands, and only builds ask for them. Pull request states are read from GitHub by each engineer. Writing them to git would give every engineer a commit to make and a conflict to fix.

**REP-11.** The data file keeps the last 20 reports that are not shared. Shared reports are never deleted by the plugin. Their history stays in git.

## Shared reports

**REP-44.** A shared report's file is named after when the compile started and a short id: `.compiles/2026-11-28T09-14-03Z-k3f9a2.json`. Its Activity log has the same name with `.activity.log` instead of `.json`. Why: the files sort in the order compiles started, and two compiles in the same second never collide.

**REP-45.** The file holds:
- `version`
- who compiled: the name and email git uses (CFG-34)
- when the compile started and ended, and the agent, model and effort it ran with
- the revision range, `from` and `to`, as full hashes
- `markerMoved`: whether this compile moved the marker
- status, summary, problems with their anchors, and questions with the notes they refer to
- the revisions compiled: hash, author, date and subject
- the issues: repository, number, kind, title, rule IDs, short name and URL, and for a recompile which earlier issue each one continues (CMP-77)
- for a recompile, the earlier report's file, and for a recompiled compile, the newer report's file (REP-41, REP-42)
- for each build: who built it, when, each issue's state (BLD-3), its branch, and the pull requests it opened, as URLs

Times are UTC in ISO 8601. The file is written with two-space indents and a newline at the end, as CMNT-11 says for comments.

**REP-46.** A shared report is written and committed at these moments, and only then. Each commit holds only that report's file and is signed by the engineer who caused it:
- a compile ends after Claude ran: "Compile {from short}..{to short}". This commit also holds the Activity log (REP-53).
- issues are created, retried or discarded (CMP-63, CMP-68): "Update compile {short id}"
- a recompile ends (CMP-80): both reports, in one commit, as "Recompile {short id}"
- a build ends (BLD-3, BLD-22, BLD-23): "Build compile {short id}"
- Create PR opens pull requests (REP-29): "Open pull requests for compile {short id}"

Every commit pushes as CMT-30 says. Why: each moment adds something a teammate needs. Nothing else is worth a commit.

**REP-47.** A build or a pull request that is still running writes only to the data file. The shared report changes when it ends. Why: a half-finished build must not be pushed as if it were done.

**REP-48.** When the commit or the push fails, the report's file stays written in `.compiles/`, and the notice says "Compile report saved but not shared: {reason}". The marker has still moved on this machine (CMP-22), so the next compile here doesn't plan these revisions again. Teammates see the move once a later commit of the report is pushed: the next commit carries the change with it, as CMNT-14 does for comments. Why: a failed commit or push must never make the same work be planned twice.

**REP-49.** The marker is the `to` revision of the shared report in `.compiles/`, committed or not, that has `markerMoved: true` and whose `to` comes last in the vault's history. Two reports can't both come last, because each starts from the marker before it (CMP-90).

**REP-50.** Any engineer may build from, recompile or open pull requests for any shared report. Before writing to a shared report, the plugin pulls the vault (PULL-7). When that report changed on the remote and the vault can't fast-forward, nothing is written: "Someone else changed this compile. Pull with rebase in git, then try again." Why: the plugin never merges (PULL-18), and the person who built last must not lose the build before it.

**REP-51.** The report dropdown (REP-3) and the compile history list the shared reports and the reports in the data file together, newest first. A shared report shows who compiled it. A report only in the data file is marked "Only on this machine".

**REP-52.** A file in `.compiles/` that the plugin can't read is never overwritten. The report dropdown lists it as "Can't read {file}". It never counts for the marker. Why: a broken file may still hold someone's compile, and a compile must not start from a marker nobody can check.

**REP-53.** A compile's Activity log (REP-9) is shared as plain text, one line per tool call, as the report shows it. It is written once, when the compile ends, and never changed after. Paths inside the project folder are written relative to it, like `server/internal/waste.go`. Paths inside the code snapshot are written the same way, because it holds the same folders as the project folder. Paths inside the model snapshot start with `model/`, then the path in the vault, like `model/server/Waste entries.md`. Any other path under the engineer's home folder starts with `~`. Why: a teammate reading a problem must see how Claude reached it, and a path must not give away one engineer's machine.

**REP-54.** A report opened from `.compiles/` shows Activity from its log file. When the file is missing or can't be read, Activity says "No activity log was shared for this compile."

**REP-55.** A report whose question pass stopped the compile (CMP-101) shows its questions as any report does (REP-6, REP-16), with "Compile anyway" (CMP-102) beside the Compile button. Its status line says "Questions before compiling". The report shows "Questions about the model" first, and has no Issues section.

**REP-56.** Each report keeps a compile's tokens in four parts: input, output, cache writes and cache reads. A build of that compile adds its own four parts, kept apart from the compile's. Agents that report no tokens show "Not reported".

**REP-57.** From those parts, the report shows an estimated cost in US dollars, worked out from the price of the model that ran. The plugin carries a price list for the Claude models it knows, and [[Settings]] can change any price (CFG-48). A model on neither list shows "Price unknown". The report shows the compile's cost and the build's cost apart, and their total. Hovering a cost shows its four parts. Why: a cache read costs about a tenth of input, and output about five times input. A single token count can't show which part a change saved.
