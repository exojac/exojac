---
description: Find and fork shared Jac projects, install and follow apps, review and discuss them, answer feedback, and keep a game's saves and scores.
keywords: exojac explore, exojac clone, lineage, share, projects, exojac apps, download, follow an app, app library, app review, discussion, feedback, bug report, leaderboard, cloud save, score, fork, Git
---
# Sharing and discovery

A project on exojac.dev is source with Git history. An app on exojac.app is something people
can play, open, install or download. You can [publish](publish.md) without sharing your source.
Both keep one address. Sharing or publishing again replaces what is there, and a dated note says
what changed.

## Save a repository

Run `exojac login`, then open a project with a committed `jac.toml` at the Git root.
In Desktop, choose **Repo → Project → Save to Exojac**. To work in the terminal, use
the repository commands from that folder.

```sh
exojac repo connect exojac --as arena
exojac repo
exojac repo push
exojac repo pull
exojac repo list
exojac repo clone arena ../arena-copy --branch main
```

**Developer account** in Desktop also lists your repositories and lets you clone a
branch to a new folder. Each Exojac branch stores a complete Git history up to 64 MiB.
Only committed changes sync. Pull fast-forwards your local branch. If the histories
diverge, review and merge the fetched `exojac/<branch>` before pushing again.

To keep the repository on GitHub, connect your GitHub remote in Repo, check the destination
and run `exojac repo connect github`. The branch is pushed to that remote with your own Git
access. Its visibility follows GitHub's settings. Exojac records the project ID, remote
and synced revision. To move an already connected project, sync its single stored branch
first, then use `--move` with the new provider. Moving to GitHub replaces the stored
Exojac branch. Moving away from GitHub leaves your GitHub repository in place.

A separate **Share** action shares your current commit with its Git history. What you shared
stays as it is when you push new work or change storage providers, until you share again.

## Explore a shared project

Open a public project and scroll to **Explore code**. You can read it without signing in.
From a published app, **Make your own** opens the project it was built from, at that commit, when
the creator has shared it.

- Choose **Layers** to open a layer or module. Select a wire to see what connects the modules.
- Choose **Spaces** to trace an app to the spaces it uses, then pick a module to read its code.
- Choose a commit beside **Explore code** to read the project as it was shared earlier. Its diagrams
  are kept for the newest shared commit, and an earlier one shows its files.
- Use **Files** to browse the tree. Press `/` to search for a file, module or declared symbol.
  Move through results with the arrow keys and press Enter to open one.
  The menu above the code switches between a module's declaration and implementation.
- Drag the diagram to pan. **Expand** gives the reader the whole window. Press Escape to
  close an open panel or leave the expanded view.
- **Compare** lists file changes since the commit shared before and highlights affected
  parts of the current diagram. Select a changed file to read its current contents.

Use **Code only** to read long lines, then **Show diagram** to return to the split view.
Select a line number or focus the code and use the up and down arrows to select a line.
Choose **Copy link** to share that place at that commit.
**Open in Exojac** opens a local copy at the selected line after you choose a folder.

When you share a project, Exojac builds its diagrams locally from the committed project.
The public reader uses those diagrams and reads the committed files. It does not need a
running workspace or a session recording. Review the files and Git history before sharing.
A project shared without diagrams still has **Files**. Share it again with an `archwire.jac` to
include its architecture.

## Start with a project

Choose **Open in Exojac** on a project page to review it and choose a local
folder. If your browser has no registered Exojac handler, open **Clone options, history
and license** and choose **Copy project ID**. Paste it in **Explore projects** in Desktop.

You can browse public projects and clone one without signing in. Substitute a creator and
listing name from the search results.

```sh
exojac explore "multiplayer"
exojac explore --creator river --order forks
exojac projects info river/arena
exojac projects source river/arena
exojac projects source river/arena@3f2a91c jac.toml
exojac clone river/arena my-game
cd my-game
exojac projects lineage
```

A reference is a listing ID or an exact `creator/name`. To name a commit a project was shared at,
add it, as in `river/arena@3f2a91c`. Without one, it is the newest. For a link-only listing, use the ID. Project and app names are
separate. A creator can use the same name for a project and an app.

Clone checks the commit against the listing and keeps its Git URL as `origin`. Desktop keeps this source URL when you connect GitHub, naming the new remote
`github` and pushing your branch there. Exojac also records the source commit in the
local repository so that a private clone retains attribution.
Review downloaded code before building or running it.

## Share your work

In Desktop, choose **Repo → Project → Share project**. [Your agent can fill in the
form](publish.md#fill-the-form-with-your-agent). Sharing runs in the background, so you can
close the form while it does. The next share updates the same listing.
Use a different listing slug to start a separate project, or to share a private project with
others: a listing stays private or open as it was first shared. Set your public name in
the developer dashboard. **Manage** lets you list what you shared publicly or make it unlisted.
An unlisted listing remains available to anyone with the link.

[Sign in](publish.md#signing-in), review your Git history for private data, and choose a license
that permits your use. Only committed work on the current branch is shared. The platform
records the project and commit you forked, and verifies that the commit is in your history.

```sh
exojac git status
exojac share --as my-game --license MIT
exojac share --as my-game --license MIT --agree
exojac projects
```

The first share command stops with the terms link. Use `--agree` after reviewing it.
Use the same name to share an update, and say what changed with `--notes`. The listing keeps the title,
description, tags, cover and license you don't mention. Your history must hold
the commit you shared before, so a project keeps every commit people forked. Use `--offer` on a public fork to tell the original
creator about it. Incoming offers appear in `exojac projects`.

Use `--private` to keep the project in your account or `--unlisted` to let anyone with the ID
access it. Download the latest Git bundle you own with
`exojac projects download me/my-game --output my-game.bundle`. To take a project out of
circulation, use `exojac projects withdraw me/my-game --yes`. Withdrawal affects the whole
listing. Anyone who already cloned it keeps their copy.

## Find and install an app

```sh
exojac apps
exojac apps search "puzzle" --access free --format game
exojac apps info river/arena
exojac apps open river/arena
exojac apps download river/arena --format desktop --platform linux-x86_64
```

An app's page shows what the app is. A browser app runs in the page. A desktop app has a download for
your system and a menu of the others. A command-line tool has a command that installs it:

```sh
curl -fsSL https://exojac.app/get/river/tidy | sh
```

On Windows, the page shows the PowerShell command. The script picks the file for your system, checks
its SHA-256 and puts the command in `~/.local/bin`, or in `%LOCALAPPDATA%\Programs\bin` on Windows.
`BIN_DIR` names another folder. Run it again to update. The script is short, and **Read the script**
on the page opens it.

`exojac apps info` lists the downloads, the address of any published API schema, and what each update
changed. If several files match a download, specify `--file` with a name from the listing. Downloads
check the file size and SHA-256 before creating the destination. Use `--output` to choose another
filename. Downloading a file leaves it for you to inspect and install.

Use `exojac apps mine` for your own apps and `exojac apps withdraw me/my-game --yes`
to withdraw one. To send a problem to the platform operator, use
`exojac apps report river/arena "Describe the issue"` or `exojac projects report` with the
same arguments.

## Follow what you like

One account works on exojac.dev and exojac.app. Browsing, playing and downloading need none. You are
asked to sign in when you follow, review or post.

**Follow** a project or an app to hear about its updates. **Library** holds what you follow and the
apps you used while signed in, with what changed since you last looked. It also tells you when
somebody answers you, and when a problem you reported is fixed.

```sh
exojac apps follow river/arena
exojac projects follow river/arena
exojac library
```

## Review and discuss

- **Reviews** say whether you recommend an app, and why. You can write one after using the app for a
  minute, or after downloading it. You can edit or remove yours. The creator can answer a review and
  can't remove it. One written before the last update says so.
- **Discussions** are on every listing: a question, a bug or an idea. The creator can pin one, close
  it to replies, take a post down, or close discussions for the listing. The writer of a post that
  is taken down is told, with the reason.
- **What's new** has the note of every update.
- **Remixes**, or **Made from this** on a project, lists the public work that started from this source.

**Report** under a post, or **Report this listing**, sends it to the platform's operator.

## Fix what people report

Bugs and ideas from your listings' discussions are in **Feedback** in Desktop, and on your dashboard.
Open one there and choose **Fix with the agent** to start a prompt with the report in it. When you
publish or share the update, tick the reports it fixes. Each writer is told, and the discussion says
**Fixed**. If you undo the update, the reports are open again.

```sh
exojac feedback
exojac publish game --as arena --access instant --browser --game --agree \
  --notes "The door opens again." --fixes <id>
exojac feedback fixed <id>
```

Use the IDs `exojac feedback` prints. `feedback fixed` is for something you fixed without an update.

## Saves and leaderboards

A browser app runs in a closed frame on its page, where the browser gives it no storage of its own.
The page keeps its saves and scores. For a signed-in player they are kept with their account. For
anyone else they stay in that browser, and move to the account when the player signs in.

A game made with JacGame needs nothing more than [`stage.keep` and
`stage.post_score`](../games/characters.md#leaderboards). Any other page talks to the page around it
with messages. Each is an object with `exojac: 1` and what to `do`:

| Your app sends | Which |
|---|---|
| `{exojac: 1, do: "hello"}` | Asks for what is kept. The page answers `{exojac: 1, do: "ready", saves: {<name>: <data>}}` |
| `{exojac: 1, do: "keep", name, data}` | Keeps `data`, a string of at most 256 KiB, under `name`. Empty data removes the save |
| `{exojac: 1, do: "score", board, value}` | Puts a number on the leaderboard `board`. The page keeps each player's best, the highest first |

```js
addEventListener("message", (e) => {
  if (e.source === parent && e.data.exojac === 1 && e.data.do === "ready") {
    start(e.data.saves.slot ? JSON.parse(e.data.saves.slot) : {});
  }
});
parent.postMessage({ exojac: 1, do: "hello" }, "*");
```

A player has at most eight saves for an app, and an app at most eight boards. When your app runs
anywhere else, nobody answers `hello`, so start without waiting for it. A score is what the app says
it is, and a player can send a made-up one. Don't give anything of value for it.
