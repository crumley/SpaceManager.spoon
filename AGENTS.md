# AGENTS.md

Guidance for coding agents working in this repository. `CLAUDE.md` is a relative symlink to
this file, so both names read the same text.

Read [`README.md`](README.md) first: it says what the spoon does, how it is configured and how
it is tested, and it is kept true. This file holds what an agent needs on top of that.

## The gate

`mise run check` is what CI runs: every Lua file parses, `lua test/run.lua` passes, and
`actionlint` accepts the workflow. The tests run under plain `lua` (5.4) with the runner in
`test/run.lua`; there is no busted. `init.lua` needs Hammerspoon, so beyond its snapshot tests
(`test/init_chrome_test.lua`) it is checked by hand in a running Hammerspoon.

## How the spoon is shaped

- **New behaviour is a setting, off by default.** `linkRouting`, `chromeWindowLabels`, `inbox`
  and the rest are off in the spoon and switched on by whoever loads it (Ryan's dotfiles
  `init.lua`). Add a feature the same way.
- **The spoon stands alone.** It never calls another spoon, and no other spoon calls into it
  except through what a user's `init.lua` wires up (AppJump's `spaceLabel` callback, for
  example). Keep it that way.
- **Everything must work with `chromeExtension = false`.** A managed Chrome cannot install
  extensions at all, so whatever the extension does has a fallback (`file://` pages, pinning
  through the menu, divider tabs). A feature built on the extension needs one too.
- **It only renames what it named.** A Chrome window name a person typed is left alone; how
  scripting windows are paired with Hammerspoon's is in the header of `chrome.lua`.

## The extension

`chrome-extension/` is loaded unpacked from the deployed spoon, as the README says. After a
change to it, its reload button has to be pressed by hand on every machine that uses it. Never
load it from a git worktree: the worktree goes away, and Chrome loses the extension with it.

## macOS and Hammerspoon facts this code relies on

- `app:allWindows()` and `hs.window.list` see only windows on the current space. Right after a
  reload, a window on another space is unknown until that space is visited.
- `hs.spaces.moveWindowToSpace` is unreliable on current macOS, and Chrome opens a new window on
  the space being viewed. Create a window while its intended space is showing rather than moving
  it afterwards.
- An `hs.canvas` drawn over Mission Control needs the behaviour
  `{"canJoinAllSpaces", "stationary"}`, or Mission Control shrinks it into a thumbnail.
- Mission Control's accessibility tree moved from the Dock to WindowManager in macOS 27;
  `mission_control.lua` handles both.

## Chrome scripting facts

- `make new tab` ignores the window it is given and uses the front window. Bring the target to
  the front first (`w.index = 1`), then check that its tab count grew. A popup window takes no
  tabs.
- A window's `givenName` (Window > Name Window…) can be read and written and accepts emoji.
  `mode` is `"incognito"` or `"normal"`. Scripting cannot see tab groups.
- Tab > Pin Tab works only while Chrome is the frontmost app.

## Testing live

The Chrome and Mission Control behaviour can only be proven in a running Hammerspoon against a
real Chrome — usually the human's own.

- **Ask before a live test that changes apps the human is using.**
- **Clean up only what the test made**, found by a tag it set (a tab at
  `about:blank#spacemanager-test`, matched by exact URL), never "the active tab" or "the front
  window".
- Some checks need the human's hands, such as reordering spaces in Mission Control. Turn on
  file logging in a test copy, ask them to do it, then read the log.
- From the `hs` command line, never run Apple Events or JXA inline (see the README's note);
  never reload through `hs -c` (it has crashed Hammerspoon; the pathwatcher reloads); and wrap
  calls in `timeout`, because `hs -c` hangs while Hammerspoon is busy or Mission Control is
  open.
