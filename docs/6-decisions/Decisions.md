# Decisions

Dated record of design decisions for the Toolbox project. The first two entries are newest first; every entry after them is added at the end, so read from the third entry down for the order things happened.

## 2026-11-27: Foundation build plan approved

The owner wrote "Build plan approved: Foundation" after approving `docs/plans/foundation-plan.html` with every suggestion. No separate design page was approved first; the plan page served as the design. Issues: parent #1, steps #2 to #6.

- Two packages: `com.toolbox.core` (games can use it alone) and `com.toolbox.tools` (depends on Core), namespaces `Toolbox.Core` and `Toolbox.Tools`, Unity 6000.3 only. Reversed on 2026-12-12: see "One package" at the end of this file.
- Core holds four rebuilt CoreUtils ideas: the asset change hub, events and variables, shared editor helpers, and async timers.
- Editor UI uses UI Toolkit. Code follows the house C# and Unity standards (`_camelCase` private fields, braces on their own line), so ported CoreUtils code is restyled.
- A: the asset change hub has one batched event; the unbatched `AssetsChanged` event and five unused single-purpose events are dropped.
- B: variables and their listeners reset on Play through a shared list and `RuntimeInitializeOnLoadMethod`, without relying on code reloading.
- C: the searchable dropdown is `AdvancedDropdown`, opened from a UI Toolkit button.
- D: settings have a shared project file and a per-user file.
- E: progress bars are left out until a tool needs them.
- F: timers include a real-time wait; manual waits use `AwaitableCompletionSource`; the Delay system and promise library are dropped.
- G: an editor test runs the play-mode tests once with code reloading on and once off.
- Each copied CoreUtils file keeps its MIT licence: each package ships a `Third Party Notices.md`.

## 2026-11-26: This workspace follows the house rules in full

The owner chose to follow the house-rules plugin as written in this workspace only, including pushing `AjsAgent/` branches and opening issues and pull requests with `gh`.

## 2026-11-27: Foundation build order changed

Steps are built #5 and #6 first (in parallel), then #3 and #4, instead of #3 to #6 in order. Reason: #3 needs the settings page from #5, #4 uses #5's helpers, and #6 depends only on #2. Reversible: nothing is lost by switching back.

## 2026-11-27: Live Inspector edits notify listeners

The #4 builder dropped CoreUtils' behaviour where editing a variable in the Inspector during Play notifies its listeners. The owner chose to bring it back. Parse/string conversion stays dropped, because only the dropped save system used it.

## 2026-11-27: Foundation plan complete

All five steps (#2 to #6) merged into master by bdb3450; the owner approved closing the parent #1. Next work comes from the owner's first goals for the Tools package.

## 2026-11-27: Goal is full CoreUtils parity

The owner set the goal: every CoreUtils feature working as it did, with its bugs fixed. This reverses the earlier "comes back only when a goal needs it" stance for set-aside pieces, and reverses decision A (dropping the unbatched AssetsChanged event) and the value-to-text drop. Defaults taken in the build stage, reversible: K1 restore the five import events, AssetsChanged and value-to-text, keep thisT dropped; K2 same features under Toolbox names, not drop-in. Parent issue #12 with children #13 to #43.

## 2026-11-27: Parity build plan approved, with choices

The owner wrote "Build plan approved: Parity" with these choices:

- A: one pull request per issue (31), to isolate changes for later troubleshooting.
- B: ship an ARM64 SQLite library alongside the x64 one, to avoid problems from translating between architectures.
- C: x64 VM check at the end of each round.
- D: the four rounds unchanged.
- E: drop the running-waits viewer (#30); plain Unity waits cannot be listed.
- F: use Unity's own title hook (EditorApplication.updateMainWindowTitle) instead of CoreUtils' direct Windows calls.
- G: a cancellable pop-up progress bar only, as CoreUtils did.

## 2026-11-27: Daily notes go into git

The owner asked to commit the docs/5-today notes (Today.md and the handoff notes), so the handoff check stops flagging them. This reverses the session-start instruction to keep scaffolded docs on this machine only. docs/6-decisions/ stays local until the owner says otherwise.

## 2026-11-27: Decisions log goes into git

The owner asked to commit docs/6-decisions/ as well. Nothing from the house-rules docs is kept local any more.

## 2026-12-12: One package, `com.tacotechnologies.toolbox`

The owner decided to combine `com.toolbox.core` and `com.toolbox.tools` into one package, which reverses the "Two packages" line of the 2026-11-27 Foundation entry. Reasons:

- Two packages and an install order confuse people new to Unity.
- The Tools runtime assembly holds only `AssemblyInfo.cs`, so games lose nothing by having the editor code in the same package.
- The name is `com.tacotechnologies.toolbox` because OpenUPM needs three name parts. Folders: `Core/` and `Tools/` inside the package; assembly names and namespaces are unchanged.
- The version stays 1.0.0 and the `v1.0.0` tag moves to the new commit, because nothing shipped under the old names.
- The tests package `com.tacotechnologies.toolbox.tests` stays in this repository on purpose; it is never published. Its display name is "Toolbox Test Suite (this repository only)", because "Toolbox Tests" read like the removed "Toolbox Tools" and the owner took it for a leftover during the check.
