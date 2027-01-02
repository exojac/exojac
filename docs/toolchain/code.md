---
description: exojac code, a project worked on in a browser, or in a window of its own and as the app Exojac on macOS, Linux and Windows - its architecture as a picture that follows the project as it is edited, a module's code read by the language server, sessions of work with coding agents, the project's history, its repository with the pull requests, issues and workflow runs its host holds, its apps run where they can be seen, and exojac's documentation beside them, dark or light; a directory with no archwire.jac, opened as it is; the page served by another program, for someone else's browser, to one who drives and any number who watch; and a project recorded as files a page reads with no server.
keywords: code, JacGame Studio, Perihelion, FrameGraph, Playtest, workbench, viewer, desktop, exojac desktop, open projects, close a project, switch project, sidebar, welcome, --welcome, first start, no project, clone a repository, open a folder, install progress, adding an agent, docs reader, dark theme, light theme, exojac_theme, --window, Exojac.app, app.log, EXOJAC_CODE_FOR, WSL, Windows Subsystem for Linux, WSL project, Open in WSL, wsl.localhost, EXOJAC_WSL_EXOJAC, coding agent, agent session, history slider, running app, empty project, blank project, new project, make this a repository, git init, Repo view, repository view, changes, branches, pull request, review, issues, Actions, workflow run, GitHub, sign in to GitHub, device code, oauthClientId, single sign-on, SSO, publish to GitHub, hosted, token, secret, origin, CORS, watcher, driver, gateway, recording, where.json
---
# code

`exojac code` opens a project in a browser, to be worked on there: its architecture as
[`exojac arch`](arch.md) draws it, the code of what is opened, sessions of work with coding
agents, the project's history, [its repository](#the-repository) and what its host holds of it,
its apps as they run, and exojac's [documentation](#the-docs).

```sh
exojac code                          # open the project, or a directory that is to become one
exojac code platform                 # open it on one layer
exojac code --window                 # show it in a window of the app Exojac
exojac code --listen 9090            # serve it at another port
exojac code --record shop-recording  # write what the page shows as files
```

It serves a page and prints where:

```text
shop is open at http://127.0.0.1:8090/?key=5f0c2a9e41b7d3c86a1e0f9b2d4c7a35
```

The address carries the page's key, made anew each time `exojac code` starts. The page sends it
with everything it asks, and the server answers nothing a page asks without it: the page can start
an agent and run an app, so only a browser that was given its address may ask it to. The page's own
files, which say nothing of the project, are sent to whoever asks.

It serves until it is interrupted. It opens no browser: open the address in one, or have
[`exojac browse`](browse.md) do it. With `--window` the app Exojac shows the page, in
[a window of its own](#in-a-window-of-its-own): a release of exojac is
[an app](#exojac-as-an-app) too, on macOS, Linux and Windows.

## What it opens

`exojac code` is run from anywhere inside a project, or in a directory that is not one yet.

| Where it is run | What is opened |
|---|---|
| At or under a directory with an `archwire.jac` | That project, from the directory that holds the `archwire.jac` |
| Under a `jac.toml` with no `archwire.jac` | The directory that holds the `jac.toml`, with nothing drawn |
| Anywhere else | The directory it is run in, with nothing drawn |
| [Hosted](#hosted-for-someone-elses-browser), with `--secret` | The directory it is run in, and never one above it: its host says where the workspace is. With no `archwire.jac` there, nothing is drawn |

**A directory with no `archwire.jac` is opened as it is.** Nothing is written: no `jac.toml`, no
`archwire.jac`, no module. The page says there is no architecture yet, and everything else of it
works: a session with an agent, the code of a file an agent names, the history of a git
repository. `exojac code` prints so as it starts:

```text
shelf is open at http://127.0.0.1:8090/?key=5f0c2a9e41b7d3c86a1e0f9b2d4c7a35
It has no archwire.jac yet: its architecture is drawn once one is written.
```

The picture is drawn as soon as there is an `archwire.jac`, written by hand
([Projects](projects.md)) or by an agent asked for the project. An agent in such a directory is
told that it has no `archwire.jac`, and how a project is started. A repository in another
language is taken into a project by [`exojac absorb`](packages.md#taking-in-a-repository-exojac-absorb).

**A project whose wiring has errors is opened too,** with each error drawn where it is, where
[`exojac arch`](arch.md#the-whole-project-is-checked) refuses it.

**The sessions pane lists open projects in the order they were opened.** The highlighted
project is the one you're viewing. Expand any project to start a session or browse its
conversations. Short lists fit their contents and long lists scroll independently.
Switching projects keeps your rows expanded or folded in that window. **Resume from agent**
at the foot of the pane applies to the selected project.

- **Right-click a session** to open, rename, archive or delete it. You can also pin
  an open session in the current project. Archiving keeps the conversation. Deleting
  permanently removes its log and attachments after confirmation. A running turn must
  finish or stop before you can archive or delete its session. You can manage sessions
  in another expanded project while it is running. Open it first if it is offline.
- **A git worktree made of an open project opens beside it,** within some seconds, whoever made
  it: an agent, a terminal, or **Create worktree**. The worktrees a repository had when it was
  first opened are not added. One you close stays closed, and one that is removed leaves the list.
- **Right-click a project heading** to start a session, copy the folder path or expand
  or collapse its sessions. You can close a different project from its heading.
- **A project is open from when it is opened,** from a page or in
  [the app](#exojac-as-an-app), with the one the page showed then, **until it is closed** from
  its row. Which are open is kept, so the next `exojac code` and the next start of the app list
  them too.
- **A click on a row shows that project.** The arrow at its left unfolds the sessions it kept,
  and a click on one of them shows the project on that conversation, opening the session again
  if it was put away. A project some `exojac code` is serving is gone to at once. For one that
  none serves, this `exojac code` starts another there, as you would by running it in that
  directory, and the page goes to it when it is up. What it started ends with it, however it
  ends.
- **Other projects show their activity** with labels like `2 working` while their agents
  have turns running or `needs you` when one waits for your answer.
  Unfolded, a session that is working or waiting is marked so. The page asks every four
  seconds while it is visible, and its server asks each other open project's own `exojac code`,
  which answers at once, also while it reads a project its agents are changing. One that does not
  answer is shown as it last said. The project you go to
  lists its own sessions from the same answer until its page has read them.
- **Projects with the same name** show enough of each folder path to distinguish them.
  Hover over a label to see the full path.
- **A row's button closes its project,** shown when the pointer is on the row. The project
  leaves the list, and what it kept, its sessions and its files, stays with it. Where its agents
  are at work or its app is running, the button asks first and closes at a second click.
  Closing ends the `exojac code` that was started for the project, by a page or by the app, and
  with it those agents and that app. One you started in a terminal goes on serving. The project
  the page shows is closed from another project's page.
- **Projects, at the head of the pane, opens the others:** the projects `exojac code` has opened
  on this machine that are not open, the newest first, each with where it is and the sessions it
  last kept. A click on one opens it, and a click on one of its sessions opens it on that
  conversation.
- **A directory is opened by its full path,** typed at the foot of that list: a project, or a
  directory that is none yet.
- **New project makes one,** as [`exojac create`](projects.md#making-a-project-exojac-create)
  does: you give its name and the directory it is made in, which starts as the one that holds
  this project. It is a directory of that name with one module that runs, a git repository with
  its first commit, and the page goes to it. What `exojac create` refuses is refused here in
  the same words, with nothing made: a name its app could not be run by, a directory that is a
  project already or that holds source.
- **Where git has no name and email for you on the machine, New project asks for them,** as
  the command does on a terminal. They are kept in git's settings for your account, and asked
  for once. Nothing is made until both are answered.
- **The list is exojac's own,** `projects.json` in its configuration directory: each project
  with when it was opened last and, where it is open, since when. Beside it is the address of
  each `exojac code` that is running (`code/`), which only you can read: an address carries its
  page's key. A hosted workspace is one project, and lists none, and makes none.

**A project in no git repository is said so,** at the foot of the pane of sessions: a session's
checkpoints, and Undo with them, are kept in the project's repository
([W2083](../reference/diagnostics/w00-w20.md#w2083)). **Make this a repository** there runs
`exojac git init` in the project and adds what a build writes (`.jac/`, `dist/`) to its
`.gitignore`. It makes no commit: what the first commit holds is yours to say. Opening a
directory still writes nothing; this is written when you ask for it.

## The welcome: no project

`exojac code --welcome` opens no project. Its page is the welcome: where a project is made,
opened or cloned, with the projects opened before, the agents and the documentation. It is what
[the app](#exojac-as-an-app) shows when it has no project to open.

```sh
exojac code --welcome                # the welcome, in a browser
exojac code --welcome --window       # in a window of the app's
```

- **It reads no directory and writes nothing where it is run.** It is served from a directory of
  exojac's own, `welcome/` in its configuration directory, which is where an agent it checks is
  started. It prints `The welcome is open at <address>`.
- **Recent lists the projects opened before,** the newest first, each with where it is and the
  sessions it last kept. A click on a project opens it, and a click on a session opens it on that
  conversation, as [the page's list of projects](#what-it-opens) does.
- **New project makes one,** by the same dialog, which starts in the directory that holds the
  project opened last, or in your home directory where there is none.
- **A directory a field asks for is chosen with the desktop's own chooser** in a window of the
  app's: **Browse...** beside the field, in the dialog that makes a project and beside the
  directory a repository is cloned into. The chooser opens in the directory the field names, or
  the nearest above it that exists, and what is chosen is written in the field. In a browser
  there is no chooser, and the directory is typed.
- **A folder is opened** by the desktop's own chooser in a window of the app's (**Open a
  folder**), and by its full path in a browser. A folder that is no project yet is opened as one
  that is to become one.
- **Clone a repository takes its address and the directory it is cloned into.** It is cloned by
  the git inside exojac, as `exojac git clone <address>` run in that directory does, under the
  name git gives it, and what was cloned is opened. While it is cloned the welcome says how far
  it is, as git does (`Receiving objects: 45% (450/1000)`). What git refuses is said in git's
  words, and nothing is asked for on a terminal: a repository that needs a password is one git
  cannot read here.
- **Agents comes first until one is ready.** Claude, Codex and Antigravity each have a row that
  says whether it is ready and as whom, and [sets it up](#working-with-an-agent) where it is not.
  **More agents and accounts** opens the sheet a project's page has: the registry's other agents,
  accounts and variables. Once an agent is ready and a project has been opened before, the
  projects come first.
- **Documentation opens [the docs](#the-docs)** over the welcome, which is there again when the
  reader is closed.
- **On Windows it offers the projects in each WSL distribution,** in a window of the app's:
  **Projects in Ubuntu (WSL)...** shows that distribution's own welcome
  ([Projects in WSL](#projects-in-wsl)).
- **It answers nothing of a project.** The picture, the code, the sessions, the language server
  and the App card are a project's, and the welcome's server refuses each in one sentence: `No
  project is open here: the welcome lists the projects, makes and opens them, reads the
  documentation and answers for the agents.` Of the [turns protocol](turns.md) it answers
  `initialize`, whose `project` is `null`, and the `agents/` methods.
- **`--welcome` goes with `--listen` and `--window` alone.** With a layer or a module, a view, a
  revision, `--diff`, `--record`, `--page`, `--secret` or `--address` it is refused: `--welcome
  opens no project: it goes with --listen and --window alone`.

A project opened from the welcome takes the welcome's place: in the tab of a browser, and in
the window of the app's.

## In a window of its own

`exojac code --window` asks the app Exojac to show the project in a window of the desktop's own
web view ([`webwindow`](../library/webwindow.md)) in place of a browser, and ends. The window is
the app's: it stays when the terminal is closed.

```sh
exojac code --window                 # the project, in a window
exojac code --window core.clock      # on one module
exojac code --window --diff          # on what the branch changed
```

- **It starts the app where none is running,** as itself by its command
  [`exojac desktop`](#exojac-as-an-app), and hands it the project. It prints what was opened,
  `<project> is open at <address>`, with `A window of Exojac's shows it.`, and ends with status
  0. A browser given the address shows the same page.
- **The app shows the project in its window in front,** which goes to it from the project it
  showed; that one stays open, in [the pane of sessions](#what-it-opens). The app makes a window
  where it has none.
- **A project the app shows already is brought forward:** `The window of Exojac's that shows it
  is brought forward.` No second window and no second server is made for it.
- **A project that is served already is shown as it is.** Where an `exojac code` in a terminal
  serves the project and nothing but `--window` is asked for, the window opens on that one's
  page, and the command says `An exojac code serves this project already, at <address>: the
  window shows that one.` Closing the window then leaves that server serving.
- **It takes what says where the page opens** (a layer or a module, `--view`, `--profile`,
  `--diff`, `--base`, `--at`) and `--listen`: a server of its own for what was asked, shown in
  the app's window. With `--secret`, `--address`, `--record` or `--page` it is refused: `--window
  shows the page on this machine: it goes with no --secret, --address, --record or --page`.
- **What cannot be shown is said in the terminal,** as `exojac code` says it, with status 1: a
  word that names no layer and no module, and `code: the window cannot be shown:` with the
  reason where there is no display.

### exojac as an app

A release is also an app: `Exojac.app` on macOS
([Install](../start/install.md#the-app-on-macos)), Exojac in the desktop's menu on Linux,
which a Debian package installs ([Install](../start/install.md#the-app-on-linux)), and
`Exojac.exe` on Windows, which a setup program installs
([Install](../start/install.md#the-app-on-windows)). The app is
exojac itself, the same file, run as its command `exojac desktop`.

```text
exojac desktop [<directory>]...
```

**Refresh the workspace** with F5, Ctrl+R or Command+R. You can also right-click
empty space in the architecture picture and choose **Refresh workspace**. This
updates the current view and keeps unsent text. The desktop window connects to
each project over this machine's loopback interface. If a project stops answering,
choose **Reopen project** to reconnect or **Open Welcome** to choose another.

**Right-click the item you want to work with.** A box offers source and dependency
actions, a file offers path and repository actions, and a symbol offers navigation.
Right-click a message to copy it or reuse its text in a draft. The App card heading
offers preview and run controls. A terminal offers copy, paste, select all and clear
scrollback. In the app, **Paste** pastes as ⌘V or Ctrl+V does, with nothing to
confirm. Text fields retain their editing menu.

With an item focused, press **Shift+F10** or the context menu key. Use the arrow
keys, Home or End to move, Enter to choose and Escape to return to the item.

- **What a desktop starts for the app runs that command.** The menu's entry on Linux runs
  `exojac desktop`, and `Exojac.exe` on Windows starts `bin\exojac.exe desktop`. macOS starts a
  bundle's program with no arguments, so `Exojac.app` says it in its `Info.plist`
  (`LSEnvironment`, [`EXOJAC_DESKTOP`](../reference/environment.md#set-by-exojac-for-what-it-runs)),
  and exojac takes the variable out of its environment as it starts. A terminal runs the
  command as it runs any other.
- **A file's name says nothing of what exojac is.** The program in `Exojac.app` is named
  `Exojac`, and is the command line by that name as by any other: run in a terminal, through a
  link, or by a part of exojac that starts its own file again, as Clang's driver does to
  assemble, it does what its arguments say.
- **With no directory it opens the project opened last,** by the app or by `exojac code`. Where
  none has been opened yet, and where the one opened last is no longer there, it shows
  [the welcome](#the-welcome-no-project). A project that cannot be opened is said at the top of
  the welcome.
- **A directory it is given is opened** as a project, and a file names the directory it is in:
  a folder opened with Exojac from a file manager, and one dropped on the app's icon. An option
  is refused, as a command refuses one it has not.
- **A window shows one of the open projects at a time.** [The pane of
  sessions](#what-it-opens) lists them, and a click there takes the window from one to another.
  A project that is opened, from a page, from a menu, by a folder dropped on a window, by
  `exojac code --window` or by a second start, is shown in the window that asked for it, or in
  the window in front where none did. The window goes to it, and the project it showed stays
  open. A window is made where the app has none, and by **File > New Window**.
- **A file dropped on a window goes to the conversation it shows,** as an image or by its path
  ([Working with an agent](#working-with-an-agent)), and so does a folder dropped with one. Folders
  alone open as projects. The welcome has no conversation, so a file dropped there opens the folder
  it is in.
- **The desktop owns the window's page.** Each project runs in its own frame. After a
  switch, reloading the window opens the selected project even if the first project
  has closed. Switching between open projects keeps their pages and unsent drafts.
- **Each open project has an `exojac code` of its own,** which the app starts when the project
  is opened, or first shown after the app starts, and ends when the project is closed and no
  window shows it. It runs whether a window shows the project or not: an agent goes on working
  in a project you are not looking at, and the project's row says so.
- **A window says what it is opening.** `Opening <name>…` stands at the top of the window from
  when you choose a project until the project is shown, however it was chosen: **Open a folder**,
  Recent, a menu, a folder dropped on the window. A large project's server can take some
  seconds to start, and the window goes on showing what it showed until then.
- **If a project's server stops,** choose **Reopen project** to start it again in
  the same window, or **Open Welcome** to choose another project. A slow project can
  still finish opening while you wait.
- **One Exojac runs for a user.** A second start, and `exojac code --window`, find the one that
  is running, hand it what they were asked to open and end; the one that is running shows it in
  its window in front, or brings forward the window that shows it already. A start with nothing
  to open brings the app forward.
- **An Exojac whose windows a tool shows is one of its own.** Started where `JAC_DEV_FRAMED`
  names a tool ([A program's windows](#a-programs-windows)), as the App card starts it, it
  neither finds the Exojac that runs for you nor is found by it: its windows are that tool's
  to draw, and it ends when the tool does. It starts its own server for a project that one has
  open already, so its page is the build being run. It keeps its own list of projects, and its
  sessions in `.jac/arch-framed/`, so that it never writes to a session that is at work in the
  other. Your agents and preferences are the same in both.
- **The welcome is shown where a window has no project to show,** on an `exojac code --welcome`
  the app starts for it. A project opened from it takes its place in the window, and **File >
  Welcome** shows it there again.
- **Closing the last window** ends the app unless you choose **Keep running** during a turn.
  The app remembers open projects for the next launch.
- **It takes the environment of your shell.** An app the Finder or a desktop's menu starts has
  none of what a terminal's shell sets: `PATH` for one, by which an agent finds `git`, `node` and its own tools.
  The app starts your shell as a terminal does (a login, interactive one), takes the environment
  it ends up with, and runs its servers, its agents, its builds and its apps with that.
- **`exojac` is on that `PATH`.** Where your shell finds no `exojac`, the app adds its own to the
  end of `PATH`, by a link in exojac's store, so that an agent that runs `exojac check` or
  `exojac build` runs the app's program. An `exojac` your shell does find is left the one it finds.
- **What it and its servers say is kept** in `app.log` in exojac's configuration directory,
  written anew each time the app starts. A project that cannot be opened is said in the window
  it was asked from.
- **On Windows `Exojac.exe` is a program of its own,** which starts `bin\exojac.exe desktop`,
  the one file, with no console window: Windows opens a console for a console program, which a command
  line must be. Its shortcut in the Start menu is the one setup writes. The `PATH` the app adds
  is its `bin`.
- **The command line is the same file.** A link to the app's program, somewhere on `PATH`, is
  the command line with no second copy of exojac
  ([Install](../start/install.md#the-app-on-macos)); the Linux package installs that link, as
  `/usr/bin/exojac`, and on Windows it is `bin\exojac.exe`.

### The app's bar and menus

A window of the app's has no title bar of the platform's: the page's own bar is the window's,
in the page's theme, dark or light ([webwindow](../library/webwindow.md#a-bar-the-page-draws)).

- **On Windows and Linux the bar holds the menus,** after the app's mark, and at its right the
  buttons that minimize, maximize and close the window. The window is moved by the bar, and a
  double click on it maximizes the window or puts it back.
- **In a narrow window the search box lies under the bar's row,** across the window, so the
  menus, the workspace buttons, and the window's buttons stay where they are
  pressed.
- **The menus are opened by a click, by Alt with a menu's first letter, and by F10;** on
  Windows by Alt alone too. The arrow keys go from one menu and one item to the next, Enter
  chooses, and Escape closes.
- **On macOS the menus are at the top of the screen,** and the window's close, minimize and
  zoom buttons stay where they are, over the left of the bar.

`Ctrl` below is `Cmd` on macOS.

| Menu | Item | What it does |
|---|---|---|
| File | New Project... (`Ctrl+N`) | The page's dialog that makes a project ([above](#what-it-opens)), which this window then shows |
| | Open... (`Ctrl+O`) | The desktop's folder chooser; this window shows the folder chosen |
| | Open Recent | The projects opened last, each by its name and its path; this window shows the one chosen |
| | Open in WSL | On Windows, where there is a WSL distribution: each one by its name, with a check on the one this window is in; this window shows the welcome of the one chosen ([Projects in WSL](#projects-in-wsl)) |
| | Welcome | [The welcome](#the-welcome-no-project), in this window: Windows' own, from a distribution's too. Off where the window shows it |
| | New Window (`Ctrl+Shift+N`) | Another window on this window's project: two views of it, two of its sessions, or, once one of them goes to another project, two projects side by side. Off where the window shows the welcome |
| | Close Window (`Ctrl+W`) | Closes the window |
| Edit | | Undo, Redo, Cut, Copy, Paste, Select All, in the page |
| View | Layers, Spaces | The picture the page shows, with a check on the one shown. Off where the window shows the welcome, which has no picture |
| | Light Theme | The page's theme, checked when it is the light one |
| | Refresh workspace (`Ctrl+R` or `F5`) | Rereads the current project in place. Keeps the view, open panels and unsent text. On a disconnected window, reopens the project. |
| | Actual Size, Zoom In, Zoom Out, Full Screen | The window's own ([webwindow](../library/webwindow.md#menus)) |
| Window | Minimize, Maximize | The window's own |
| | each window | By the name of the project it shows, with a check on this one; choosing one brings it forward. macOS lists them itself |
| Help | Documentation (`F1`) | The page's reader of the documentation |
| | Check for Updates... | Runs `exojac update` and says its first line at the top of the window |
| | About Exojac | The app's name and version. On macOS it is in the app's own menu |

A project opened from the page (its list of projects, or the dialog that makes one) is shown in
the window it was asked in as well, and the project the window showed stays open in the pane of
sessions.

### Closing a window, and a release that is ready

- **Closing a window ends nothing while another is open.** The projects stay open, each with its
  `exojac code`, and their agents go on working.
- **Closing the last window while a turn is running** offers **Keep running**,
  **Stop and close** and **Cancel**. Keep running closes the window and leaves the
  project servers and their agents running. Open the desktop again to return to an
  active conversation, including any question or permission request waiting for you.
  Once all turns finish, the app exits if no window is open. Stop and close ends the
  turns, project shells and any app running in a project’s App card; the turns are not
  gone on with when the app next starts. Cancel leaves the window open.
  A project server started separately from a terminal keeps its own lifetime.
- **A release that is ready is said at the top of every window:** `Exojac <version> is ready.
  Restart to use it: it takes over when no other exojac command is running.`, with **Restart**.
  The app looks for one as it starts and once a day while it runs ([update](update.md#an-app)).
- **Restart** closes the app's windows, ends its servers and starts the app again on the
  projects the windows showed, the one in front last, so its window shows that one; the release
  takes over as that start begins. Where a turn, project shell or app is running it
  asks first, as closing does. A turn that was running is gone on with after the restart
  ([Working with an agent](#working-with-an-agent)). Where another exojac command is still running, the app comes
  back as it was and the line says what was, by its command and its process: `Exojac <version> is
  ready, and did not take over as the app started: exojac dev (process 4711) was running. Restart
  to try again.` On Windows it says the process alone. End what it names, or wait until it has
  ended, then choose **Restart**. A release that could not be put in place says why the same way.

### The app in the system

A release of the app tells the system of itself as it starts, and again whenever what it told
has changed: where its program is now, so that an app whose folder has moved is found where it
is, and the projects it opened last. An exojac built from source tells nothing.

- **On Linux it writes its own entry for the desktop's menu,** `dev.exojac.app.desktop` under
  `$XDG_DATA_HOME/applications` (`~/.local/share/applications`), with its icon under
  `icons/hicolor` beside it. So Exojac is in the menu however it was installed, by a package or
  as the one file. The entry stands over the one a package installed, and names its program
  as `TryExec` too, so that a menu leaves it out once the program is gone.
- **Its recent projects are the entry's actions,** which a launcher shows for the app's icon:
  each by its name and its path, shown in the app's window when chosen.
- **A folder given to it is opened:** the entry runs `exojac desktop` with the folders it is
  given, so one dropped on the app's icon where a launcher allows it, and one opened with
  Exojac, is opened and shown.
- **A file manager offers Exojac for a folder** (Open With) where the desktop names what opens
  folders by default: a `mimeapps.list`, the desktop's own or yours, that gives `inode/directory`
  an application that is installed. Only then does the entry say it opens folders, and the
  desktop's index of what opens what is made again with `update-desktop-database`, where that
  is installed. A user's entry comes before the system's in the order a desktop falls back on,
  so where no default is named, an app that says it opens folders becomes what opens them:
  there Exojac leaves folders to your file manager.
- **On Windows it adds Open with Exojac to a folder's menu in Explorer,** and to the menu of a
  folder's background, for you alone (`HKCU\Software\Classes\Directory`). What opens a folder
  by default is left as it is. The app's uninstaller removes it
  ([Install](../start/install.md#the-app-on-windows)). A folder dropped on `Exojac.exe` is
  opened.
- **On Windows its recent projects are in its jump list,** under Recent: the menu of its button
  in the taskbar, and of its entry in Start. One you take out of the list stays out, and where
  you have turned recently opened items off Windows shows none.
- **On macOS the app says it opens folders,** as one of the apps that can and never as the one
  that does by default: the Finder offers Exojac under Open With for a folder, and a folder
  dropped on the app's icon in the Dock is opened. Its recent projects are in the menu of its
  icon in the Dock, and under Recent Items in the Apple menu.

### Projects in WSL

On Windows the app opens, makes and clones projects in the Linux distributions of the Windows
Subsystem for Linux, as it does projects on Windows itself. There is nothing to install in a
distribution first.

- **The app finds the distributions** registered for you: the WSL 2 ones that are installed,
  the default one first. Docker Desktop's own are left out. Where there is none, nothing of
  this is shown.
- **The welcome offers each one:** **Projects in Ubuntu (WSL)...** takes the window to that
  distribution's own welcome, which lists the projects opened there, makes one, clones one and
  opens a folder, all by Linux's paths. **Projects on Windows...** there goes back. **File >
  Open in WSL** does the same from any page.
- **A project in a distribution is served by an exojac in the distribution:** an `exojac code`
  of Linux's, which the app starts there with `wsl.exe`. Its builds, its git, its agents and
  its language server are Linux's, with the tools the distribution has, on Linux's own file
  system: none of them reads the project through `\\wsl.localhost`. The window shows that
  server's page, at an address on `127.0.0.1` that WSL forwards.
- **A folder in a distribution is such a project however it is opened:**
  `\\wsl.localhost\Ubuntu\home\you\proj`, or the same under `\\wsl$`, chosen with **File >
  Open...**, opened with Exojac from Explorer, given to `exojac desktop`, or clicked under
  Recent, where Windows' welcome lists it beside the projects on Windows.
- **The app puts its own release for Linux into the distribution,** the first time a project
  or the welcome of that distribution is opened, and again once the app is a newer release.
  For a publicly readable release the app downloads
  `exojac-<version>-linux-<machine>.gz` from its release, checks it against the release's
  `.sha256`, and writes it to `~/.local/share/exojac/app/<version>/exojac` in the distribution
  (under `$XDG_DATA_HOME` where that is set), taking away the version it put there before.
  For private or offline setup, put the matching Linux archive, checksum and release
  manifest in a Windows directory. Set `EXOJAC_RELEASE_DIR` to that directory before
  starting the Windows app. It uses the [same checks as a cross-build](build.md#--target-building-for-another-platform).
- **Every window says how far that is,** under its bar, with a bar that fills: `Starting
  Ubuntu...`, `Fetching exojac <version> for Ubuntu: 120.0 of 310.4 MB`, then `Putting exojac
  <version> into Ubuntu: ...`. Network downloads resume after an interrupted connection.
  The Windows [store](store.md) keeps the verified command from either source, so
  another distribution can use it offline.
- **A project in a distribution is opened while you go on.** What asked for it is answered at
  once, and the window goes to the project when its server is up; `exojac code --window` run in
  such a folder prints `Exojac is opening it, in a distribution of the Windows Subsystem for
  Linux.` and ends.
- **Nothing is needed in the distribution but its shell,** with `cat`, `chmod`, `mv` and `wc`:
  no `curl`, and no exojac of its own. An exojac you installed there is neither used nor
  changed, and the app's is on no `PATH`.
- **What cannot be done is said under the window's bar,** and nothing is started: a folder
  that is not there, a distribution on a machine exojac has no Linux release for, one that
  cannot run the release (`Alpine cannot run exojac <version>: ...`, as a distribution built on
  musl cannot), a release that cannot be fetched.
- **Windows' welcome makes and clones on Windows.** A directory of a distribution named there
  is refused, with where to do it: `<directory> is in Ubuntu, a distribution of the Windows
  Subsystem for Linux: a project is made or cloned there from Ubuntu's own welcome, which File
  > Open in WSL shows.`
- **A folder chosen from a distribution's page is one of that distribution.** The chooser is
  Windows' own, opened on the distribution's files, and what is chosen is told to the page as
  Linux names it. A folder of Windows, or of another distribution, is refused: `<folder> is not
  in Ubuntu: what Ubuntu's page asks for is a folder of Ubuntu's.`
- **The App card waits for Windows to reach the preview port.** A server can be ready inside
  the distribution before Windows forwards its port. The card uses `localhost` so a preview
  forwarded over either IPv4 or IPv6 can open, including Expo's web preview.
- **The servers in a distribution end with the app,** as its others do, and a distribution's
  welcome ends when no window shows it.
- **An Exojac built from source has no release to fetch,** and says so.
  [`EXOJAC_WSL_EXOJAC`](../reference/environment.md#read-by-exojac) names an exojac in the
  distribution for it to start instead.

### What the app keeps

In exojac's configuration directory, beside the list of projects:

| File | What it is |
|---|---|
| `app.lock` | A lock the app holds for as long as it runs, by which a second start knows one is running. It ends with the app however the app ended |
| `app.json` | Where the app that is running is asked: an address on this machine and a key made at its start, readable by you alone |
| `app.log` | What the app and its servers printed, of the app's last run |
| `preferences.json` | Desktop settings shared across projects, including how Jac modules open |
| `welcome/` | The directory [the welcome](#the-welcome-no-project) is served from. exojac keeps nothing in it |

An Exojac whose windows a tool shows keeps its own three, named for the tool (`app-<port>.lock`,
`.json`, `.log`), and takes them away as it ends. What one that was ended before it could left
there, the next Exojac to start takes away.

An `exojac code` the app starts in a WSL distribution ([Projects in WSL](#projects-in-wsl)) reads
no `app.json`, which is Windows': it is started with pipes for its standard input and output
([`EXOJAC_CODE_FOR=pipe`](../reference/environment.md#set-by-exojac-for-what-it-runs)), says on
them what it serves, asks the app through them what any server asks it, and ends when they
close. The app's key never enters the distribution.

A page in a window carries its window's name in its address (`window=`), beside the key. What
it asks of its window (that it close, that the app restart, what its menus should check) it
asks its own server, as it asks everything ([`window_told`](#what-the-page-asks)), and the server
asks the app by the key in `app.json`. With what its menus should check it says which project it
shows and whether its window has the focus: that is how the app knows the window in front, and
how a window that was told where to go before its page had loaded is told again (`goes`). A
project the page opens or closes it asks of its server the same way
([`projects_told`](#what-the-page-asks)), which asks the app to show it in that window, or tells
it the project is closed. The welcome asks the same way for the desktop's folder
chooser, whose folder the app then opens, and a field with **Browse...** for the chooser opened
on the directory it names, whose folder the app tells the page (`picked`). What the page says
to the window itself (an item chosen from the bar's menus, a button of the bar, that the bar is
dragged) it says to the web view, and no server hears it. The app tells a page what a menu's item chose by the
`webwindow` event
([webwindow](../library/webwindow.md#menus)). A page in a browser carries no window's
name and hears none of it.

## What it takes

```text
exojac code [<layer> | <module>] [--listen <address | port>]
exojac code --window [<layer> | <module>]
exojac code --welcome [--window] [--listen <address | port>]
exojac code --view spaces [--profile <profile>]
exojac code [<layer> | <module>] --diff [--base <revision>]
exojac code [<layer> | <module>] --at <revision> [--diff]
exojac code --secret <file> --workspace <name> [--origin <origin>]... [--address <address>]
exojac code [--app-listen <address | port>] [--app-address <address>]
exojac code --record <directory> [--at <revision>]
exojac code --page <directory>
```

| Argument | The page opens on |
|---|---|
| none | The project's layers |
| a layer's name | That layer, opened |
| a module's name, as wires write it (`core.clock`) | That module, with its code |
| `--view spaces` | The spaces, as the unnamed `graph spaces` block arranges them |
| `--profile <name>` | The spaces, as that profile does |
| `--diff` | [What has changed](arch.md#what-has-changed---diff) since the branch left the main branch, marked |
| `--base <revision>` | What changed, and the steps of the history, counted from that revision |
| `--at <revision>` | The project as it stood at that revision |

`--listen <address | port>` says where the page is served (`127.0.0.1:8090` when not given; port 0
is any free port). A port alone is that port at `127.0.0.1`: `--listen 9090`. An address is a host
and a port, `0.0.0.0:9090`. Anything else is refused (`--listen takes an address and a port, as
127.0.0.1:8090, or a port alone, not localhost`), and so is a port past 65535. There is no `--port`
and no `--host`: either is answered with `--listen`.

`--window` shows the page in [a window of its own](#in-a-window-of-its-own), and `--welcome`
opens [the welcome](#the-welcome-no-project) and no project.

`--secret`, `--workspace`, `--origin`, `--address`, `--app-listen` and `--app-address` are for
[running it for someone else's browser](#hosted-for-someone-elses-browser), `--page` for
[its host's page](#the-page-apart-from-its-server), and `--record` for
[a recording](#a-recording-a-project-with-no-server).

## The picture and the code

- **Click a box to select it.** The diagram highlights its direct dependencies and the boxes
  that depend on it. Select a layer or module to read its description.
  Click another box to switch selections. Click the background or press Escape to clear the
  highlights and close the description. The URL records the selection (`chosen=layer%3Acore`).
  - **A double click on a layer or a module opens it:** the picture becomes the picture of what
    it holds. The line of crumbs at the top left of the picture, under its bar, says where it is,
    and each part of that line goes back.
  - **A [project inside this one](arch.md#projects-inside-a-project) opens the same way,** from its
    green box, and its layers and modules open from there. **Find** covers what it holds once it
    has been opened.
  - **From the keyboard,** Enter on a box opens it, or chooses it where it does not open, and
    Space chooses it.
- **The picture's bar**, above the crumbs, holds what the picture shows: **Layers** and
  **Spaces**, the profile and **Changes**. Layer details sit inside the canvas.
- **The picture is a canvas.** A drag moves it, and so do the wheel and two fingers on a trackpad;
  a pinch, or the wheel with Ctrl or Cmd held, zooms where the pointer is. At the lower right,
  `−` and `+` zoom, the percentage fits the picture so that it reads (a tall one to its width),
  and the frame beside it shows the whole picture however small. A double click on the background
  fits it again. At maximum zoom, zoom in again over a box with an arrow to open it,
  or select it and press the plus button. At minimum zoom, zoom out again to go up
  one breadcrumb. Until you move the camera, the picture stays fitted as the window,
  panels and cards change.
- **One picture becomes the next.** A box that is in both moves to its new place and takes its
  new size and colors, a line that still joins the same two boxes is routed anew as they move,
  what is gone fades and what is new comes in last. A layer opened grows out of its box, and
  going back folds it into that box again. Filtering declarations or resizing the window
  positions the nodes immediately. Turn on **Reduce motion** in Settings or in your system
  preferences to skip transitions between pictures.
- **A legend at the lower left says what the picture's marks mean:** the bar at a box's edge
  that tells a layer from a module, a space, an app or a project inside this one, a dashed box, a box across the width, the
  chevron of a box that opens, a solid arrow and a dotted one, lines that join, the words beside
  an arrow, the colors of what has changed and what a change does not reach, and the outlines of
  the box whose code is shown and of where an agent is. It lists only the marks the picture shown
  has, each drawn as the picture draws it, so it changes with the picture. The list starts folded to keep the diagram clear.
  Click **Legend** to open or close it. The page remembers your choice.
- **Hover over an arrow** to see which box imports names from the other, how many names
  it imports and which rules allow the import. Thicker arrows carry more distinct names.
  Click the arrow to list the names and read the rules. A shared line lists imports for
  all its branches. Press Escape or click elsewhere to dismiss the list.
  - **Click an imported name** to follow it to its declaration. For a Jac function with an
    inline body, this opens the function graph. An external name can lead to its import.
- **Find** looks up a layer, module or wired name as you type. Press `/` to focus it.
  Opening a module shows its declarations. A name takes you to the provider.
- **Layers and Spaces** switch the view, in a project of more than one space, and a project
  with profiles has a list of them.
- **Layer summaries** appear in the diagram. Hover over a layer or focus it with the
  keyboard to see its contents.
- **A layer opened says what it is for**: where it has a docstring, a card holds its name, its
  summary and the rest of the docstring as Markdown, which **Less** folds and **More** opens
  again. A layer that is chosen takes the card's place until nothing is chosen.
- **Changes** always carries the lines added and removed since the revision it compares with,
  whatever is shown. Pressed, it marks [what has changed](arch.md#what-has-changed---diff) on the
  picture. Beside it the toolbar then says what is compared, such as *On disk now, compared with
  the start of turn 2*, and **Show current** goes back to the project as it is on disk. The boxes
  drawn solid are always the project on disk; a dashed red one is gone since. Commits that a
  pull brings in during a turn are not among its changes. Hover over **Changes** to see the file count.
  - Toggle **Changes** while exploring a Jac module or body to keep your place.
    The same marks follow you from a module to a declaration and into a body.
    An amber `~ +8 −2` means eight lines were added and two removed. A type’s totals
    include its methods, even when their bodies live in annexes. Green marks new
    code. Inside nodes, a green plus and a red minus identify added and removed lines.
  - Click a card’s change count to jump to its first change, including changes in
    implementation annexes. Use **Previous** and **Next** or press `p` and `n` to visit each change in the current project,
    layer or module. Press `[` and `]` to move by file, or choose a file by module.
    Files appear in dependency order. The counter shows your place in that order.
  - For files such as `archwire.jac`, the source pane folds unchanged lines between
    changes. Click a fold to open it or select **Whole file**.
  - The card of an arrow lists the names it gained and lost, and a click on an arrow that is new
    or changed shows its wire in `archwire.jac`.

  `exojac code --diff` opens the page with it on.
- **Settings → Code → Open Jac modules as** lets you choose **Program graph**
  (the default) or **Source code**. The choice applies to the current file when you
  close Settings and to modules you open later. Source code opens the original
  source pane alongside the wiring diagram. In both Code and Files, the source pane
  renders a scrolling window for large files. The language server still sees the
  entire working Jac file. Switching to Zen and back keeps your reading position
  when the project is unchanged.
- **Double-click a Jac module** or press Enter to open it in your preferred view.
  In the program graph, each archetype’s node lists its fields. Its methods and abilities branch off as
  separate nodes. Filter by name or signature to narrow the picture.
  The toolbar stays in place as you explore. Use the breadcrumbs to return to an
  enclosing type, module or layer. **Wires** shows the module and its dependencies.
  Project search lists matching nodes in the current picture first. Choose a result
  to select the node and bring it into view.
- **The source stands beside the program graph.** While a module, a type or a body is open in the
  graph, the source pane shows its file at the right. It marks the lines of the function or type
  that is open, or of the node you select, and scrolls to them. The pane closes when you go back to
  a layer. **Source** in the toolbar hides it and brings it back, and so does **Settings → Code →
  Show code beside the graph**. The page remembers your choice.
- **Click once to select a node. Double-click or press Enter to open it.** Open an
  archetype to focus on its members, or open a function, method or ability to see its body, including
  an implementation in an annex. Read the highlighted statements from top to bottom.
  A single click on a name selects its statement. The highlighted wires show where
  control comes from and where it can go next. Selecting a declaration traces its
  connection back to its parent, even when the parent is off screen.
  Choose a label on a connecting line to emphasize that path. Use the minus button
  to fold a region. **Body** and **Finally** appear side by side. The dashed
  **Finally** connector marks cleanup that runs whenever the try statement exits,
  including on an early return.
  The graph shows the source structure. It does not trace an actual execution.
- **Hover over a name** to inspect it. Double-click to see its declaration, with the
  owning archetype in view. Ctrl-click or Cmd-click for its definition, or Alt-click
  for implementations. Double-click `spawn` or `visit` for the
  abilities that may fire. Right-click a name to find references or go to its type.
  Drag to pan. The legend follows the current picture. Zoom, fit and background preferences
  apply to declarations and bodies too. Back or Escape restores the
  previous view, including its filter, zoom and folded regions.
- **History** opens Jac declarations and bodies at the selected revision. Follow a
  definition to see it in that revision. Use **Repo → Files** to read a whole file.
- **The page follows the project.** It asks the server each second whether a file it read has
  changed, and the server reads the project again when one has.
- **A wiring error is drawn where it is.** `exojac code` does not refuse a project with errors: it
  draws the wire or the box in red. `exojac check` prints each error with its code and its place.
- **The page loads nothing from anywhere else.** Its code is a Jac program, compiled for the
  browser when exojac is built, and it is served from the same address as the picture, or by
  [its host](#hosted-for-someone-elses-browser).

The program graph and file reader share [the language server](lsp.md) started by
`exojac code`. Moving between declarations and bodies in the same program keeps its
analysis active. You can follow a unique declaration and its `impl` in either direction
while the program is being checked. A use inside a body can still wait for the
compiler to resolve it. The first **Find references** request starts indexing the
project's other programs. Other languages have syntax highlighting without Jac language
services. Only files of the project and of exojac's runtime are shown.

## Workspaces

The pressed button on the right of the top bar shows which workspace is open.

| Button | Shows |
|---|---|
| **Code** | The picture with its code, and one session's conversation beside it. It is what the page opens on |
| **Studio** | [JacGame Studio](#jacgame-studio), in a project that uses JacGame |
| **Zen** | [Zen](#zen): conversations over the whole page, in panes you split, in place of both |
| **Repo** | [The repository](#the-repository): its changes, files, history and branches, and its host's pull requests, issues and runs, in place of both |
| **Docs** | [The docs](#the-docs), in place of the picture |

## JacGame Studio

A **JacGame** game is one program that runs in a Vulkan window and in a WebGPU page.
To start your own, see [Making games](../games/index.md). To see what it can do, open an example
directory in Studio, select an app and choose **Run**.
You can also run `exojac dev` followed by the app name in that directory.

| Game | Directory | Native Vulkan app | Browser WebGPU app |
|---|---|---|---|
| Star Catch | `examples/starcatch` | `starcatch` | `starlight` |
| Cube Shooter | `examples/cube_shooter` | `shooter` | `bullseye` |
| Perihelion | `examples/perihelion` | `perihelion` | `observatory` |
| Little Isle | what `exojac create --game` makes | `isle_desktop` | `isle` |
| Little Hollow | what `exojac create --game-2d` makes | `hollow_desktop` | `hollow` |

Both apps of a game run the same program and import the same modules. The page adds
[`jacgame.player`](../games/index.md#in-a-page-jacgameplayer), which plays it.

For a small native game, start with [Hold the Light](../games/canvas.md#a-2d-canvas).
For Rocket Arena, follow **Run it** in `examples/jaclang_org/README.md`
and open **Tech demo** on the local site. For Vulkan, run
`exojac dev rocket` in `examples/jaclang_org`.

**Studio** appears beside **Code** in a project that uses JacGame, as soon as a module
imports it. **Settings → Workspaces → JacGame Studio** offers it in every project, or never.
To start here each time, choose **Studio** in **Open projects in**: other projects open in
Code. Opening Studio leaves the decision to run a project to you. When an agent you follow
starts a game, Studio opens by itself.

The running game fills the window and everything else floats over it. You watch an agent
work in the game itself, point at what you want changed, and decide what to keep.

| Where | What it does |
|---|---|
| Top left | Stops or runs the app and shows what it prints. |
| Top middle | What a click does. **Play**: click the game and you are in it, with its keys and its own display. **Escape** takes you out, and a click takes you in again. **Direct**: a click selects, and you move and point at things. A game you run is in **Play**. While an agent works it is in **Direct**, so you can watch and point, and it is yours to play when the agent is done. Choosing something in **Details** is **Direct** too. The bars and the prompt are hidden while you are in the game. |
| Top right | **Follow agent**, the camera and overlays, the conversation, and the **Details** drawer. |
| The prompt | Tells the agent what to change. It carries what you selected, the spot you clicked and the changes you made since it last spoke. |
| The strip | One picture for each step of the scene, with **Undo**, **Redo**, a replay of the build and **Save**. |
| The transport | Plays, scrubs and steps the recorded run or the camera sequence, and captures a take. |

#### Watching an agent

An agent changes the [scene](../games/scene.md) of a running game one step at a time.
For each step the camera flies to what it is changing, the object glows and carries the
agent's tag, and a caption says what the step does and why. Its picture joins the strip.

When the step changes an asset, Studio opens [that asset](#one-asset-by-itself): the material on its ball,
the walk on its model, the sound's wave. The fields it changed glow. When the agent goes on to
something in the world, so does the view.

**Take over whenever you like.** Move the view, open something else or change a value, and following
pauses while the agent goes on. A chip says where it is, **Agent is on** *hero walk*. **Rejoin** takes
you there. Leave the page alone for 45 seconds with nothing chosen, open or typed, and following goes on by itself. The bars' buttons, the
prompt and the conversation do not pause it. A value you set while the agent works is yours for that turn: an edit of the agent's leaves it
as you set it, and the agent is told so.

Under the caption a small terminal shows what the agent is really running: each command and
the last lines it printed, and each edit with some of the lines it changed. A command's output
comes as it is printed when the agent's program sends it so, and when the command ends
otherwise. The button in its corner folds it away, and it stays as you leave it.

While a game is built for the first time, the view says **Building** and its name over a small
terminal of its own: the `exojac dev` command, then each stage of the build with how long it has
taken. It gives way to the game.

An agent also writes the game's code: its models, components and rules. A bar runs across
the top of Studio while that builds, and the world keeps running until the new build is
ready. Studio then compares it with the one before. The camera visits what is new, a caption
names it (**New: Windmill, Bridge**), and the strip gets a picture of it. A build or a saved file that
changed an asset opens it (**Changed: fire**). The builds before
it stay in the strip: choose one to fly to what it added. If a build fails, the last one that
worked stays in view and goes on running, **Build failed** stands beside its name, and a card
lists the errors: choose one to open its file at the line. A scene file the game cannot use is
listed there too, and the scene before it stays in view. A game that draws a
[`Level`](../games/index.md#a-level-jacgamelevel) shows a change to its scene file as soon as the file is
saved, with nothing to build. **Ask the agent to fix it** hands
the failure to the agent when it is not already working.

When the turn ends, a card names what changed. **Before** and **After** switch the world
between the two. **Side by side** plays the same moments of both, of the world or of the asset that is open. **Keep** accepts the
change and **Drop** returns the scene to where it was. What you changed yourself meanwhile stays: only a step of
yours that stood on one of the agent's goes with it, and a notice names it. Dropped steps stay in the strip,
**set aside**, until you remove them.

#### Pointing and changing things yourself

These work in a game that has a scene and [says where its camera is](../games/studio-link.md#studio-wire-contract).

| To | Do this |
|---|---|
| Select | Click an object. Its name joins the prompt. **Shift**, **Ctrl** or **⌘** adds another, and a drag, a copy or a removal then takes them all. Lights, sounds and other things with no model show a small icon to click. A click on a part of a placed scene takes the whole of it, and a second one the part. In an area, a scene with a `reach`, a click takes the thing itself. |
| Point at anything else | Click it. **This spot** joins the prompt, and the agent gets a picture with the place you clicked. |
| Move, turn or size | Drag the object or a handle. From above an object slides over the ground. When you look nearly level it moves up, down and across. **W**, **E** and **R** choose the tool. Hold **Ctrl** or **⌘** to snap. |
| Look around | Drag empty space or the ground you are over to orbit, **Shift**-drag to pan, scroll to go nearer. Right-drag looks around, and with it held **W**, **A**, **S**, **D**, **Q** and **E** fly. |
| Look at the selection | **F**, or double-click. |
| Duplicate, remove or group | **Ctrl** or **⌘** + **D**, **Delete**, and + **G** to put what is selected under one new entity. The copies are what is selected after a duplicate. |
| Undo, redo, save | **Ctrl** or **⌘** + **Z**, with **Shift** to redo, and + **S**. |
| Write to the agent | **/** goes to the prompt. |

A drag is one step in the strip. An edit shows at once and the run goes on from the moment
it had reached: the game plays its recorded input again under the changed scene, between
frames. Choose any step to show the scene as it was then. A
change made from an earlier step starts a branch, and the steps you left are set aside.
Nothing reaches the file until **Save**. When the game is built again, Studio makes the
changes you have not saved on the new build too, each as its own step. If one no longer
fits, because the object it changed is gone, a notice names it. Studio refuses to save when the file changed on
disk after the game read it. Saving leaves the game running, with its history.

A native game draws in Studio too, at the size of the view. Its own window stays out of the way
until **Play**, which brings it to the front, and goes again when you come back.

#### Details

Press **I** or choose **Details** for the drawer. The world stays in view beside it.

| Section | What it holds |
|---|---|
| Scene | The scene's entities under the name of its file, then the other objects the game lists. **Add…** puts a light, a sound, a decal, a sky, a terrain or one of the game's own components where the camera is looking. Select an entity to edit its name, placement and components, to add or remove a component, or to copy it, add a child or remove it. What is in a [placed scene](../games/worlds.md#a-large-world) is listed while that or a part of it is selected, and [is changed there](#scenes-in-the-scene). With several selected, a field shows what they share and an edit changes them all. |
| Assets | A picture of each asset of a [`Level`](../games/index.md) under its kind, how many times the scene uses a model, and **New** on those the last build added or changed. Choose one to [open it by itself](#one-asset-by-itself), or drag it into the world. Then mesh triangle counts, buffer sizes, surface properties and shared colors, the GPU passes with their bindings, and the project's files. Preview an image, audio clip or video the browser supports, up to 12 MiB. **Open file** takes you to Repo. |
| Rules | The sequence's tracks, the events of the run, the next objective and your takes. Click a crossing time to rewind. **Open rules** shows the source. |
| Build | Build status, draw counts, memory, frame intervals and GPU pass times. **Frame interval p95** and the graph use time between frames, including browser scheduling. The budget comes from the game's tick rate. **No timestamp** means the device did not report a duration for that pass, and a zero is a measured value. |

A game without a scene keeps its own camera and controls, and the drawer inspects it.

#### A 2D game

A scene with [painted layers](../games/painting.md) is worked on from the front. **Front** turns the view straight
again, and **Snap** moves things a quarter of a metre at a time.

| To | Do this |
|---|---|
| Pan | Drag where there is nothing, or **Shift**-drag anywhere. Scroll goes nearer. **Alt** and a drag turn the view |
| Select what is beneath | Click again. A click takes what is painted there, not the clear part of a picture |
| Move | Drag it. It stays at its depth, which is the third number of **at** |
| Bring forward, send back | **]** and **[** change its `order` among what is at the same depth |
| Flip | **X** shows a sprite the other way round |
| Shape the ground | Select a `Bank` and drag its points. A cross between two adds one, and **Delete** takes away the point you chose. The grass and what is solid follow as you drag |
| Paint tiles | Select a `Tiles`, choose a tile in **Details** and drag. Outside its edge the map grows. **Fill** changes what is alike and joined, and **Erase** takes tiles away |
| Work on one depth | **Depth**, at the top of **Scene**, hides what is in front, in the plane of play, behind or far, or locks it so that clicks go through it. The game still shows it |

**Add…** has **Sprite**, **Ground**, **Tiles**, **Puppet**, **Pool** and **Ambience**. New ground and tiles look like those
nearest to them. An image, a sheet or a puppet dragged from **Assets** stands where you let it go.

#### Assets and importing

A [`Level`](../games/index.md#assets) reads its models, materials, images and sounds from the project's assets
folder. In **Assets**, choose **Import…**, or drop the files on the world.
In the app, choose **Import…**: a file dropped on its window goes to the conversation.

- **A model from another tool** is kept as you made it, and Studio writes a `.glb` of the same name
  beside it. It reads `.fbx` and `.obj` itself. For a `.blend` it runs the Blender installed on this
  machine, or the one the `BLENDER` environment variable names. Without Blender, export glTF there and import that.
- **Aseprite's files are read as they are.** A Photoshop `.psd` becomes a scene of its layers, and the `.json` that
  Spine exports, with its `.atlas`, a puppet. Studio writes the `.scene` or the `.puppet` beside it.
- **Save the model in its own tool and the game shows it,** with nothing to import again. Studio watches the model
  files of the folder while the project is open. It does not watch the `.mtl` file or the images beside
  a model, so save the model itself after you change those.
- A `.glb` you replace with your own is left alone. A notice names images that were not found.
- Commit both files. A build reads only the `.glb`, so a machine without Blender can build the game.

**New…** makes any asset that Studio [edits by hand](#making-things-by-hand): a material, fire or smoke, a menu, a drawing, a
model of clay, a song, a sound, a creature's behavior, a talk, rules, a table. Drag a material onto an object to put it on, a behavior onto the creature that is to
have it, a talk onto whom it is with, an image onto a field of a material, and a model, an effect, a sound or a scene into the world.

What you make or change in an asset is one of the scene's steps, like any other: it has a picture in the
strip, **Undo** takes it back, and **Save** writes it with the scene. The notice after a save names each file.

#### One asset by itself

Choose an asset in **Assets**, or **Open** beside a field that names one. It stands alone in the running
game, drawn by the game's own renderer, and **Details** has its fields and where it is used. A change
shows there and on everything that uses it. **Escape** goes back to the world. Drag to turn it, scroll
to go nearer, and press **F** to fit it to the view.

| Asset | What you see | What you can change |
|---|---|---|
| Material | It on a ball, a cube, a floor or one of the game's models | Its fields and images |
| Model | It lit, or its triangles, its normals, a checkerboard or its skeleton, with a person of 1.78 metres to compare. Its clips play | Its [fitting](../games/index.md#assets): size, turn, place, a material for each part and what is bumped into. **Make an act graph** starts its `.moves` |
| Image | It flat, one channel of it, repeated, or its smaller copies | **Crop** and **Resize** it, keep it as PNG or as KTX2, and **Combine channels** of up to three images into a new one. **Cut into frames** makes a sheet of it |
| Sheet of frames | Its picture with each frame numbered, the clip playing beside it, and its frames in a strip as wide as they are long | Cut it into an even grid, by hand, or with **Find frames**. Drag a frame in the strip to move it, its right edge to keep it longer, and say what happens at it. Drag the boxes and the pivot on the picture. **,** and **.** go from frame to frame |
| Puppet | It from the front, its clips and its bones | What plays and at what speed. Its file, or Spine, has the rest |
| Moves | The acts as a graph while the model plays them, with a slider or a button for each value the rules would set | Drag from one act to another for a turn. Choose either for its fields, and blend clips along a value |
| Effect | It running, slower if you like, or moved around to see its trail | Its fields. Draw size and alpha over a particle's life, and pick its colors |
| Sound | Its wave. **Space** plays it, as near or as far as you stand | Drag its ends and its fades. **Trim silence** and **Level it** |
| Sky | It around a model and three balls, or laid flat | Its brightness and where its sun is, on the `Sky` that shows it. **Match the sun to it** lights the game from the image's sun |
| Scene | It alone, and its entities | [Everything in it](#scenes-in-the-scene) |
| Font | Your text at the sizes a game writes | **Use it for the game's text** asks the agent. It names the letters it lacks |

A model, a picture or a sound that came from another tool is opened there with **Open in Blender**, or in the tool it came from.
What you save there shows here. What Studio itself makes is [text you and the agent both edit](#making-things-by-hand).

The prompt carries the asset that is open. Click a spot on a model, a moment of a clip or an act, and the
agent is told that too.

#### Making things by hand

A whole game can be made here, with no other tool. Every kind of asset has an editor, and **each writes the same text the agent
does**, so what one of you makes the other can change. The buttons at the top say what your hand does, and **Look** only looks.

| Open | Then | To |
|---|---|---|
| A model or a puppet | **Animate** | Pose it: drag a hand or a foot and the limb follows, or turn one joint by its rings. A pose is a key at the time where the playhead is. The timeline below has the keys of each joint: drag them, drag the ends of the clip to cut it, choose how one goes on to the next, and draw its curve. **K** keys the pose. A mark says what happens at a moment, a step or a blow, for the game to hear. A clip can begin with another model's |
| A puppet | **Build** | Put it together from pictures: place and order its parts, add bones, and give a part weights so that it bends |
| A model of clay (`.clay`) | **Sculpt** | Choose a shape and move, turn or size it, **Add** clay where you drag, **Carve** it away, **Paint** it, place its joints. **X** mirrors |
| A texture (`.grain`) | its layers | Stack patterns, and see it on a ball as you go |
| A drawing (`.draw`) | the brushes | Draw with a pen or a mouse, in layers and frames, with the frames around this one showing through. Filling stops at the lines, and closes small gaps in them. A lasso takes strokes to move, turn or color |
| A screen (`.screen`) | its items | Drag menus and meters where they belong. They snap to one another, and other shapes of screen show how they hold |
| A tune (`.tune`) | **Compose** | Click notes onto the roll, drag them and drag their ends. The faint notes after a voice's own are its repeats: change one, or place a note among them, and they are written out, so the rest sounds as before. **M** and **S** silence a voice or hear it alone. A short sound plays after each change |
| A mixer (`.mixer`) | the faders | Say how loud each group of sounds is, and drag a sound to another group |
| A talk (`.talk`) | the board | Write lines and answers, and drag from an answer to the line it leads to. **Try it** plays it beside the board |
| A behavior (`.mind`) | the board | Lay out what a creature does and drag from state to state for a turn. While the game runs, the state each creature is in lights up |
| Rules (`.logic`) | the cards | Choose what happens and what is done then. A card says how often its rule has done it, and what went wrong |
| A table (`.table`) | the grid | Type into it, or paste cells from a spreadsheet |

Each change is a step in the strip, with **Undo** and **Save**, like one in the world. **Space** plays, **[** and **]** size a brush, and **Escape**
lets go of what is chosen, then goes back to the world. The prompt carries what you have chosen: a joint at a second, two notes, a
rule. So *make this one slower* is enough.

**Work while the agent works.** You can edit anything meanwhile. If it writes a file you have unsaved changes in, both are kept: yours are laid over its new
version, and a notice says which no longer fit. To have it to yourself, choose **Take over** beside the agent's name. It stops, a card
says where, and your changes go on being yours. **Hand back** saves them, tells the agent what you changed, and lets it go on with what
you had asked, or with what you write first. **Not now** leaves it stopped, and the agent is told of your changes when you next ask it something.

**What you have not saved is kept.** Studio writes your unsaved steps to `.jac/studio` as you make them. If the app, the browser or the machine stops, they are
back in the strip when you next run the game, and a notice says how many.

#### Scenes in the scene

**Make a scene of anything you want again.** Select an entity, and under **Reuse as** choose **Make
scene**. It and what is under it become a scene file in the assets, and an `Instance` stands where they were.
Place it again from **Assets**.

Select a part of a scene that is placed more than once and say **where a change goes**. **Every one** changes the scene's file, so
every place it is in. **This one** keeps it with this copy. A field that a copy has of its own is marked:
give its value to every one, or make it the same as the others again. **Unpack** makes a copy into plain
entities that belong to no scene. Open the scene from **Assets** to work on it alone.

#### Terrain

**Add… → Terrain** makes flat ground 128 metres across. Select a terrain, in the list of the scene, and press **B**
for its brushes. **Raise**, **Lower**, **Smooth**, **Flatten**, **Roughen**, **Terrace** and **Wear** shape
it, and the paints lay the materials its fields name. **[** and **]** change how far the brush reaches. A
stroke is one step.

**Details** has what works on all of it at once:

- **Shape all of it**: **Rain on** cuts valleys and leaves soil below, **Settle** lets what is too steep
  slide down, and **Smooth** takes the edges off.
- **Paint by its shape** lays a material on every slope or height between two values: rock on what is
  steeper than 35°, snow above 80%.
- **How the ground is shown** colors it by height, by slope or by what is painted.

**Add… → Scatter** covers the ground around it with a model, such as grass, stones or trees.

#### A sequence or a film

Select an entity with a `Sequence` for its timeline. Drag along it to see the entity there while the
game stands still, or choose **Play it here**. Move the entity and press **K** to key it at that second.
Drag a key to another time, or choose it to say how it goes on from there or to remove it. The dotted line
in the world is the path.

**Add… → Film** makes a [film](../games/characters.md#films). Look at the world as the shot should, and choose **Shot
from here**: it cuts at that time to a new camera that sees what you see. On a shot that begins at that
time it aims its camera again. Drag a cut to move it. **Through cameras** shows the film as a player sees
it. Add the entities that move in it as tracks, and key them there.

#### What to try

Make a game with `exojac create isles --game`, open its folder and choose **Studio → isle → Run**. Click a
star and drag it: it stays where you let go, on the ground. Choose **Play** and run about with **WASD** and
**Space**, then come back with **Escape** and drag the timeline to any moment of what you played. Open
**hero** in **Assets**, look at its clips, and ask the agent for a hat.

In `examples/perihelion`, select **Orbit** in **Assets** to inspect the compute dispatch.
**Accretion disk** reads the same storage binding to draw the particles. Pause and step
once to advance the orbits by 1/60 second.

#### Takes

**Capture** keeps the frame as a take in this project page. Select it and click the image
to mark a point. A request you send while a take is open carries its picture, selection,
camera, events and measurements, with the input changes through that tick.

Studio keeps the last eight takes in memory. Export a take before closing the page.
Its JSON includes the image, scene data and any recorded inputs.
A camera sequence can be imported without player inputs. Games with
input replay require one input per recorded tick. For an isolated change,
use **Worktree** in a Git project, run the same game there and **Import take**. Choose
**Compare with current** to replay the saved inputs at the original tick, camera and
resolution. Drag the split across the two images. Choose **Keep
proposal** to save the reproduced frame as a new local take when the game
supports it. Keeping a take leaves files and branches unchanged.
Use **Changes** to review the files. Removing a take only removes its local snapshot.

### Games are made with JacGame

The agent that works in exojac's editor makes games and 3D worlds with JacGame, so that Studio can
show them. Where the project imports another engine (`three`, Babylon, PlayCanvas, Phaser, A-Frame,
Excalibur or Kaplay) from npm, or a package built on one (`@react-three/fiber`), the agent's
`app` tool does not start it, and its `check` tool says to take the package out.

- **It holds only for the editor's agent.** `exojac check`, `exojac build` and `exojac dev` accept
  any package, and **Run** on the App card starts the app for you.
- **A project that already had the engine is left alone:** one whose committed `jac.toml` lists it.
- An engine that a page loads by a script's address, and not from npm, is not seen.

## Project terminals

In **Code**, choose **Toggle terminal** next to the image button in the prompt, or
press **Ctrl + backtick**. The first time you open it, a shell starts in the
project directory. The panel slides up under the prompt and leaves the architecture
in view. Press the shortcut again to hide it and return to the prompt.

- **+** opens another shell. Each tab keeps its own working directory and history.
  **Hide terminal** leaves the shells running. The **×** on a tab ends that shell.
- Drag the divider or focus it and press the up and down arrows to change the height.
  **Maximize terminal** fills the conversation column. **Restore terminal** brings
  the prompt back.
- Select terminal text and choose **Add to prompt** to put it in the current draft.
  Check it for secrets before you send it. The terminal doesn't send its contents
  to the agent automatically.
- Under each command, the conversation shows the last lines it printed: up to six while it
  runs, three once it has ended. Unfold the command for all of it.
- Choose **View command output** on a command in the conversation to read the
  agent's output in a separate tab. Opening that tab never runs the command.
- In [Zen](#zen), each pane opens a terminal of its own below its conversation.

A terminal shows UTF-8 text. Where your environment sets none of `LC_ALL`, `LC_CTYPE` and
`LANG`, as in an app opened from the Dock or a menu, the shell starts with
`LC_CTYPE=C.UTF-8`. An app that you run from the App card gets the same.

Terminals belong to the open project. Switching conversations keeps the same
shells. Switching projects takes you to that project's shells. Ending the
project server ends its shells. The terminal is available in Desktop and on a
local project page served on loopback. A recording has no shell.

## Zen

**Zen** gives the whole page to conversations, over the picture and the one conversation beside
it. It opens on one pane, which holds the conversation you used last. The list of sessions stays
where it is. The address keeps the view (`stage=zen`).

- **Split a pane to put another beside it,** or **add a row** to open one across the page below
  it. Both buttons are in the head of every pane. Each new pane holds a new session, which
  begins when you ask something in it. Panes of a row share its width, and rows share the height.
  **Split** is off when the row has no room for another pane. The page scrolls when the rows need
  more than its height.
- **A click on a session in the list shows it in the pane you used last.** If a pane shows it
  already, you go to that pane. An archived session opens again.
- **Every pane goes on by itself.** It has its whole conversation, with its own form, answers and
  buttons, so you can ask, answer and read several agents at once.
- **Terminal opens a shell below the conversation of its pane.** **Ctrl + backtick** opens and
  hides the one of the pane you used last. Hiding it leaves the shell running. The **×** over the
  terminal ends the shell. The shells are the [project's](#project-terminals), so each is a tab of
  the terminal in Code too.
- **Closing a pane leaves its session and its shell running.** Find the session in the list, and
  the shell in the terminal in Code. The last pane has no close button.
- **A pane's head names its session.** Point at it to rename the session, archive it while it is
  idle, or show the conversation beside the code.
- **Code shows the picture again,** with the conversation of the pane used last beside it. So do
  **Review** and a file an agent names in a pane. Zen keeps its panes until you reload the page or
  open another project.
- **The picture follows no agent while Zen is shown.** It follows the session beside it again
  once the page shows the code.

## The repository

**Repo** opens on **Changes** alongside the conversation and terminal. Select **Files** to browse the project, even before you initialize Git. Select **Settings →
Open projects in → Repo** to make it your starting view. Use **Project** for storage,
**History** for past revisions and **Branches** for branches and stashes.

When the project has a GitHub remote, **Pull requests**, **Issues** and **Actions**
appear in Repo. Sign in to GitHub when prompted. If the repository has issues disabled,
Repo hides **Issues**. You can [connect a remote](#saving-and-sharing-a-repository)
from **Project**.

Changes refresh while you work. Select **All changes** to leave a file or module.
Review history and draft a message during a turn. Staging, committing, discarding and
stashing wait until the agent finishes. **Stash all** includes untracked files, even
outside a filtered view. Commit messages survive tab changes.

Everything it does to the repository is a command of [`exojac git`](git.md) run in the project,
and what the command said is shown when it is refused. It starts no `git` of the
machine's. It asks a `gh` that is there for its [sign-in](#signing-in-to-the-host), and needs neither.

The head of the view says where the work is: the branch, and how far it is ahead of and behind
the branch it follows, with what closes the distance: **Fetch**, **Pull**, **Push**, and for
a branch that has gone apart from what it follows **Rebase onto** and **Merge**. A branch that
follows nothing is pushed to the remote and follows it there. A merge, a rebase, a cherry-pick or a
revert that stopped part way is said there, with **Go on** and **Abort**.

| Tab | Shows, and does |
|---|---|
| **Changes** | The files staged, changed, not tracked and in conflict, each with the lines it adds and takes away, and the change of the one chosen. A file, a module, a layer or all listed files can be staged and unstaged, a change is discarded, the changes are stashed. **Commit** makes a commit of what is staged with what you wrote (Ctrl or Cmd with Enter does too), and **Amend** changes the last one |
| **Files** | [Browse files](#browsing-files), preview images and Markdown, and read highlighted source alongside the conversation |
| **Project** | [Save or share a repository](#saving-and-sharing-a-repository), see the current branch and manage storage. With a GitHub remote, review pull requests, assigned issues and runs on this branch |
| **History** | The commits of every branch, or of this one, newest first, each with the branches and tags at it, narrowed by text in their messages. A commit chosen shows its message and what it changed, file by file |
| **Branches** | The branches, each with what it follows and how far apart they are: one is switched to, made (**New**), merged into this one, and deleted, one whose commits are nowhere else only by **Delete unmerged**. Below them the stashes (**Apply**, **Drop**), the work trees, the remote branches and the tags |
| **Pull requests** | The host's pull requests, filtered as the host filters them (`is:open author:@me`). One opened shows its conversation, its review threads, its checks and its files as patches. It is commented on, reviewed (a click on a line of a patch writes a comment there; **Approve**, **Request changes** or **Send as comments** sends them as one review), its threads answered and resolved, its branch updated, and it is made a draft or ready, merged, closed and opened again. **Cancel** beside the checks or on the Checks tab stops a queued or running GitHub Actions workflow after confirmation. If several workflows are active, each has its own button. **Check out** fetches its branch and goes to it. **Architecture** shows the changes since the common ancestor. If the revisions are missing locally, **Fetch for review** gets them without switching branches. **New** opens one for this branch |
| **Issues** | The host's issues, filtered the same way: one is read, commented on, closed and opened again, and a new one written |
| **Actions** | The workflow runs, of one workflow or of all, of this branch or of every one, and by status, followed as they go. A run shows its jobs and their steps, and a job its log, opened at what failed. A run is run again, whole or its failed jobs, or cancelled; a run of a contributor's branch that waits is approved, and a deployment that waits for review is approved or rejected. **Run workflow** starts one that can be started by hand, on the branch or tag you choose, with a field for each input its file declares there: a list for a choice or an environment, a box to tick for a boolean. A workflow is turned off and on there too |

### Review changes on the architecture

**Changes** shows the working tree on [the project diagram](#the-picture-and-the-code).
Choose a file to open its change. In **Changes**, choose a layer or module to narrow the
file list. Select **All changes** to restore the whole list. **Stage shown** and
**Unstage shown** affect only the files listed in that group. **Commit** includes everything
staged, including files outside the current selection.

Select a connection to inspect it. Expand the changed wires to see which names were added
or removed. Drag to pan and use **−** and **+** to zoom, just as in **Code**.
Click the zoom percentage to return to a readable scale or **See the whole picture**
to fit the diagram. In a branch comparison each side has its own zoom and position.
**Open in Code** takes the selected revision and focus to the source view.

- In **History**, select a commit or use the slider to move through the listed commits.
  The diagram compares a commit with its first parent.
- In **Branches**, **Compare** shows both branches since their common ancestor and lists
  the modules changed on both sides.
- In a pull request, the same selection filters **Files** and review threads in
  **Conversation**. Both have the diagram folded under **Architecture**, and say what is
  selected with **Show all** beside it. In an issue, expand **Link architecture** to insert a layer, module or
  wire into the comment draft. You can edit the comment before sending it.
- In **Actions**, the diagram uses the workflow file at the run's revision when available
  locally. Arrows show declared job dependencies. A job opens its log when its displayed
  name matches exactly one declaration and one run job. Matrix names can differ.

### Working with the repository

- **Work is handed to a session from where it is found.** **Hand to a session** on a pull
  request, **Address in a session** on a review thread, **Hand the failures to a session** on
  checks or a run that failed, and **Start a session on this issue** write what is to be asked,
  with the lines, the log or the issue it is about, into a session's form. Nothing is sent until
  you send it. **Ask a session to write it**, on a new pull request, hands the branch to a session
  that writes its title and body for you to read.
- **The view follows the repository.** What is changed here is read again every few seconds while
  the view is shown, and when the page is looked at again; a run that is going is followed until
  it ends.
- **A project without Git** opens directly on **Files**. Use **Make this a repository** at the
  foot of the sessions pane to enable version control.
- File browsing requires a driving client. A [watcher](#one-who-drives-and-those-who-watch)
  cannot request the project's file tree or arbitrary file contents through Repo.
- **The welcome and a recording have no Repo.**

### Browsing files

Choose **Repo → Files** or press **Ctrl+P** (**⌘P** on macOS) to find a file by name
or path. Type a few letters in order, use the arrow keys and press **Enter**.
In the tree, the left and right arrows collapse and expand folders. Drag the divider to
resize the tree. **Show ignored files** includes local build output and other ignored paths.

The viewer is read-only and follows changes on disk. Jac uses the same highlighting,
outline and navigation as **Code**. Other supported languages and configuration
formats, including TOML, YAML, JSON, Python, Rust, C, JavaScript and TypeScript,
load their highlighting from the app. Unknown formats open as plain text.

- **Find and copy**. Press **Ctrl+F** or **⌘F** to find text. Use **Enter** and
  **Shift+Enter** to move between matching lines. Use the toolbar to wrap lines or
  copy the file.
- **Ask about some code**. Select text or click a line number and Shift-click
  another to select a range. **Ask agent** adds a file and line reference to the
  current draft. **Explain** also writes a question. You can remove the reference
  or edit the question before you send it. Select **••• → Ask agent** for the whole
  file when no lines are selected. Right-click a folder to reference the folder.
- **Follow a Jac name**. Ctrl-click (⌘-click on macOS) or double-click a name in a
  working file. Its definition, declaration or implementation opens in **Files** at the
  matching line and column. Use the **Back** and **Forward** arrows above the file
  or **Alt+Left** and **Alt+Right** to retrace your steps. A definition in the
  runtime outside the project opens in **Code**.
- **Find references**. Click a Jac name, then choose **Find references** below the
  source or press **Shift+F12**. You can also right-click the name and choose
  **Find references**. The first search waits for the project index. Results include
  declarations and are grouped by file. Select a line and column to read that use.
  The list stays open as you move between files. Press **Escape** or click **×** to
  close it. Commit snapshots have no live language services.
- **Move between views**. Choose **••• → Show in architecture** for a Jac file with
  a place in the diagram. The folder button in **Code** reveals the file in **Files**.
  A file link in a conversation step opens the file at the line the step names. A link to a pull
  request, an issue, a commit, a workflow run, a file at a commit, or the list of any of the first
  three opens in Repo, where it is of the repository of an open or a recent project. One of another
  project than the page's takes the window to that project. Any other link opens in the browser.
- **Explore a revision**. Choose **••• → File history** or right-click a folder and
  choose **Folder history**. Select a commit, then **Browse files** for its tree or
  **Open file** on a diff for that version. A reference from a snapshot includes the
  commit. Choose **Working tree** to return. Browsing never checks out the commit.
- **Open the file manager**. In a desktop window, **Open folder** opens the project
  in your system file manager. Choose **••• → Reveal in folder** to locate a file,
  including a binary you want to open in another app. To switch projects, use
  **Projects → Open a folder…**.

Switch Markdown and SVG between **Preview** and **Source**. Image previews have zoom
and fit controls. Above 2,500 source rows the viewer draws a scrolling window of
unwrapped lines and shows Markdown as source. Large non-Jac sources above 384,000
characters use plain text. Files above 4 MiB (12 MiB for images) or 250,000 source
rows show their size instead of a preview. Binary files also show metadata.
**Files** is available to the person driving the project. People watching or viewing
a recording can still read the code shown in the architecture.

### Signing in to the host

Where this computer is signed in to the host already, the view uses that and asks for nothing. It
looks, in this order, for:

1. The sign-in made in exojac itself, by one of the ways below.
2. A token in the environment: `GH_TOKEN` or `GITHUB_TOKEN` for github.com and `ghe.com` hosts, and
   `GH_ENTERPRISE_TOKEN` or `GITHUB_ENTERPRISE_TOKEN` for the host that `GH_HOST` names.
3. The account the [GitHub CLI](https://cli.github.com) is signed in to that host with, as
   `gh auth token` gives it.

A sign-in from the environment or `gh` is sent to its own host alone, over `https`, and exojac
keeps no copy of it. **Project** says which one is in use, beside your account name. None of them is
needed: where there is none, each tab that asks the host shows **Sign in** in place of what it
would show, and exojac signs in itself.

- **Through the browser**, where the host knows exojac as an app. **Sign in with a browser** shows
  a code, copies it, and opens the host's page for it; once the code is entered there and exojac
  is allowed, the view is signed in. Nothing is typed into exojac. github.com knows exojac. Another
  host knows it once an OAuth App with the device flow enabled is registered there and git is told
  its client id:

  ```sh
  exojac git config --global credential.https://github.example.com.oauthClientId <client id>
  ```

- **With a token**, where the host knows no app: the card takes a personal access token in place
  of the button. One that may read and write the repository, and its workflows where runs are to
  be started, is enough.
- **The sign-in is kept in exojac's configuration directory**, in the file `hosts`
  ([`EXOJAC_CONFIG_DIR`](../reference/environment.md#read-by-exojac)), which only its owner may
  read: one line for each host, as git's own `store` helper writes them. It is asked what the host
  says of who is signed in before it is kept, so a token the host refuses is kept nowhere.
- **`exojac git` uses it for its transfers to that host**, before the credential helpers git names
  ([Signing in to a server](git.md#signing-in-to-a-server)): once signed in, **Push**, **Pull**
  and **Fetch**, and `exojac git push` in a terminal, need nothing more. A transfer the host
  refuses for want of a sign-in shows the same card.
- **Sign out**, under your account name in **Project**, forgets it. It also stops exojac using what
  the environment or `gh` has for that host, which stay signed in themselves. **Use the sign-in
  of the GitHub CLI**, on the sign-in card, takes it up again.
- **An organization that asks for its single sign-on** refuses a sign-in that has not been through
  it. The view then shows **Single sign-on** with the address the host gave: **Open its single
  sign-on** opens it, and **Check again** reads once it is done. **Sign in again** forgets the
  sign-in, so that one made after the single sign-on carries it.

### Who commits

A commit is by a name and an email address. Where git has none, the Changes tab asks for them
above the message, filled in from the account signed in to the host where there is one, and keeps
them as git's own (`user.name` and `user.email`, for every repository of yours) as it commits.

### Saving and sharing a repository

On **Repo → Project**, choose **Sign in** if you are signed out of Exojac, then **Save to
Exojac** to save the committed branch to your
developer account. You can also select **Connect GitHub** to sign in and create a repository
under your account or organization. Review the owner, name and visibility before choosing
**Create and push**. To use an existing repository, connect its Git URL and review the
destination before pushing. A push to a public GitHub repository is public on GitHub.

**Share project**, on the same tab, shares a committed version. **Publish app**, at the head
of the [App card](#running-an-app), distributes an app built from it. The **Projects** menu has
both. See [Sharing and discovery](community.md) and
[Publishing](publish.md) for visibility options and how to prepare a draft.

The architecture in Repo groups changes by module. The Space and app labels come from the
project's archwire. Selecting a module narrows the list of changed files. A commit includes
every staged file, including staged files outside the selection.

## The docs

**Docs** in the top bar shows exojac's documentation, the pages [`exojac docs`](docs.md) prints,
in place of the picture, of Zen or of the repository. The sessions and the conversation stay
where they are,
so a page can be read beside what an agent says.

- **The map marks the page you are reading.** It sits to the left of the article and moves
  above it when the reading pane is narrow. The code view and the docs use the same Jac lexer.
- **A link to another page moves the reader there**, to the heading it names. The page read and
  its heading are in the address (`#docs=language%2Fwalkers&sect=spawn`), beside what else it
  holds, so an address opens the docs where they were, and the browser's Back goes back.
- **One box searches and looks up.** Typing shows the pages that mention the text, as
  [`docs search`](docs.md#search) finds them, each at the heading it matched. When the text is a
  word `exojac docs <word>` answers with a page or section (a diagnostic's code, a keyword, a command, a rule
  of the grammar), what defines it is the first result. Enter goes to the first result, and Escape
  clears the box.
- **A diagnostic's code opens its entry.** Resting on a diagnostic in the code shows it with its
  code; a click on the code opens the docs at what it means and how to fix it.
- **`×` closes the reader** and returns to the previous view. Choose **Code** to return to
  the diagram directly.

The pages are the ones this exojac carries, read by `exojac code`'s server when the page first
asks for them; [a page served apart](#the-page-apart-from-its-server) asks its server, as it does for
the picture. A recording has no Docs.

## Dark and light

Open **Settings** from the gear in the top bar. Under **Appearance**, choose **Dark** (the
default), **Light** or **System** to follow your device. Under **Palette**, choose **Graphite**
for warm grays or **Slate** for cooler ones. Graphite is the default. Changing the
theme keeps your palette.

Both choices take effect immediately. The desktop stores settings, including JacGame Studio
and the initial workspace, in `preferences.json` in its configuration directory.
In a browser the page saves the theme and palette for a year in the cookies
`exojac_theme` and `exojac_palette`. If the host names a `site` in
[`where.json`](#the-page-apart-from-its-server), the choices apply across that domain.

## Working with an agent

The page is also where a coding agent is put to work on the project. An agent is a program that
speaks the [Agent Client Protocol](https://agentclientprotocol.com): Claude, Codex,
Antigravity and the others its registry lists, or one of your own.

**Picking up a conversation.** Select a running session in the sidebar to return
to its live turn. To look for a conversation started outside the desktop, select
the same agent, then choose **Resume from agent** below **New session**. Select
a conversation or use **Load more**. Only sessions for this project appear.
The selected agent must support ACP session listing and loading or resuming.
An agent that supports loading can show the earlier text here. A resume-only
agent keeps the context on its side. Either can decline to open a conversation
that another client is using. [How resuming works](turns.md#resuming-a-conversation).

```sh
exojac agent registry claude                           # what the registry has by that word
exojac agent add claude-acp --env ANTHROPIC_API_KEY    # add one, with the key this shell has
exojac agent add mine -- ./my-agent --acp              # or a command of your own
exojac agent                                           # the ones added, the one in use marked, and updates
exojac agent add claude-acp                            # take the release the registry has now
exojac agent local                                     # the models served on this machine
exojac agent local qwen3:8b                            # add an agent that works with one of them
exojac agent signin codex-acp                          # the ways it offers to be signed in
exojac agent signin codex-acp chatgpt                  # sign it in by one of them
```

- **`exojac agent add <name>`** takes the agent the registry lists by that name: it fetches the
  build the registry pins for this machine and checks it against the registry's digest. One the
  registry gives as an npm package is kept as that package, and whichever exojac starts it runs
  it with its own `npx`: it starts the same from an exojac that was installed, moved or built
  since. npm installs the package when the agent is added, so that its first start fetches
  nothing; a package npm cannot install is not added, and the add says what npm said. After
  `--`, the agent is the command given, started as written, with no shell.
- **The page leads with three:** Claude, Codex and Antigravity, on the welcome and in a project
  that has no agent yet. **Set up** fetches the agent, checks it and says who it is signed in as,
  so one you use elsewhere on this machine is ready at once. One that needs an account then
  offers **Sign in**. **More agents** opens Agents, which has the registry's others, with a field
  that finds one by a word. The marks are fetched from the registry, kept in exojac's store, and
  drawn in the page's own colour; nothing in one is run.
- **An agent that is being added says how far it is.** The command says what it is doing
  (`fetching claude-acp`, `installing codex-acp`). The page says it in the agent's row
  (`Fetching Claude: 12.4 of 48.0 MB`, `Installing Codex with npm: 17 fetched`), with a bar for a
  build that is fetched. No other agent can be added until it is done, and the agent is checked
  as soon as it is.
- **An agent added from the registry says when the registry has another release of it.**
  exojac records the release it added (`claude-acp@0.115.1`) and compares it with the one the
  registry lists now. The registry is read again when the copy exojac keeps is a day old: by
  `exojac agent`, and by the page when it opens and every six hours, in a request of its own, so
  nothing else waits for the network. When the two differ, `exojac agent` lists
  ``(update: 0.120.1 is in the registry; `exojac agent add claude-acp` takes it)`` beside the
  agent. The page says **Update to 0.120.1** under the agent's name at the foot of the project
  list, and **Update available** on the welcome. The agent's card in Agents says which release
  the registry has, with **Update to 0.120.1**. Adding the agent again, from the command or by
  that button, takes the release, keeps the agent's variables and checks it, and the command says
  `Updated claude-acp from 0.115.1 to 0.120.1`. Sessions already running keep the release they
  started with. An agent that is a command of your own has no release in the registry, and is
  never offered one.
- **An agent keeps its own sign-in.** One that is signed in by its own command needs nothing more.
  `--env <NAME>=<value>` gives an agent a variable of its environment, such as an API key, and
  `--env <NAME>` takes the value this environment has. The agents and their variables are kept in
  `agents.json` in exojac's configuration directory, which only you can read (on Windows, by
  its access control list), never in the project. **Agents** in the page does the same: it lists the registry, adds from it, and sets
  or forgets a variable, whose value the page is never sent.
- **Open Agents at the foot of the project list to check or change an account.**
  Opening the sheet checks the selected agent. Adding or selecting an agent also checks it.
  The same status appears on the welcome screen, in the sidebar and above an idle conversation.

  | Status | What it means |
  |---|---|
  | **Signed in** | The agent confirmed an account. The card shows its label and the active email or name when provided. |
  | **Sign in required** | The agent says you need to sign in, sometimes only after you send the first message. Choose a sign-in method on its card. |
  | **No sign-in needed** | The agent explicitly says it needs no account. |
  | **Key configured** | A key is saved locally and the agent hasn't verified it. Replace or forget it on the card. |
  | **Account unknown** | The agent hasn't confirmed whether you're signed in. You can check again. |
  | **Ready** | An agent without account reporting or sign-in methods opened a session. This only confirms the connection. |
  | **Connection failed** | The card explains what failed. Fix the issue and select **Retry**. |
  | **Not checked** | Select **Check connection** to ask the agent. |

  **Sign in** may launch the agent's own terminal or open your browser. Follow the instructions
  there. If the agent accepts a key directly, **Use API key** sends it to the agent without
  saving it in exojac. If a sign-in method needs environment variables, the form tells you
  which ones exojac saves locally. The card checks again after sign-in.

  A signed-in agent that supports logout offers **Sign out**. **Switch account** signs out
  first, then lets you choose a sign-in method. Both ask for confirmation because the same
  account may be in use by the agent's CLI or an active session. For agents that manage
  sign-out themselves, use their own app or CLI, then choose **Check connection** under **•••**.

  **•••** also contains **Variables** and **Remove agent**. Removing an agent from exojac
  leaves its account signed in.

  `exojac agent signin <name>` lists methods and their IDs. Use
  `exojac agent signin <name> <way>` to start a terminal or browser flow. For a method that
  takes environment variables, the command tells you which ones to set with `exojac agent add`.

### A model of your own

An agent can work with a model you run yourself, with no account. Start it in
[Ollama](https://ollama.com), [LM Studio](https://lmstudio.ai), vLLM or any server that speaks
OpenAI's Chat Completions API, then choose it under **Use your own model** in Agents, or:

```sh
exojac agent local                                     # what is served on this machine
exojac agent local qwen3:8b                            # try that model, and add the agent `local`
exojac agent use local                                 # work with it
exojac agent local my-model --at http://gpu-host:8000 --key GPU_KEY
```

- **exojac looks at the usual address of each on this machine:** `http://127.0.0.1:11434/v1`
  (Ollama), `http://127.0.0.1:1234/v1` (LM Studio) and `http://127.0.0.1:8000/v1` (vLLM and
  others). `--at` names any other, and an address with no path is taken to be at `/v1`. exojac
  installs no server and downloads no model.
- **A server that asks for a key is given it by name.** `--key GPU_KEY` takes the key from that
  variable, so it is not in your shell's history, and it is sent only to the server `--at` names.
  It is kept with the agent's variables, as `LOCAL_MODEL_KEY`.
- **The model is tried before it is added.** It has to call a tool it is given, because an agent
  does all its work by calling them. Where the server says how much context the model runs with,
  that has to be 32768 tokens or more. Ollama gives a small graphics card 4096: start it with
  `OLLAMA_CONTEXT_LENGTH=65536`, or as much as fits. The first try waits while the server loads
  the model.
- **The agent is OpenCode,** which exojac takes from the registry, given that server and that
  model and no other. Its hosted models are not offered in the session.
- **It asks before it changes a file, runs a command, fetches a page or leaves the project.**
- **It does not read the project's own OpenCode settings** (`opencode.json`, `.opencode/`), which
  could send the work to another provider, allow every command or run a plugin. It reads the
  project's `AGENTS.md`, or its `CLAUDE.md` where there is none. Your own settings of OpenCode, in
  your home directory, still apply.
- **To change the model,** choose another the same way. The server in use is listed with the usual
  ones, wherever it is, and its key is not asked for again. `exojac agent add local` takes a newer
  release of OpenCode and keeps the model.

How well it works is up to the model. A small one that passes the try can still lose its way in a
long task.

### The conversation

The conversation sits beside the picture. Drag the line between them to resize it.
The two buttons beside the logo show and hide the project list and the conversation
independently. Narrowing the window folds the list. On a phone, the conversation opens
below the picture.

- **Agents work in sessions, as many at a time as you begin.** A session is one conversation with
  an agent, which keeps its own context. The pane at the far left lists
  [the open projects](#what-it-opens) and, under the one the page shows, every session it has
  kept, under what each wants of you:

  | Under | Is a session that |
  |---|---|
  | **Needs you** | Waits for your answer: its agent asked before it acts |
  | **Working** | Has a turn running |
  | **Pinned** | An open session you starred on this device |
  | **Open** | Is idle with its agent still held. **Finished** marks a turn you have not seen |
  | **Archived** | The agent has stopped and the conversation is kept |

  Use the search field inside a project to filter sessions by title or agent. The star pins
  a session in that project.

  A row says the session's title and when it last did anything. Under it is what it is doing or
  what it wants of you, and its agent where that is not the one in use. A click shows that conversation beside the pane, opening the session
  again if it was put away. The others go on working. Hover over a row or focus it to rename
  the session, put an idle session away or delete it. A second click on **Delete** removes the
  conversation for good. The agent at the pane's foot opens **Agents**.
  - **A subagent is a row under the session that began it,** indented, and one that a subagent
    began is indented under that one. Each says whether it is working and how it ended. A click
    opens [all it did](#working-with-an-agent) in the session's conversation, and a click on
    the session goes back. The subagents that run are listed under every session. The others of
    a session's latest turn are listed while it works and while you are in it. Those of earlier
    turns are in the conversation.
  - **New session** opens a draft. With an agent added, choose **Explain the architecture** or
    **Review the changes** to add a suggested prompt to your draft. Edit the text before sending.
    The session begins when you send the first message.
  - **When the project list is hidden**, its button shows activity. A session waiting for your
    answer appears above the form. Choose **Show** to go to it.
  - **The agent can use the [store](store.md) across projects.** When an agent supports
    additional directories, exojac includes its store when it opens or resumes a session.
    This lets commands take the store lock and reuse builds in a sandbox that allows writes
    to workspace directories. The agent still controls its permissions. If you set
    `EXOJAC_STORE_DIR`, use a dedicated directory because each session can access the active
    versioned store inside it. Sibling directories stay outside that grant.
  - **The picture shows where the others are.** The box the shown session's agent is in is
    outlined as below; a box another session's agent is working in has a dotted outline.
  - **The sessions share the project's files,** and each agent is told when another is at work.
    So what a turn is said to have changed is what changed in the project while it ran, and
    **Undo** puts back what every session changed since that turn began. It waits until no turn is
    running, and the other sessions and their agents are then told.
- **What is typed at its foot is asked of the agent**, with what the picture is opened on: a layer with
  its modules, a module with its file. A click on a box with Alt or Cmd held adds it too. Each
  is a chip above the text, and its `×` leaves it out. By default Enter sends and Shift+Enter starts a new line.
  Press **Up** in an empty composer or at the start of a draft to recall this session's
  earlier prompts. Keep pressing **Up** for older prompts. **Down** walks forward and
  restores the unsent draft. Editing recalled text makes it the new draft. What you have not
  sent is kept on this device for each session, also when the page is loaded again.
- **`/` at the start offers commands, and `@` files and boxes.** The menu narrows as you type;
  the arrow keys move in it, Enter or Tab takes one, and Escape puts it away. The agent's own
  commands and skills are listed as it gives them, after exojac's: `/model`, `/plan`, `/new` and
  `/agents`. `@` finds a file of the project, whose path is put in the text, or a layer or module
  of the picture, which is added as a chip. A command of the agent's is sent as you typed it,
  without what is selected in the picture.
- **The goal is shown while the agent works towards it.** `/goal` and what is to be reached sets
  one, with Claude and Codex. It stays in a line under the conversation, with how many checks
  found it not met yet. A click on it shows the whole goal and what the last check said, and its
  `×` clears it. Codex can also pause a goal and resume it. When Codex's goal is paused or cleared
  the turn that runs goes on to its end; clearing Claude's ends its turn. When the goal is met the
  line goes and the conversation says so. exojac reads Claude's checks from the record Claude
  keeps of its session on this machine.
- **The model beside Send chooses what the agent works with:** its model, its effort, its
  permissions and any other setting it offers, with how much of your plan is used where the agent
  says. The arrow keys move in a list and between lists, and typing finds a model. The agent is
  connected when you begin to type, or when you open this before that. One that could not start
  is tried again when you send, not as you type.
- **A file dropped on the app's window goes with what is asked:** an image as below, and any
  other file, or an image of more than 8 MB, by its path in the text.
- **An image goes with what is asked:** a screen capture or a picture, pasted into the text,
  dropped on the panel, or chosen with the button beside Send. Each is shown small above the
  text until it is sent, and its `×` leaves it out; a click shows it whole. A turn takes eight, a
  PNG, a JPEG, a GIF or a WebP of 8 MB at most, and an agent that takes no images is not sent
  the turn: the panel says so.
- **What could not be done is a notification,** at the bottom right of the page, as is what the
  Repo view did: a message that was not sent, a file that is no image. It goes by itself, one that
  says why something was refused after 12 seconds, and stays while you point at it. Its `×`
  closes it. What went wrong in a turn stays in the conversation.
- **A turn is what you asked, the work, and the answer.** While it runs, its line says how long
  and what of exojac's the agent is running (**Working for 42s, running tests on 15 of 30
  processors**, **testing in a browser of its own**), the steps are listed under it as they are
  taken, and the last line says what the agent is doing now. When it ends the line says
  **Worked for 1m 12s** and the steps stay listed, with the answer under them. A click on the
  line folds them, and another opens them again. The time of a message and the button that copies it are shown when the pointer is on it.
- **A silence is said.** When the agent has sent nothing for twenty seconds the last line says so
  (**Thinking… nothing new for 41s**). An agent says nothing while it thinks, while it writes a
  long command and while a command it started runs, and that can be minutes. The agent's program
  is running for as long as the line is there: a turn whose agent has stopped ends, and says so.
- **Each step shows what the agent did.** Click a step to see the command, its inputs and
  output, the files it touched or the diff of an edit. Click a file to open it in the code.
  Failed commands stay collapsed until you open them. Their output appears first. The agent can also report
  an exit code or a signal, even when the command printed nothing.
  While steps are being taken the last four are shown. When the agent goes on, they fold into a
  sentence (**Ran 3 commands, changed 2 files, and 4 other actions**), which a click opens.
  The agent's reasoning, where it shares it, is one line that opens the same way.
- **Each subagent has a row, and a conversation of its own.** The row says what it is called, what
  it is doing, how long it has run and how it ended. A click opens all it did in the
  conversation's place: what it was asked, its steps and its report. The arrows at the top go
  to the next one, **Stop** ends it and not the turn, where the agent can do that (Codex cannot), and Escape goes back. A subagent can go on
  after the turn that began it has ended: the conversation then says how many still work, and
  what its agent says when they finish is shown under that turn.
- **An image the agent looks at is shown in the conversation,** under the step that read it: a
  screen capture it took, a picture it opened. A click shows it whole.
- **The conversation stays where you are reading it.** While its end is in view it follows what
  arrives; scrolled back, it stays, and **Latest** returns to the end. Once the message that
  began what you are reading has scrolled off the top, a line there says it, and a click on the
  line goes back to it. A long conversation opens at its end at once: what is far from the part you
  are reading is not on the page, and is drawn as you come near it, so a browser's own search of the
  page finds only what is around you.
- **The picture shows where the agent is.** The box of a file it says it is reading is outlined,
  and a box it has been in stays marked for the turn. **What it changes is seen, not taken on its
  word:** while a turn runs, `exojac code` watches which of the project's files differ from where
  the turn began, and the box of a file that has just changed is outlined strongly, whether the
  agent edited it with its own tools, a shell command or a script. With **Follow** on, the
  picture opens the layer the agent is working in when that is not in view, and from the first
  change of a turn it marks [what has changed](arch.md#what-has-changed---diff) since the turn began, as
  it happens, with the code at the change.
- **You are called back when it is done, or needs you.** While you are in another program, the app's
  icon bounces or flashes when an agent ends its turn, and until you look when it asks something. In a
  browser it is a notification, once you have allowed it. **Settings → Call me back** turns it off.
- **What the agent asks to do waits for an answer.** A request is a card with the command or the
  file, and the answers the agent offers, which are sent back as they are; the panel comes
  forward when one arrives. The permissions chosen beside Send are the agent's own modes of
  asking; exojac adds none and answers nothing by itself. **Stop**, or Escape in an empty
  composer, ends a turn, and answers what is open with a refusal.
- **A message sent while the agent works steers it.** The button says **Steer**, and the agent
  reads the message between two steps of its work. The message names the step it was sent
  during: Claude finishes a command before it reads what you sent, and Codex may not. With
  Claude the message says **Sent** until the agent takes it up. With Codex it enters the
  conversation at once.
- **Or it waits for the next turn.** **Ctrl or ⌘ + Enter** queues a message instead (with
  **Shift** as well, where that is how you send). It says **Queued**, with a `×` that takes it
  back and **Send now**, which gives it to the agent after all. A plan and a slash command always
  wait, and so does every message for an agent that cannot be steered: **Stop and send** then
  stops the turn and asks that message next. What waits is asked as one when the turn ends.
- **Stop does not lose what you sent.** What waited is asked next, and so is what Claude had not
  taken up. Codex does not say whether it read a message, so one that joined a stopped turn says
  so and offers **Use again**.
- **Plan first asks for the change as architecture before any of it is built.** With it on, the
  agent is asked to change only `archwire.jac` and the declarations in the modules' files, with
  no bodies, and to stop. What it proposes is then on the picture as any change is: a new layer
  or module, a new arrow, the names a wire gained or lost. **Build it** starts the turn that
  writes the bodies; **Discard** puts the files back; another message with Plan first on changes
  the plan. Nothing holds an agent to a plan but what is checked afterwards, and the page says
  what it finds: a plan turn that changed other files names them, and a build says whether it
  kept to the wiring the plan proposed or changed it.
- **Every turn is two checkpoints.** As a turn begins and as it ends, the project as it stands
  is kept as a commit under `refs/exojac/turns/`, which no branch holds and which changes
  neither the index nor a branch. The turn's line says what it changed, as it was counted when
  the turn ended (**Changed 2 files +7 −1**); a click marks that on the picture and steps through
  it in the code, and **Undo** puts the files back as they stood
  before the turn. What is put back is kept too, under `refs/exojac/undone/`. An agent cannot be
  made to forget a turn, so after an undo the next turn starts the agent again, in a new session
  of its own, and tells it what was said and what was undone.
- **A page that trips says so.** When something on the page itself goes wrong, a bar says it may be out of date and
  offers **Reload**. The conversations, the turns and the app that runs are kept by `exojac code`, so nothing of them is lost.
- **The conversations are the project's.** Each session is kept in `.jac/arch/`, which git is told
  to ignore. An `exojac code` started again lists them all, shows the one worked in last and goes on from
  it, and a page loaded again shows the session it was on. A session an earlier exojac kept is
  shown too while its events are the ones this exojac reads; one that is not is listed, greyed,
  and can only be deleted.
- **An agent started again goes on with what it knew, where it can.** A session's agent is
  stopped when its `exojac code` stops and when the session is put away, and is started again by
  the next thing asked in it. An agent that can take up a session of its own again, as Claude
  can, is asked for the one it was in, and answers knowing all of it: what it read, what it
  ran, what it decided. One that cannot begins anew and is told what was said, in short, and the
  conversation says so. Opening a session does not count as working in it: the time beside it is
  when something was last said or done.
- **A turn that was running when `exojac code` stopped is gone on with** when it starts again,
  whether it was restarted, it crashed or the machine went down. The turn is shown as interrupted,
  and the agent goes on in a new one, told to look at what it had already done. What you had
  queued is asked after it. In the app this holds for every open project, shown or not; one in a
  distribution of WSL goes on when it is first shown.
  **Continue**, over the message box, leaves it to you where the agent cannot take up its
  conversation, where it was waiting for your answer, and where exojac crashed three times in a
  row. What you stopped yourself (**Stop**, **Stop and close**, closing the project, Ctrl-C in a
  terminal) is not gone on with. **Continue after a restart**, in the Agents dialog, turns it off
  for every project. [The protocol](turns.md#sessions) says it in full.

An agent is given the project's directory, what was asked, one paragraph that says the
project is Jac, that `archwire.jac` is its wiring, and how exojac is run here, and exojac's own
tools ([below](#exojacs-tools-for-an-agent)). In a directory with no `archwire.jac` the paragraph
says so, and names the skill that starts a project (`exojac skills starting-a-project`). What it may do is
what it asks and is allowed, by its own rules: exojac starts it and relays, and runs none of its
tools.

### Search and shortcuts

**Search**, at the top of the page, finds commands, sessions, layers, modules, wired names and
files together, the best match first. `/` opens it too. `Ctrl` below is `Cmd` on macOS.

| Keys | Does |
|---|---|
| `Ctrl+K` | Search |
| `Ctrl+Shift+O` | New session |
| `Ctrl+Shift+]`, `Ctrl+Shift+[` | The next session, the one before |
| `Ctrl+I` | Write to the agent |
| `Ctrl+Shift+M` | Model, effort and permissions |
| `Ctrl+B`, `Ctrl+Alt+B` | Show or hide the sessions, the conversation |
| `Ctrl+J` | Show or hide the terminal |
| `Ctrl+,` | Settings |

## exojac's tools for an agent

`exojac mcp` serves an agent the project over the
[Model Context Protocol](https://modelcontextprotocol.io), on its standard input and output.
`exojac code` hands it to the agent it works with; any other agent or editor that takes an MCP
server is given the command `exojac mcp`, started in the project (or with `--project <directory>`).

Platform operations are opt-in. Start `exojac mcp --platform read` to include [discovery](community.md),
project and release details, publication targets, account data, hosting settings and logs.
Use `exojac mcp --platform write` only with an agent you trust to create local files, share source,
publish apps and change hosting. This grants access for the session. There is no extra approval
dialog for individual platform calls. Keep browser sign-in, sign-out, passwords and environment
variable values in the terminal.

Discover the available schemas with `tools/list`. For example, call `platform_explore` with
`{"query":"game"}`, then `platform_clone` with `{"ref":"river/arena@3f2a91c","directory":"my-game"}`.
Pass `{"workspace":"my-game"}` to `platform_projects_lineage` to trace the clone's origin or
to `platform_publish_targets` to see what you can publish. Check the signed-in developer with
`platform_account` and available storage with `platform_account_usage`. Platform tools return
the same JSON as the [CLI](publish.md#automation) in their text content.
A publish or share requires `agree: true`. Check with the developer before agreeing to terms.
An operation marked with `--yes` in the CLI needs `yes: true`.

| Tool | Answers |
|---|---|
| `architecture` | The picture as `--json` prints it: the layers, or with `focus` a layer opened or a module with everything it takes and gives; with `view` `spaces`, the spaces and the apps |
| `find` | Where a layer, a module or a wired name is: what it is, the module that provides it, its file |
| `changes` | What has changed since a revision (`base`, or where the branch left the main branch): the modules and layers, and each file with its module and its lines |
| `port_preview` | The [port](port.md) plan, unresolved sites and diagnostics for one or more project paths, without writing drafts or replacing the sources |
| `check` | What `exojac check` prints for the project, and the status it ended with. In a project that has [just taken in another game engine](#games-are-made-with-jacgame) it says that too |
| `symbols` | Declarations in a Jac file, with locations, access modifiers, decorators, field types and signatures |
| `docs` | A page or section (`apps/server#who-is-calling`), what defines a word, or the list of pages |

Each call reads the project as it stands.

To preview a translation, call `port_preview` with arguments such as
`{"paths":["shop/mathx.py","web/total.ts"]}`. Each path is a file or directory relative
to the project root. Give at least one path. The tool runs `exojac port --check --json`
and accepts no command-line options.

Read the report in `structuredContent` or as JSON in the text result. Check `status`
first. A `complete` report lists the translations. For a `partial` report, look in
`partial` for each source and its `sites`. Each site records the original code,
why it needs a translation and where it would appear in the draft. Check `refused`
for sources that could not be translated at all. A `failed` report includes the
command's diagnostics in `stderr`. The report also includes `exitCode`. A partial or
failed report is a successful preview. An invalid request or a command that produced
no usable report sets `isError`.

In `exojac code`, the agent also has the following tools for the current session. `look`, `input`,
`observe`, `act` and `wait` need the session on your screen. While the window shows another project
or session, or is covered, minimised or closed, they say so, and the agent goes on without them. A
question from `ask` waits for you.

| Tool | Does |
|---|---|
| `look` | Shows the agent the picture the person sees: `of` `app` (unless it says otherwise) is the running app as it is drawn now, `exojac` the whole window. In a plain browser, which gives no picture of itself, it is the app's largest canvas |
| `input` | Sends a `do` operation to the desktop or, with `of=app`, the running app. Use a mark from the outline, a name or a selector in `on`. The running app also accepts `eval` and `reload`. |
| `observe` | Lists actions, arguments and availability alongside desktop state. Set `read` to `graph`, `outline`, `console` or `errors` to inspect a page. Use `of=app` for the running app and `of=exojac` (the default) for the desktop. Where the app shows its page in a frame that fills its window, as Exojac itself does, `of=app` is the page in that frame. Supply `on` to narrow the outline to one element. |
| `act` | Runs a named `command` with an `args` object. The viewer reports `applied` with its state, `paused` if following has stopped, or an error |
| `wait` | Waits for desktop state in `until`, or for a visible element (`on`) or text (`text`) on the selected page. |
| `ask` | Presents a `question` with up to twelve optional `choices`. You can pick a suggested answer, write your own or skip the question. |
| `app` | Runs the project's apps in the page's [App card](#running-an-app), by `do`: `list` says the apps, what each shows and which is running; `start` runs one (`app`, `args`), waits until it is built and up and says how that went with what it printed; `stop` ends it; `output` is what it has printed; `calls` lists what of it can be called from outside; `call` calls one (`name`, and `given`, its arguments as a JSON object) and gives the status and the answer. `start` refuses a project that has [just taken in another game engine](#games-are-made-with-jacgame) |
| `repo` | Reads [the repository](#the-repository) and its host as the Repo view shows them, with exojac's sign-in, by `ask`: `state`, `log`, `commit`, `diff`, `branches`, and of the host `about`, `found`, `pull`, `pull_files`, `issue`, `workflows`, `workflow_form` (the inputs one started by hand takes), `runs`, `run` and `job_log`, a job's log up to its first error. With `do`, it acts on the host: a pull request opened, edited, made ready, updated, reviewed, commented on or merged, a thread answered or resolved, reviewers asked, an issue opened or edited, a run or a job run again, a run cancelled, a workflow started. `given` holds what either takes, as a JSON object |

Type `>` in [Search](#search-and-shortcuts) to see the actions available in this view. For
example, enter `>architecture.frame`, press Enter and give the box IDs separated
by spaces. **Run action** uses the same arguments and validation as `act`.

Each component in `observe` has an `id`, a `parent`, a role, a name and the actions
it supports. A component keeps its id while mounted. Use `read=graph` with `on` for
a subtree. For example, `act` with `{"command":"set","args":{"of":"app","target":"Your name","text":"Ada"}}`
fills the field as a user would. A button offers `activate`. A control with
`aria-expanded` also offers `open` or `close` according to its current state.
Detached, hidden and disabled targets cannot be activated. Component actions do
not become navigation links in the conversation.

For pointer input use `hover`, `click`, `dblclick` or `drag`. The default button is
`primary`. For example, `{"do":"drag","on":"canvas","button":"middle","modifiers":["Shift"],"to":[40,-20]}`
drags from the center of the canvas 40 pixels right and 20 up. The other button
is `secondary`. Modifiers can include `Shift`, `Control`, `Alt` and `Meta`.
The graph includes interactive objects inside drawings. Use a layer button’s
mark with `activate` to select it in the architecture picture.

For example, ask the agent to take you to the most recently started workflow still running.
It can read `runs` with `status` set to `in_progress`, compare the runs by `run_started_at`,
then call `act` with `{"command":"repo.open_run","args":{"run":123}}` for run 123.
For a closer look at dependencies, it can open a layer with `architecture.open`, read the
boxes with `observe`, and pass their ids to `architecture.frame` in `boxes`.

- **Looking never takes over.** `look`, `observe` and `wait` work whether or not the
  page follows the agent. What acts on a page needs **Follow**, and gives way for five seconds
  after you touch the app yourself. Your input interrupts a drag or key hold.
  Held keys are released on the control that received the press, even if focus moved.
- **You keep control of permissions.** Desktop controls expose their actions even
  when an action needs your confirmation. A session can open the terminal with
  `act` and `{"command":"open","args":{"target":"Toggle terminal"}}`. Sending
  input to a project shell or changing the repository through the desktop asks
  for confirmation. The server checks the session’s live request before a write.
  Local changes that require exclusive access stay blocked while another session
  works. Answering questions, accepting
  permissions, changing Follow and supplying credentials remain yours. The
  outline hides password and one-time code values. Only the running app accepts
  JavaScript evaluation.
- **Answering a question goes back to following,** since you are with the agent again.
- **Questions are separate from permission requests.** Click a suggested
  answer to send it, or press its number while the message box is empty. To answer in your
  own words, write in the text box and click **Send answer**. **Skip** sends no text. exojac
  tells the agent that asking needs no permission. Ending the turn
  closes outstanding questions, which otherwise expire after fifteen minutes.
- **The page goes where the agent shows,** and the conversation has a line for it (**Showed
  logic.calc module**), which a click follows again later.
- **It follows until you look elsewhere.** Once you move the picture yourself while a turn runs,
  the page stays where you put it, and a line above the form says where the agent is (**The agent
  is showing … Go there**): a click goes there and follows again. The next turn follows afresh.
  **Follow**, switched off, keeps the picture where you put it altogether; what the agent shows is
  still offered in that line.
- **The card opens on the app the agent starts,** as it does when you start one, and the
  conversation has a line for it (**Showed the app web**). It is the same app the card runs: you
  see what the agent sees, type into its terminal, and stop it yourself. An agent calls an app as
  a caller from outside who is not signed in, so what needs a signed-in caller answers it as it
  would answer anyone.
- **What `repo` does on the host, you allow first.** A read is answered at once. An act is shown
  in the conversation as a request, with what it is (**Comment on #7, in acme/widgets**) and the
  words it would send, and waits for **Allow** or **Refuse**: nothing is sent to the host before
  you allow it, and the agent is told which you chose, and what the host answered. A turn stopped
  while it waits withdraws it, and one not answered in fifteen minutes is withdrawn too. The tool
  changes nothing of the repository here, and neither signs in nor publishes: an agent commits and
  pushes with its own tools, under its own rules.
- **The tools are their session's alone.** `exojac code` gives each session's agent a key of its
  own. The page accepts only the commands its viewers offer. The key is scoped to the session and
  an agent cannot answer what it asked you, or reach another session, by it. `exojac mcp` started
  by anything else has no such tools.

## The project over time

A project in a git repository has a history: where the branch left the main branch (or the first
commit, where there is nothing since), each commit since, each turn of an agent after the commit
it was made on, what was changed by hand between two turns, what the project held when a turn
began while another session's was running, and the project as it stands when that is not
committed. The turns of sessions that worked at the same time are in the order they were made,
each named with its session. Once there is more than one step it is a slider along the foot of
the picture and, when asked for, a list on the picture.

- **The button at the left of the slider shows the history as a list,** a card over the
  picture's lower left, and puts it away again, as the `×` at the list's head does. The list is
  the history from its newest step down: what is not yet committed first, then each commit with
  the start of its hash and how long ago it was made, an agent's turns in the accent color, and
  where the branch began. Click a step to review its changes in the picture.
  The list stays open as you explore. Click the selected step again to leave the history.

- **The slider, and the arrows beside it, go to a step.** Each step is a dot on the slider, an
  agent's turns in the accent color. The picture is then the project's architecture as it stood
  there, marked with what that step changed from the one before, and the code is that step's,
  with its changes. The picture moves from one step to the next as it does between any two
  pictures, so sliding shows the project take shape.
- **Back to now** leaves the history.

## Running an app

**App**, at the upper right of the picture, opens a card there. In a project whose archwire
declares no [app](../apps/building.md) the card says so, with a declaration to start from. In any
other it lists each app with what it shows:

| An app that | Shows | As |
|---|---|---|
| serves a browser space | **Page**, one for each | The page, in a frame |
| runs a browser space (a desktop app), or a program that opens windows with [`webwindow`](../library/webwindow.md) | **Window** | Each window the program opens, drawn in the card with its title, its menus and its page ([below](#a-programs-windows)) |
| runs a space with an `entry` | **Program** | A terminal for input and output. Programs that connect a native viewport also open the **Viewport** tab. |
| runs a native, node or cpython space with no `entry`, or serves a wasm space | **Calls** | Every function and walker a caller may call, each with a form |
| runs a hermes space (a phone app) | **Phone** | The app as a page, at a phone's size, where its bundler serves it to a browser too ([below](#a-phone-app)) |

**A game made with JacGame** is listed as **Game**, *in the browser* or *in its own window*. An app is
one when the `entry` it starts at draws the game, so a website with a game on one of its pages is
still a **Page**. When several apps play one game, each carries the project's name. Rest on a row for
the command that starts its app.

**Run** starts `exojac dev <app>` on a terminal of its own. By default a native web server
asks the operating system for a port when it starts. The preview uses the address the server
bound, including after a rebuild. Use `--app-listen` to select a fixed port. The card follows the app.

- **Its state is beside its name:** building, starting, running, the build failed, how the
  program ended. A line runs under the card's head while it builds.
- **Output is that terminal.** It shows the build's steps as they are made, its diagnostics in
  their colors, and what the program prints. It is shown until the app answers; the card then
  goes to the app's page. A click on a tab keeps the card on it.
- **An edit is built as you make it,** or as an agent does. A page is loaded again when its app
  starts again. A build that fails says so, marks Output, and leaves the last build running.
- **Stop** ends it, and the arrow beside it stops it, builds it and starts it again.
- **Publish app** releases an app of the project ([Publishing](publish.md)). While a release is
  under way the button says so, and then opens the release or the error that stopped it. In a
  narrow card with an app running it is an icon, an arrow out of a tray.
- **The app rests while an agent tests in a browser of its own,** so that one copy of it draws and
  not two. The card says so, the page or game stops drawing and playing sound, and it goes on
  from where it was when that browser closes, which is at the end of the turn at the latest.
  **Show it** goes on at once. So does the agent looking at the app in the card or using it there.
  The app does not rest while you have the keyboard in it or work in Studio. What it serves is
  answered all the while.
- **The card is put away with its ×,** and what is running goes on: **App** then carries its
  name and its state. The arrows at the card's head give it the whole of the page beside the
  conversation, as the documentation has it, and give the picture its place back; in its
  corner, its left edge drags to size it.

**A program's terminal** is a terminal: colors, a cursor, a program that draws its own screen,
and the keys it reads. The field above it is the program's arguments, and **Run again** starts it
with them. Ctrl-C is what it is on any terminal `exojac dev` runs on: it ends `exojac dev`.

### A program's windows

A program the card runs opens no window on the desktop. The card is told each window the
program would open and draws it, so a desktop app is worked on where its code is, and one that
runs on another machine ([hosted](#hosted-for-someone-elses-browser)) is shown at all. It is the
same program, with nothing built for the card: a desktop app's `show()`, a program of your own
that uses [`webwindow`](../library/webwindow.md#shown-by-a-tool), Exojac itself
(`desktop .` as the arguments of the app `exojac`, in exojac's own repository, which opens the
repository in the build of it that is running and starts again as each edit is built).

- **A window is its title bar, its menu bar and its page.** The buttons at the title's right
  minimize it, make it as large as the card, and ask it to close, as the desktop's do: a window
  that asks before it closes asks here. The title is the page's where the program says so.
- **A menu's item does what it does in the program's own window:** the program hears it, its
  page is told it, or it is a role (undo, copy, zoom, full screen, close, quit). An item's key
  works while the page has the keyboard. An item that is checked or off is drawn so.
- **The page is in a frame,** as large as the window's size and made smaller where the card is:
  the size, and the scale it is drawn at, are above it. The arrow beside them loads the page
  again, and the link opens it in a browser.
- **With more than one window** a strip above them lists each by its title, and a click brings
  one forward. A window that is minimized stays in the strip.
- **A folder the program asks for** (`choose_directory`) is asked for in a dialog of the card,
  as a path on the machine `exojac code` runs on. Cancel answers that none was chosen.
- **Someone who [watches](#one-who-drives-and-those-who-watch)** sees the windows and chooses
  nothing from their menus.

What a window of the desktop has and one drawn in the card has not:

| | In the card |
|---|---|
| Files and folders dropped on the window | Are the browser's, and the program hears no drop |
| What the system asks the program to open, and what it opened lately | Nothing is asked, and no one is told |
| Where a window was (its `name`) | Not kept: the card places and sizes it |
| The web view's own storage | The browser's, for the page's origin |
| A page that is not an exojac page | Is shown, and hears nothing of the window: no `tell`, no key of a menu's item, no edit role. The window says so |
| A page whose server lets no other origin frame it | A link, which opens it in a browser |

### A phone app

A phone app is drawn in the card as a page, in a frame of a phone's size, where its bundler's
dev server serves it to a browser as well as to a phone. Expo's does, once the space's npm tree
has `react-dom` and `react-native-web` ([UI bindings](../apps/ui-bindings.md#expo)); without
them **Phone** names the packages it lacks. An edit shows there as Metro's fast refresh gives it.

- **The sizes above the frame** are a phone's, a small phone's and a tablet's, and the button
  beside them turns the frame on its side. The arrow loads the page again.
- **It is the app's web form,** not a phone: `Platform.OS` is `web`, a component is drawn by
  `react-native-web`, and a module that is native code alone (the camera, the sensors) has
  nothing behind it. A space the app calls answers a page as it answers any other origin
  ([Building apps](../apps/building.md)).
- **A phone or an emulator** loads the app from the same dev server, at the address Output
  shows, as it does under `exojac dev`.

**Calls** lists what the build says of the app ([Building apps](../apps/building.md#what-of-an-app-can-be-called)):

- **Each call says who may call it:** open (`:pub`), signed in (`:prot`), the project's own
  (untagged, which another space of the project calls), or in the page (a wasm space's).
- **A click opens its form:** a field for each parameter, by its type. A number, a text, a
  switch for a `bool`, a list for an enum; anything else is JSON, begun with the type's shape. A
  parameter with a default is left out when its field is left empty.
- **Call sends it** and shows the status, the time and the answer. A call that needs a signed-in
  caller is sent with the session token written at the head of the list, and one of the
  project's own with the deployment's key, which `exojac code` gives the app it runs.
- **A wasm space's function runs in the page of `exojac code`,** loaded as a page of the app loads it. It
  takes and gives numbers.
- **The address beside a call is where it is declared:** a click shows the code.
- **OpenAPI** is the calls over HTTP as an OpenAPI 3.1 document.

On Windows the terminal is a pseudo-console of the card's size, which Windows draws: the program sees a terminal there as it does on a pty elsewhere, and reads what is typed. Ending it closes the console, which ends every process on it.

## Hosted: for someone else's browser

`exojac code` can be run where someone else works: in a machine a hosting service gives a project,
with its page served by that service at an origin of the service's own. The server then answers
only a caller the host vouches for, and its own page is told of no server:

```sh
exojac code --listen 0.0.0.0:8090 --secret /run/workspace/secret --workspace shop-1 \
    --origin https://code.example --address https://shop-1.workspaces.example
```

```text
shop is served at https://shop-1.workspaces.example/ for workspace shop-1
It listens at 0.0.0.0:8090.
```

| Option | Says |
|---|---|
| `--secret <file>` | The file that holds the workspace's secret, at least 32 bytes (the space around them aside). The server makes no key, and its `where.json` is not found: it answers a caller with a token signed with this secret, and nothing else. The file is read again whenever it changes, so the secret is replaced while the server runs; while it cannot be read, or is shorter, every token is refused, and one line on the standard error says so |
| `--workspace <name>` | The workspace a token must name |
| `--origin <origin>` | An origin whose page may ask the server, as `https://code.example`: a scheme and a host, with a port where it has one. Once for each. A browser lets a page of no other origin read an answer |
| `--address <address>` | The address the server is reached at, behind a gateway: what it prints |
| `--app-listen <address \| port>` | Where the app the page runs (`exojac dev`) listens, in place of a free port of `127.0.0.1` |
| `--app-address <address>` | The address that app is reached at, which the page frames |

`--origin` and `--workspace` need `--secret`, and so do `--app-address` and an `--app-listen` of
an address that is not the machine's own (`127.0.0.1`) or all of them (`0.0.0.0`): the page
`exojac code` serves itself frames the app at `127.0.0.1`, and a host's page says where it frames
it. With none of them, `exojac code` is as above: it serves its own page, to its own key.

### The page apart from its server

The page is a space of exojac's own app, which exojac carries as every app carries its pages, and
a host serves its files at any path it likes: `index.html` at an address that ends in `/`, and
the rest under `page/` beside it. Every address in the page is relative to where it was loaded from, so a host
serves one page for each release of exojac it holds, each at its own path
(`https://code.example/r/0.5.8/`), and each speaks to a server of its release, since a page and its
server speak one version of the [turns protocol](turns.md).

A host gets a release's page from that release: `exojac code --page <directory>` writes the files
it carries into the directory as a host serves them, `index.html` and `page/` beside it, and
exits, opening no project and serving nothing:

```sh
exojac code --page /srv/code/r/0.5.8
```

```text
exojac code's page is written in /srv/code/r/0.5.8
```

`--page` is refused with `--listen`, `--secret`, `--address` and `--record`.

| A host serves | With |
|---|---|
| `index.html` | `Content-Type: text/html; charset=utf-8`, and the content policy below |
| `page/**/*.mjs`, `page/**/*.js` | `Content-Type: text/javascript; charset=utf-8` |
| `page/**/*.css` | `Content-Type: text/css; charset=utf-8` |
| `page/**/*.map`, `page/static/code.files.json` | `Content-Type: application/json` |
| `page/static/code.files/**/*.woff2` | `Content-Type: font/woff2`: the page's fonts, IBM Plex Sans and IBM Plex Mono, with their licence beside them |
| `page/static/code.files/**/mark.svg` | `Content-Type: image/svg+xml`: exojac's mark |
| `where.json` | `Content-Type: application/json` and `Cache-Control: no-store`, made for each visit |

`exojac code` serving its own page sends it with this content policy, and the policy holds for a
host too:

```text
default-src 'self'; script-src 'self' 'wasm-unsafe-eval'; style-src 'self' 'unsafe-inline';
img-src 'self' data: blob: https://avatars.githubusercontent.com; media-src 'self' data:;
connect-src 'self' http://127.0.0.1:*/__exojac/desktop/switch http://127.0.0.1:*/__jac/app/ready http://localhost:*/__jac/app/ready;
frame-src http://127.0.0.1:* http://localhost:*; object-src 'none'; base-uri 'none';
frame-ancestors 'self' http://127.0.0.1:*
```

`img-src` names where github.com keeps the pictures of its accounts, which
[the repository](#the-repository) shows beside their names; an account of another host is shown by
its name alone.

The page checks that the browser can reach a local app before loading its preview.
It sends a credential-free `HEAD` to `/__jac/app/ready` on the app's port, which
answers with an empty 204. This matters when the browser and the app run on
opposite sides of a port forward.

`frame-src` is where the app the page runs is (`--app-address`'s origin, where one is given). A host
adds its server's origin to `connect-src`, so that the page may ask it, and the app's origin to
`frame-src`, so that the App card may frame it: `connect-src 'self'
https://shop-1.workspaces.example; frame-src https://app.shop-1.workspaces.example`. A recording's
files at another origin are added to `connect-src` too.

`frame-ancestors` is who may frame the page: a page of its own origin, and one at 127.0.0.1, which
is where the App card of another `exojac code` is when the app it runs is Exojac, whose window shows
this page. The page asks its server nothing without the key its address carries, so a page that
frames it has that key already. A host names the origins that may frame the page it serves.

As it loads, the page asks for `where.json` beside itself (relative to its own address), never
cached, and asks the server that names:

```json
{"server": "https://shop-1.workspaces.example", "token": "eyJ3b3Jr...", "expires": 1767225600}
```

| Field | Says |
|---|---|
| `server` | The server's address. Everything the page asks (the protocol, the picture, the code, the language server's relay, the app's card) goes there, as [calls](#what-the-page-asks) |
| `token` | The token the page sends with each request, as the `Authorization` header's bearer: never in an address |
| `expires` | When the token expires, in seconds since 1970. Halfway there, or a minute before if that is sooner, and whenever the server refuses it, the page asks for `where.json` again and goes on with what it then says, without loading again. With `recorded`, when to ask again |
| `recorded` | In place of `server`: where [a recording](#a-recording-a-project-with-no-server)'s files are |
| `apps` | With `recorded`: an address for each app, by its name, whose page the App card frames |
| `notice` | A line the page shows at its top, as it is: who drives, say |
| `until` | A time, in seconds since 1970, the page counts down to beside the notice |
| `queue` | How many wait, which the page shows as `3 waiting` |
| `project` | What the host calls the project, which the page shows as its name in place of the name of the directory the server runs in |
| `site` | The domain the host serves its pages under (`exojac.dev`), for which the page keeps [its theme](#dark-and-light): a choice made on one of the host's names holds on all of them |
| `agents` | What its host says of the workspace's agents, which the Agents panel shows in place of adding one: `host` (true), `platform` (whether the host offers an agent of its own), `own` (whether a key of the account's own is given), the allowance of the host's agent (`dollars`, `used`, `left`) and the `console` where a key is given |

**What `where.json` says next takes effect in the open page.** A token of another role makes a
watcher the one who drives, with the controls, or the one who drove a watcher, without them, and
the session shown stays shown. A recording in place of a server, or a server in place of a
recording, moves the page from one to the other: it draws the picture again and reads the
session it shows from its start. A host makes the change take effect at once by replacing the
workspace's secret: every token made with the old one is refused, and each page asks for
`where.json` again. The page shows `notice`, `until`, `queue` and `project` and nothing more, and
does nothing because of them.

`exojac code` serving its own page answers `where.json` itself, with no server named: the page's
own.

The server answers a page of an origin `--origin` names with CORS that names that origin, as
every app's server does for the origins it is given ([Serving a space](../apps/server.md)): each
answer has `Access-Control-Allow-Origin` with it and `Vary: Origin`, and a preflight (`OPTIONS`)
is answered 204, allowing the headers `Authorization` and `Content-Type` for 7200 seconds. It
never answers `*`, and never with a cookie.

### What the page asks

The page's server is the server of exojac's own app, and what the page asks of it are calls of
functions, as any app's page calls its server ([Crossings](../apps/crossings.md)):

```text
POST <server>/__jac/call/exojac/exojac.tools.answers/<function>
Authorization: Bearer <the key, or a token>
Content-Type: application/json

{"args": {"focus": "layer:core", "view": "layers"}}
```

```json
{"ok": true, "data": "{\"project\": \"shop\", \"stamp\": 4, ...}"}
```

An answer is JSON text in `data`, to be read again as JSON, but for `stamp`, which is a number.
A caller with no key or token, or one that is refused what it asks, is answered 401:
`{"ok": false, "kind": "rejected", "detail": "..."}`.

| Function | Asks for |
|---|---|
| `picture(focus, view, profile, diff, base, at)` | The picture with layer summaries, contents, project name and stamp |
| `source(file, line, diff, base, at)` | A file's lines |
| `find(q)` | What a word names |
| `stamp(client)` | The picture version, updated when project files, the Git branch or HEAD change. Reading history leaves it unchanged. |
| `docs_nav()`, `docs_page(page)`, `docs_find(q)` | [The docs](#the-docs): their map, a page, a search |
| `turns(said, reads)` | One message of the [turns protocol](turns.md), as text: with `reads` true a method that changes nothing, which one who watches may ask; without it, any |
| `lsp_taken(client)`, `lsp_send(client, said)` | The language server's messages for a client of it, and one sent to it |
| `app_state(since)`, `app_calls()`, `app_openapi()`, `app_told(said)` | The running app: its state and output, what of it can be called, and what its card does |
| `terminal_told(said)` | The local [project terminals](#project-terminals). A driver can list, start and stop shells, send input, resize a terminal and read its output by offset |
| `signin_told(said)` | An agent's own sign-in, on a terminal |
| `repo(said)`, `repo_told(said)` | [The repository](#the-repository): what `said` asks to read of it or of its host (`ask`), which a watcher may ask except for `files`; and what it is told to do (`do`): a change to the repository, a sign-in to its host or a sign-out, a repository published, an act on the host |
| `projects()`, `projects_told(said)` | The projects this machine has opened, each with whether it is `open`, whether an `exojac code` serves it and, of an open one that is served, what that one is doing (`busy`: how many sessions are `working`, how many `asks` wait for an answer, whether its `app` runs, how many `terminals` are running, and its `sessions`, each as [`sessions/list`](turns.md#sessions) gives it); with the repository that is being cloned and how far it is (`cloning`). And one opened (`open`, on a `session` where one is named), closed (`shut`), made (`create`) or cloned (`clone`, with the address it is cloned `from` and the directory it is cloned `in`). `leave` is what a server tells the one that serves a project that was closed: one started for a page ends, and any other goes on |
| `doing()` | What this server's own sessions, app and terminals are doing, as `busy` above gives it, with the `sessions`. It is answered without waiting for the project to be read, so that another project's page always hears it |
| `tended()` | Reads what the agents at work have said and goes on with their sessions. The server asks it of itself, one at a time, while a session is at work, so that it answers others meanwhile |
| `window_told(said)` | What a page in [a window of the app's](#what-the-app-keeps) asks of its window, which the server asks the app: what it `shows` (its view, its theme, its project and whether it is in `front`; the answer `goes` where the window was told to go), that it `close`, that the app `restart`, from the welcome that the app `choose` a folder to open, that it `pick` a directory for a field, or that it `reveal` a path in this project in the file manager |

A server that shows [the welcome](#the-welcome-no-project) answers `docs_nav`, `docs_page`,
`docs_find`, `turns`, `signin_told`, `projects`, `projects_told` and `window_told`, and refuses
the rest.

Beside them the server answers `GET /activity` to [its host](#one-who-drives-and-those-who-watch),
and on this machine to its key, by which the app asks it before a window closes,
`GET /where.json` to its own page, and `GET /app/modules/<name>.wasm?key=<key>`, a module of the
running app that its card calls in the page.

### Who may ask: a token

The host makes a token for one workspace and one role, for minutes, with the workspace's secret:

```text
token   = base64url(payload) "." base64url(HMAC-SHA256(secret, base64url(payload)))
payload = {"workspace": "shop-1", "role": "watch", "expires": 1767225600}
```

base64url is unpadded, and the signature is of the first part as it is written. The server
refuses a token whose signature is not the one the secret makes (compared in constant time),
that names another workspace or a role other than `drive`, `watch` and `host`, that has expired, or that
expires more than an hour on. It writes neither a token nor the secret anywhere. A secret is a
workspace's alone: one that could make tokens for two workspaces would let a caller of one ask the
other.

### One who drives and those who watch

A token's role is what its holder may do:

- **One who drives** may do everything the page offers, as the person who ran `exojac code` may.
- **One who watches** reads everything the page shows, as it happens: the picture, the code, each
  session and its events, the history, the repository with what its host holds, and the app's card
  with its state, its output and its page. It changes nothing: the server refuses it a prompt, an answer to an agent, an undo, an agent
  added or a variable set (the [turns protocol](turns.md#methods) declares which methods a watcher
  may call), the repository or its host changed, a sign-in to the host, the app started, stopped,
  typed to or called, and the language server asked anything but what reads.
- **The page shows which it is.** Watching, it says **Watching** at the top left, and has no form
  to ask with, no Stop, no Undo, no Agents and no Run: nothing it would be refused.
- **A hosted workspace's agents are its host's.** Its host writes them where `exojac code` reads
  its agents ([Working with an agent](#working-with-an-agent)); the one who drives chooses which of
  them a new session uses, and the server refuses everyone adding an agent, removing one, setting a
  variable of one and reading the registry. The Agents panel shows what `where.json` says of them
  (`agents`) and where a key of one's own is given.
- **The host itself** holds a token of the role `host`, which a page never has. It asks for one
  thing, `GET /activity`, and is refused everything a page asks; a page's token is refused
  `/activity` (403). The answer says whether anybody is there and whether anything is working, so that
  the host puts a workspace to sleep only when neither is so:

  ```json
  {"asked": 1767225000, "working": 0, "app": false}
  ```

  `asked` is when a page last asked anything, of any role, in seconds since 1970 (0 when none has);
  a host's own asking is not counted. `working` is how many turns run, in any session, and `app`
  whether an app the App card started is running.

Many watch at once at little cost. The page asks what it reads of a session with `turns` and
`reads` true, which changes nothing, and a session's events by runs of 64
([turns](turns.md#sessions)), so that whatever stands in front of the server may keep answers:
a whole run's (`result.whole` is true) never changes, and the server keeps each it has given. A
host that gives everyone who watches one token, and answers their reads itself, keeps a whole
run for good and any other read for a second.

### Behind a gateway

- **It is told its address.** `--address` is what it prints. `--listen 0.0.0.0:<port>` listens
  on every interface of the machine.
- **Nothing streams.** The page asks, every second or less, for what has changed: a session's
  state and its events, the picture's stamp, the language server's answers, the app's output. A
  gateway passes plain requests, and needs nothing for a stream, a WebSocket or an upgrade.
- **A request takes up to a minute:** a call of the app's waits for the app for 60 seconds at most,
  and the first answer of the language server waits for it to start. A gateway in front allows a
  minute. Each request is answered in a thread of its own, so a long one keeps no other waiting.
- **The app the page runs** listens where `--app-listen` says, and the page frames it at
  `--app-address`: a gateway gives it an address of its own, apart from the server's.

## A recording: a project with no server

Recordings include session logs and images. To let visitors explore the architecture and
committed source of a public project, [share a project](community.md#explore-a-shared-project).
Sharing generates the diagrams separately and does not upload a Desktop session recording.

`exojac code --record <directory>` writes what the page shows of the project into a directory, as
files that the page reads with no server behind them:

```sh
exojac code --record shop-recording
exojac code --record shop-recording --at v1.2   # the project as it stood at that revision
```

```text
shop is recorded in shop-recording: 214 answers
```

| What is recorded | |
|---|---|
| The picture | At every layer and every module, of the layers and of the spaces with each profile, each with and without [what has changed](arch.md#what-has-changed---diff) |
| The code | Each module's file and `archwire.jac`, and each file that has changed, with and without its changes |
| The history | Each step, with its picture and the code it changed |
| The sessions | Each session the project keeps: its state, its whole log, and the images its turns hold |

Each is the answer the server would give, a file of its own under `answers/`, and `record.json`
maps what the page asks, written as an address (`/picture?focus=layer:core&view=layers`), to its
file. A page told `{"recorded": "<where the files
are>"}` by `where.json` reads them and says **Recorded**: it changes nothing and asks no language
server, and a name in the code says nothing when rested on. It has no Docs. Its App card frames the address
`where.json` gives the app by its name in `apps`; an app's page as files is made by its own build
(a wasm space's). What the recording does not hold (a layer opened at an earlier step, a name looked
up with Find) is not shown.
