# VS Code, with keyboard macros

<!-- modjolt:generated start -->
<img src="images/modjolt-mark.png" alt="ModJolt" width="160">

**Official [ModJolt](https://github.com/modjolt/modjolt) mod.** ModJolt: you describe the feature you want in an app, Claude Code builds it, and ModJolt keeps it working when the app updates. Not endorsed by Microsoft or the VS Code project.

![VS Code with the macro-recording mod: above, line 1 of a SQL query edited once by keyboard while the status bar shows Recording macro (5); below, after Macro: Play Repeatedly 8 times, all nine lines turned into quoted string lines](images/macro-recording.png)

Keyboard macros in [VS Code](https://github.com/microsoft/vscode) **1.151.0**, as in Emacs: press `Ctrl+Shift+Alt+R` (`Cmd+Shift+Alt+R` on macOS), make your edit once, press it again, then play it back with `Ctrl+Shift+Alt+P`, or any number of times with **Macro: Play Repeatedly...**.

[1,229 people asked for this](https://github.com/microsoft/vscode/issues/4490), and the request has been open since March 2016 (counted on 2026-12-19).

**Get it.** Code - OSS 1.151.0 with this mod, next to your VS Code (your settings and extensions are not touched). On Linux x64:

```bash
curl -fsSL https://github.com/modjolt/vscode-macro-recording/releases/download/v1/code-oss-macro-recording-linux-x64.tar.gz | tar xz && ./VSCode-linux-x64/code-oss
```

[All downloads](https://github.com/modjolt/vscode-macro-recording/releases/latest): Linux x64, macOS (Intel; on Apple silicon it runs through Rosetta 2) and Windows x64. It is Code - OSS, not Microsoft's build: no Microsoft branding, telemetry or extension marketplace.

**Asked for in** [vscode #4490](https://github.com/microsoft/vscode/issues/4490).

## Install

**Runs on macOS.** Its checks need a browser, so they do not run on a Mac: ModJolt adds the mod and marks it NOT CHECKED ON THIS MAC. Not tried on Linux yet.

**1.** Once, in Claude Code:

```text
/plugin install modjolt --marketplace modjolt/modjolt
```

**2.** Paste:

```text
Give me microsoft/vscode with this exact mod: https://github.com/modjolt/vscode-macro-recording/tree/39e501d780b44b668da1ab211d32503331910bb4/macro-recording and nothing else. Use ModJolt from its Claude Code plugin; if ModJolt is not installed, stop and ask me to run /plugin install modjolt --marketplace modjolt/modjolt first. Use a fresh copy of the VS Code version the mod names. VS Code needs Node.js 24.22.3 and pnpm (corepack enable) on PATH before the install. After the install and before the import, run pnpm run build-fast once in that copy: it builds plain VS Code with VS Code's own command, outside ModJolt's isolation, and without it the import fails, because a first build writes files the isolation refuses. Then set the build command with modjolt config build 'mkdir -p .build/bin && corepack enable --install-directory .build/bin pnpm && PATH="$PWD/.build/bin:$PATH" node build/next/build-fast.ts'. Ask me to approve in a terminal where node -v prints v24.22.3. If the approval says the build folder could not be brought up to date, run pnpm run build-fast once more, with that Node.js, before the import. Show me what the mod changes and stop for my own approval before any third-party code runs. Then open the working app.
```

Nothing from the mod runs until you approve it in your own terminal. The link is pinned to commit `39e501d780b44b668da1ab211d32503331910bb4`.

## What it does and does not do

**Record.** `Ctrl+Shift+Alt+R` (`Cmd+Shift+Alt+R` on macOS) or **Macro: Start Recording**. While it records, the status bar shows a red **Recording macro** with the number of steps so far. The edit happens as you type it, so you see the result while recording. The same keys, a click on that item or **Macro: Stop Recording** stop it.

**What is recorded.** What reaches the editor from your keyboard: the command of every keyboard shortcut you press, with its arguments (moving the cursor, selecting, deleting, copying, pasting, commenting a line, anything bound to a key, including your own keybindings and those of extensions), and the text you type into an editor, in order.

**Play.** `Ctrl+Shift+Alt+P` (`Cmd+Shift+Alt+P` on macOS), **Macro: Play**, or a click on **Macro (n)** in the status bar plays it once in the focused editor. **Macro: Play Repeatedly...** asks how many times (1 to 10,000). If a step fails, playing stops and says at which step. Playing while recording stops the recording first, as in Emacs.

**The example from the request.** Put the cursor on the first line of a query, record `Home`, a quote, `End`, `'+CRLF+`, `Down`, stop, and play it 8 times: nine lines of SQL become nine lines of a string in your code (the picture above).

**Limits.** One macro at a time, kept until you record another or close the window: it is not saved, named or given its own key. Mouse clicks are not recorded, and neither is text typed outside an editor (the Find box, the command palette, Quick Open); shortcuts pressed there are. Text entered through an input method (IME) is not recorded. A paste plays whatever is on the clipboard when it plays. A suggestion accepted with `Enter` or `Tab` depends on the suggestion list being open at that moment. It is a change to the source, so it works in a VS Code you build yourself (Code - OSS), not in the one downloaded from Microsoft. Code - OSS does not come set up for Microsoft's extension marketplace.

**Without ModJolt.** It is an ordinary patch. With Node.js 24.22.3 and pnpm:

```bash
git clone --depth 1 -b 1.151.0 https://github.com/microsoft/vscode.git vscode-macro-recording-app
cd vscode-macro-recording-app
curl -fsSL https://raw.githubusercontent.com/modjolt/vscode-macro-recording/main/macro-recording/patch.diff | git apply
pnpm install --frozen-lockfile
pnpm run build-fast
./scripts/code.sh
```

**Until now** there were extensions, best known [tshino's Keyboard Macro Beta](https://marketplace.visualstudio.com/items?itemName=tshino.kb-macro), which records through keybindings of its own. Several people in the request said their workplace allows no extensions from outside Microsoft. This is a change to VS Code itself instead: the recording sits where VS Code runs every keyboard shortcut.

**Tests.** The checks open VS Code's own server in Chrome on a file with the nine lines of SQL from the request and use real key events for everything, then read the saved file from disk. Recording: the shortcut starts it and the status bar says so, the edit of line 1 is recorded as 5 steps, the same keys stop it, and playing it once converts exactly line 2. Repeating: **Macro: Play Repeatedly...** from the command palette asks how many times and, given 7, converts exactly lines 2 to 8 and leaves line 9. A guard checks that editing by hand gives the same text as before and that, with nothing recorded, the play shortcut changes nothing and the status bar shows no macro item. VS Code's type check and its linter (oxlint) pass.

**Create.** Ask Claude to extend this mod and keep these checks. That stays on your machine until you share it.

**Share.** A mod you publish is a community mod under your name. It is not an official ModJolt mod.

## Checks and the tested code

| | Application runtime | Check record |
|---|---|---|
| macOS | Native. Installed, built and the feature tried on a Mac, 2026-12-19, with ModJolt 0.4.0-rc.6. | Its checks need a browser and do not run on a Mac when you add the mod. They passed on the maintainers' Mac when the mod was saved, 2026-12-19. Code: VS Code 1.151.0, mod tree `39e501d780b44b668da1ab211d32503331910bb4`. Evidence: `macro-recording/images/macro-recording.png` in that tree. Checks: `record`, `repeat` and `stock-unchanged`. |
| Linux | The app can run on Linux. | Not recorded. |

Checked with Node.js 24. Node.js 24.22.3 and pnpm. VS Code is large: about 5 GB on disk, and about 5 minutes to install and build on the Mac it was tested on. The download at the top needs neither Node.js nor ModJolt.

## Licence

Independent mod, not endorsed by Microsoft or the VS Code project; the code change follows VS Code's MIT licence ([UPSTREAM-LICENSE](macro-recording/UPSTREAM-LICENSE)); this repository's own files (checks, docs) are MIT ([LICENSE](LICENSE)).

Made with [ModJolt](https://github.com/modjolt/modjolt). Make the feature. Keep the change. Share the feature, not the fork.
<!-- modjolt:generated end -->
