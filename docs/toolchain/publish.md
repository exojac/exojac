---
description: Sign in, build locally and publish apps, games, installers, command-line tools and APIs. Update them in place, manage optional hosting and automate releases.
keywords: exojac login, exojac publish, exojac hosting, hosting logs, domains, environment, API, Android, games, MCP, publish an installer, download button, curl, install command, undo, replace in place
---
# Publishing

Run `exojac publish` in your project to be guided through it. The publisher reads the apps and
spaces in `archwire.jac`, offers delivery options, and shows a summary before you confirm.
Desktop uses the same local builds and publishing service. [Share the project](community.md)
separately if you want people to fork it.

## Prepare the listing

Once signed in, open the **Projects** menu and choose **Share project** for source or
**Publish app** for something people run. **Share project** is also on **Repo → Project**, and
**Publish app** at the head of the App card.
Publish opens on the listing, filled in from the project: its title, its `cover.png`, and the
way people get it. A project with several apps asks which one first, and says of each how people
get it: a game's apps are **Game in the browser** and **Game on the computer**.

- **Fill with** your agent has it read the project and write the listing: the title, the
  description, the tags and the cover, and for an app the slug, who can use it and the update
  notes too. You see what it reads, and **Stop** ends it. Only you accept the terms and push
  ([Fill the form with your agent](#fill-the-form-with-your-agent)).
- **Picture the app** starts the app if it is not running, shows it on the App card alone, and takes
  the cover from it.
- **Browse…** beside the cover opens your system's file chooser. A PNG of the project is used where
  it is. Any other image is copied into the project as `cover.png`, and one that is no PNG, or is too
  large for a listing, is cut to the cover's size.
- An update credits the project as you last shared it. **Source project** changes it.
- **Delivery** says how people get the app. *Browser app* needs no hosting: the pages are files,
  and a WebAssembly program they call is one of them. They may be 256 MiB compressed, and 512 MiB
  before that. If they are larger, publishing says how large, and `exclude` for the space in
  `jac.toml` leaves files out. An app that runs a server is hosted, or
  linked where you host it. A desktop app or a command-line tool is [downloaded](#installers-and-command-line-tools).
- **Share** lists work you have not committed and commits it with the message you give, unless
  you clear the box. If Git has no name and email for you, the form asks for them.
- **What stands in the way** is listed above the button, before you push. A project with no Git
  history offers **Start a history**, and a file that looks private, such as `.env` or a key,
  offers **Ignore it**. Choose any other line to go to its field.

```sh
exojac draft --title "Arena" --about "A multiplayer game starter"
exojac draft web --title "Arena Online" --notes "Added a practice mode"
exojac draft web --json
```

Omit the target for a project draft. Drafts are saved per account, project folder and app,
and end when you publish them. The form shows values from `exojac draft`, and from
the `platform_draft` tool of `exojac mcp --platform write`, as it shows your agent's.
They can contain title, description, tags, cover path and update notes. Review visibility,
license, delivery options and terms in Desktop before publishing. You can close the panel
during a build and reopen it from the toolbar. Keep Desktop running until it finishes.

### Fill the form with your agent

The form uses the agent `exojac code` works with. If you have none, or it is not signed in,
**Agents** in the form opens the place to set it up. The agent is started for the form alone and
has no part in your sessions.

- **It only reads.** It is given the project's files to read, without those Git ignores and those
  that look private (`.env`, `.pem`, `.key`). It may read and search in the project's folder with
  its own tools too, and is refused anything else it asks to do. For **Share** it is given a copy of what will be shared, so a file you have not
  committed and do not include is not in it.
- **What you type stays.** A field you changed keeps your words, and the agent's are offered
  under it with **Use it**. The other fields are marked **From your agent**.
- **Ask for a change** in the box, such as *make it shorter*, and choose **Fill again**.
- **You can go on working.** Close the form, or choose another app, and the fill is there when
  you come back. Pushing ends it.

An answer that breaks a rule of the listing, such as a description that is too long, goes back to
the agent with the reason. If it still does not fit, the form says why and is left as it was.

## How fast a browser app loads

Publishing a browser app builds it with `--release` and opens it twice in the browser `exojac browse`
uses, on your computer, before anything is sent.

```sh
exojac publish check game
```

```text
Playable after 1.8 s at 50 Mbit/s, 6.3 MiB before the first picture and 6.4 MiB in all
```

`exojac publish check` does the same and publishes nothing. It needs no account. `exojac publish` and
Desktop show the lines among their steps, and `--json` gives them as `loading`.

- **The first time,** exojac notes which files the program opens and in what order, and keeps the
  models it shapes. It packs the files in that order and compresses all that gets smaller. The page
  asks for the program first, and for the first picture's files while the program starts. Players
  download the shaped models and don't shape them again. The browser of this run can't suspend a
  program (WebAssembly's promise integration is off), so an app that starts only in one that can isn't
  published.
- **The second time,** it loads the result at 50 Mbit/s with 40 ms of delay, and reports the time to the
  first picture and the bytes that had to arrive for it. On a computer whose browser finds no graphics
  hardware it reports the bytes alone.

| What it finds | What happens |
|---|---|
| The app does not start, or shows nothing within 60 seconds | It isn't published, and you see the reason |
| More than 64 MiB before the first picture | It isn't published, and the largest files are named |
| More than 16 MiB before the first picture, or more than 3 seconds | It is published, with a warning |

**To make an app load faster,** open a file when it is first needed: only what the program opens before
its first picture is waited for, and the rest arrives while it runs. Make large pictures smaller, and
leave out with [`exclude`](../reference/jac-toml.md) what the app doesn't read.

A listing shows its cover, and how much has arrived, until the app has drawn. A page that doesn't use
[`jacgame.player`](../games/index.md#in-a-page-jacgameplayer) can say the same to the page around it,
with `window.parent.postMessage({"exojac": 1, "do": "loading", "value": 0.4}, "*")` and then
`{"exojac": 1, "do": "drawn"}`.

## Signing in

Run `exojac login` and open the displayed link. Sign in or create an account, check the device
code and approve the request. Run `exojac account` to check the signed-in developer, platform
and sharing terms. Run `exojac account usage` to see storage used, your limit and the number of
active projects and apps. Use `exojac logout` to sign out on this device.

The default platform is `https://launch.exojac.dev`. You can pass an origin to `exojac login`
or set `EXOJAC_PLATFORM`. Use HTTPS outside loopback. Use a separate `EXOJAC_CONFIG_DIR` for
each automation profile. The session file `launch.json` in that directory is private.

For automation, pipe a password from your secret manager to
`exojac login --user NAME --password-stdin`. To make a new account, add `--register --email ADDRESS`.
Open the link the platform mails to that address before you publish.
Keep credentials out of command arguments and logs.

## Installers and command-line tools

An app nobody plays in the browser has a page made for installing it. A desktop app or a command-line
tool starts with a download for every system this machine can build:

| App | Built by default | Its page shows |
|---|---|---|
| Command-line tool | Linux and Windows on x86-64, Linux on arm64, macOS on Apple silicon and Intel, from any machine | An install command for each system |
| Desktop app | A `.deb` for Linux on x86-64 and arm64 and a setup program for Windows, from any machine. A disk image for macOS, on a Mac | A download button for the visitor's system, with a menu of the others |
| Phone app | An Android APK, where the Android SDK is | The APK |

```sh
exojac publish tidy --access instant --agree
exojac publish lantern --access instant --agree
```

- **A desktop app** is one that shows a page in a window, or whose program opens its own, as a game's
  does, and says `desktop = true` ([Installing a desktop app](../apps/installing.md)).
- **To add macOS to a desktop app,** publish it from a Mac, or build the disk image there and attach
  it from here with the rest: `--build lantern --file dist/lantern-macos-aarch64.dmg`. A file whose
  name ends in the platform and `.deb`, `.dmg` or `-setup.exe`, as `exojac build` names it, gets its
  own place in the menu. Any other file is listed under **All downloads**.
- **A tool's install command** is `curl -fsSL https://exojac.app/get/<you>/<name> | sh`. Publishing
  prints it, and Desktop shows it when it is done. The command people then run is named after the
  listing. With several tools in one listing, each has its app's name.
- **For one system,** name it: `--build tidy:cli:linux-x86_64`.
- Signing is yours to do. The page says who published a file and shows its SHA-256. Windows and macOS
  warn about a program that isn't signed.

## Update in place

Publishing to the same listing name replaces what its page shows. The address stays, and there are no
version numbers. `--notes` says what changed. Followers read it in their library, and it stays under
**What's new**.

- **The listing keeps what you don't mention:** its title, description, tags, cover, access, source
  credit, and whether it is public. An empty value, as in `--tags ""`, clears one. `--listed` and
  `--unlisted` change who finds it.
- **An update replaces every file.** Say how it is delivered each time, with `--browser`, `--game`,
  `--host` or `--build`, and build every download you want to go on offering.
- **A page somebody has open keeps working** for a day on the build it started with.
- **`exojac apps undo me/arena --yes`** puts the build before back and takes its note away. You can
  undo the last update once. It is on the dashboard and in Desktop too.
- **Storage** counts the current build and the one kept for undo.
- `--fixes` names the [reports](community.md#fix-what-people-report) an update fixes.

## Publish from a script

`exojac publish targets --json` lists the project's default apps, spaces, build choices and Android
SDK availability. Substitute the names from your project. Review the sharing terms before using
`--agree`. Choose `instant` for direct access, `guest` for an app with a guest mode or `account`
when the app requires a sign-in. This describes the app to visitors. The app enforces its own access.

```sh
exojac publish game --as arena --access instant --browser --game \
  --build game_desktop --notes "Added a practice mode" --agree
exojac publish cli --as my-tool --access instant --agree
exojac publish phone --as my-phone --access instant --build phone:mobile:android --agree
exojac publish web --as portfolio --access instant --url https://example.org --agree
```

Browser builds and downloads need no hosting spot. `--browser` refuses an app that runs a server:
use `--host`, or `--url` for a server of your own. Android builds require the SDK. You can
attach project files with `--file dist/app.apk`. Separate several files, or several builds, with
commas. Use `--cover` for a project-relative PNG, `--project creator/name` for source credit and
`--unlisted` for link-only access.

## Hosting

`exojac hosting` shows capacity and your status. `exojac hosting claim` reserves one spot or
joins the waitlist when full. A spot supports one hosted app. The developer's machine builds
the Linux server. The platform runs it and returns the app address.

```sh
exojac hosting claim
exojac publish web --as studio --access account --host --api \
  --build cli:cli:linux-x86_64,desktop:desktop:linux-x86_64 --connect hosted --agree
exojac hosting logs
exojac hosting env
exojac hosting domains
```

`--api` lists the server's public operations and OpenAPI document. `--connect hosted` points
the client builds at that server. To connect to your own backend, pass its origin instead.

Pipe a value into `exojac hosting env set NAME`. The server starts a new revision. Listing
environment settings shows names only. Remove a setting with `exojac hosting env remove NAME --yes`.
Connect a domain with `exojac hosting domains add app.example.com`. The first request
gives you two CNAME records. One points visitors to your app. The other proves you control
the name and allows certificate renewal. Add both records at your DNS provider, then repeat
the command when DNS has updated. Leave both records in place while you use the domain.
Remove it with `exojac hosting domains remove app.example.com --yes`.

On a local cluster, use a name like `studio.localhost`. Local aliases work without DNS setup.

Withdraw a running app with `exojac apps withdraw me/studio --yes`. Check `exojac hosting`
afterwards. Use `exojac hosting release --yes` to relinquish an unused spot or leave the queue.

## Automation

Add `--json` to a community command for a machine-readable result on standard output. Check
the exit status before using it. The [MCP server](code.md#exojacs-tools-for-an-agent) can also
expose these operations to an agent.
