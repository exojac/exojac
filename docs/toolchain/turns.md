---
description: Building a tool on exojac - the commands an editor, an agent or a viewer of your own is made on; and exojac turns, the JSON-RPC protocol of sessions of work with coding agents, several at a time, with its methods, its events and its version.
keywords: turns, protocol, json-rpc, ide, extension, tooling, events, sessions, parallel
---
# turns: building a tool on exojac

[`exojac code`](code.md) is one tool made on exojac, and everything it is made on is a command
another tool can use. An editor, a viewer of your own or an agent host starts the commands below
and speaks a protocol to each; none of them needs `exojac code` running.

| To | Start | It speaks |
|---|---|---|
| Know what a name is, where it is used, what a file declares | [`exojac lsp`](lsp.md) | The Language Server Protocol |
| Give an agent the project's architecture, checks, port previews and documentation | [`exojac mcp`](code.md#exojacs-tools-for-an-agent) | The Model Context Protocol |
| Run turns of a coding agent, with their checkpoints | `exojac turns` | The protocol on this page |
| Draw the architecture, or read it as data | [`exojac arch --json`](arch.md#what-it-takes), with `--diff`, `--base`, `--at` | JSON, once |
| List the steps of the project's history | `exojac arch --steps --json` | JSON, once |
| List the agents, or the registry | [`exojac agent --json`](code.md#working-with-an-agent), `exojac agent registry --json` | JSON, once |
| Run an app while it is worked on | [`exojac dev <app>`](../apps/building.md) | The app's own address |

## The protocol

`exojac turns`, started in a project (or with `--project <directory>`), speaks JSON-RPC 2.0 on its
standard input and output: one message a line, as the Agent Client Protocol and the Model Context
Protocol do. A directory with no `archwire.jac` is served as it is, as
[`exojac code` opens one](code.md#what-it-opens): its sessions work, and its picture is empty until
one is written. The client sends requests; the server answers each, and sends a `session/event`
notification for each thing that happens, with the session it happened in.

```text
> {"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":17}}
< {"jsonrpc":"2.0","id":1,"result":{"protocolVersion":17,"role":"drive","reads":[...],"server":{...},"project":{...},"sessions":[],...}}
> {"jsonrpc":"2.0","id":2,"method":"session/prompt","params":{"text":"Add a Clear done button"}}
< {"jsonrpc":"2.0","id":2,"result":{"session":"20260301-101500","turn":1}}
< {"jsonrpc":"2.0","method":"session/event","params":{"session":"20260301-101500","event":{"n":2,"kind":"turn","turn":1,...}}}
< {"jsonrpc":"2.0","method":"session/event","params":{"session":"20260301-101500","event":{"n":3,"kind":"message","turn":1,"id":"m1","text":"On it."}}}
< {"jsonrpc":"2.0","method":"session/event","params":{"session":"20260301-101500","event":{"n":5,"kind":"request","turn":1,"id":"ask5",...}}}
> {"jsonrpc":"2.0","id":3,"method":"session/answer","params":{"session":"20260301-101500","request":"ask5","option":"yes"}}
```

- **The protocol has a version,** now 17, which `initialize` answers with. `exojac turns --schema`
  prints the version, each method with its `params` and whether a watcher may call it (`watch`),
  and each event with its fields, as JSON; a name ending in `?` may be left out. Its `eventsSince`
  is the oldest version whose events are the ones this version declares ([below](#sessions)).
- **An error is JSON-RPC's:** `-32601` for a method there is none of, `-32602` for a parameter
  that is missing, `-32000`, with the reason as its message, for what is refused (`a turn is
  running`, `no agent is added`, `there is no session 'x'`), and `-32001` for what a watcher may
  not call.
- **A caller drives or watches.** One who drives may call every method; one who watches may call
  those that only read, which the table below marks, and is refused the rest. `initialize` says
  which the caller is (`role`, `drive` or `watch`) and names the methods a watcher may call
  (`reads`). A client of `exojac turns` drives; a caller of
  [`exojac code` hosted](code.md#hosted-for-someone-elses-browser) is what its token says.
- **`exojac code`'s page speaks the same protocol** to its own server, a message at a time through
  the function `turns` ([What the page asks](code.md#what-the-page-asks)), and asks for what it
  has not seen in place of being sent notifications. What the page can do, a client of
  `exojac turns` can. A method a watcher may call is also asked as a read (`reads` true), which
  changes nothing, not even which sessions are open; everything else is asked without it.

### Sessions

A session is one conversation with an agent: its turns, the agent's own process and context, and
its log. A project has as many as are begun, and any number of them work at the same time.

- **`session/prompt` and `session/prepare` can begin a session.** Leave out `session` to
  start a new one and receive its id. `session/join` returns an id for a conversation selected from the agent.
  Other `session/` methods require the local id. Each
  `session/event` identifies its session, which counts its turns and events from 1.
- **`sessions/list` says what each is doing:** its `session` id, its `title` (initially the first
  line of its first prompt), whether it is `open`, its `state` (`idle`, `starting`, `working`), the
  `agent` of its last turn, its `turn`, when it last did something (`at`), the numbers of its
  `last` event and of the one that `ended` its last turn, how many requests wait for an answer
  (`asks`) and how many prompts wait for a turn (`waiting`), and under `doing` the tool calls it
  is in now, each with the `path` of its box in the picture, its `tool` kind and its `title`.
  Under `children` are the subagents of its conversation, each with its `id`, `parent`, `title`,
  `role` and `state` as the [`child` event](#events) gives them, and the `turn` that began it.
  Beside the sessions it gives the agent in use (`chosen`), its last `check`, and its `update`,
  as `agents/list` gives them.
- **A session is kept in the project,** as its log, `.jac/arch/<session>.jsonl`. A server started
  again lists every one, and holds open the one worked in last. Another is opened by the first
  call that names it, posted by one who drives: its log is read, and an agent is started for it
  at its next turn. A watcher reads a session without opening it. `session/close` puts an idle
  one away again, and `session/remove` deletes its log and the images kept with it.
- **An agent started again takes up its own session where it can.** An agent keeps a session of
  its own, with all it was told and all it did, and the log says which one a session's agent was
  in (its `agent` events). At the first turn after the agent was stopped (the server was started
  again, the session was put away, the agent stopped by itself), the agent is asked for that
  session again: by ACP's `session/resume` where it says it resumes one, by `session/load` where
  it says it loads one, and what it says again as it loads makes no events. It then goes on
  knowing what it knew, and is sent what is asked and nothing more. Where it does neither, or
  refuses the session, or the turn is asked of another agent than the one that kept it, the agent
  begins a new session and is told what was said, in short. The turn's `agent` event says which
  it was.
- **A turn exojac stopped in the middle of is gone on with.** Such a turn ends with the `stop`
  `interrupted`: at once where the server was told to stop, and when its log is next read where
  the server crashed or the machine went down. As a server starts, it looks at every session of
  the project for one. The agent takes up its own session again and is asked the same thing once
  more, told that exojac was stopped and that it is to look at what took effect before it repeats
  anything; that is a new turn, whose `continues` is the number of the one interrupted.
  A turn is left as it is where:
    - the agent cannot take up the session it was in;
    - it waited for an answer, which it asks for again when it is gone on with;
    - it was cancelled, by `session/cancel`, `sessions/cancel` or an interrupt (Ctrl-C) of the
      server;
    - exojac crashed three times in a row with it running;
    - `agents/continues` turned this off.

  `halted` in the session's state is then `turn`, and `session/continue` goes on with it.
- **What was queued is kept too.** It keeps its ids, and is asked after the turn that is gone on
  with. Where none is, it is held until something is asked in the session or `session/continue`
  is called, and `halted` is `queue`. What an agent had been handed and had not taken up is queued
  again under a new id.
- **One server runs a session's turns at a time.** Another that is asked to refuses (`another
  exojac is running a turn in this session`), and does not take the turn for an interrupted one.
- **A session's events are read in runs of 64:** `session/events` answers the events numbered
  after `since` up to the end of the run `since` falls in (events 1 to 64, 65 to 128, ...), with
  `next`, the `since` to ask with next, and `whole`, true once every event of the run is made. A
  whole run's answer never changes; a client reads on from `next` while `whole` is true. The
  session's state is `session/state`'s, and `sessions/list` gives it too, for the session named.
- **A log outlives the version that wrote it while its events are the same.** A session's first
  event says the version it was kept under, and a server reads one from `eventsSince` up to its
  own. Any other is listed with `reads` false, is refused by every method but `session/remove`,
  and is left as it is. An event keeps the fields its version gave it: the `end` of a turn kept
  under a version before 5 has no counts, one before 12 says of a subagent only what it was
  named and how it ended, one before 13 ends a turn exojac stopped in as `failed`, and one
  before 14 counts what git brought in while a turn ran as changed by it. A session kept under a version before 8 has no `agent` event, so its
  agent begins a new session of its own and is told what was said.
- **Sessions share the project's files.** There is one working tree, and each agent is told when
  another is at work in it. So a turn's checkpoints, its `changed` events and what
  `project/changes` counts between them are what changed in the project in that time, whoever
  changed it, except [what git brought in](#what-git-brings-in-while-a-turn-runs). A turn that begins while another session's runs says so in its checkpoint, which
  `project/steps` gives as a step of the kind `beside`.
- **`session/undo` puts the whole project back,** as it stood before that turn, so what any
  session changed since then is put back with it. What git has brought in since stays. It is refused while a turn runs in any session.
  Every open session that worked after that time is sent a `restored` event that names the session
  the undo was asked in (`by`) and the turn (`of`), and its agent is told at its next turn. The
  agent of the session the undo was asked in knows a turn that is no longer so: it is stopped,
  and at the next turn begins a new session of its own, told what was said and what was undone.

### Reading a long session

A night's work is tens of thousands of events, and a reader looks at a screen of them. Reading
`session/events` from zero replays them all; a client that shows a session asks for its outline and
reads the rows it is about to draw.

A **row** is what the reader sees one of: a message whole, a command with its last output, a plan as
it stands. It is numbered by the event that began it. The rows of a turn are cut into **passages**
of 60 to 120 rows, and `session/outline` answers:

- `last`, the number of the last event it tells of. Read `session/events` from it for what comes
  after;
- `turns`, each its number as `turn`, the events that `asked` and `end`ed it (`null` where there is
  none), the revision it stood at `before`, the messages that `joined` it, and its `passages`: the
  number of the row each begins at (`since`), how many `rows` it holds, and its `place`: `work`, what
  the agent did; `answer`, what came after the turn ended, and all of a subagent's; `after`, what
  belongs to no turn;
- `children`, the last `child` event of each subagent, with when it `began` and `ended` (0 while it
  works) and the `peek`, the line it was last heard to say;
- `open`, the events that still wait: what is queued, what is asked and not answered, the commands
  that run, and the last `usage`;
- `trail`, the box and the path of each file the last turn touched; `prompts`, what was asked, the
  last 200; and `proposed`, the turn whose plan waits to be built, or 0.

`session/passage` reads the rows of one passage, or of any range of them. A command's row says when
it `began`, and an answer's row the `question`. An event read later says what it changes: `row` is
the number of the row it began or changed, and `passage`, on the event that begins one, its place.

### Resuming a conversation

For a session already running on this server, select its id from `sessions/list`.
Read `session/events` from the last event you received. The same turn continues and
pending requests keep their ids. A client joining for the first time reads the session's
[outline](#reading-a-long-session) and goes on from its `last`, or replays every event from zero.

To find work from another client, call `sessions/discover` with no parameters. The
selected agent must advertise ACP session listing and either loading or resuming.
Only conversations whose working directory resolves to this project appear.

1. Keep the returned `search` id. While `pending` is true, poll `sessions/discover` with
   that id. The result gives the agent name, `history` indicating support for text
   replay, and a page of `sessions` with `remote`, `title` and `updated`.
2. If `more` is true, pass `more: true` once with the search id for the next page.
   To abandon the search, pass `cancel: true`. An unused results page expires after
   five minutes.
3. Call `session/join` with `search` and one of the returned `remote` ids. If the
   result is pending, poll `sessions/discover` as before. Use the resulting local
   `session` id for events and future prompts. A failed join returns an error.

When available, ACP `session/load` supplies earlier user and agent text. Otherwise
`session/resume` continues the agent's context without replay. The agent decides
whether another client can join a conversation and whether work is still active.

### Methods

A watcher may call a method marked yes; a caller who drives may call them all.

| Method | Parameters | Watcher | Does |
|---|---|---|---|
| `initialize` | `protocolVersion`, `clientInfo?` | yes | Answers with the server's version of the protocol, the caller's `role` and the methods a watcher may call (`reads`), the `project` (its `name` and its `top`), and what `sessions/list` answers. An `exojac code` that shows [the welcome](code.md#the-welcome-no-project) has no project: its `project` is `null`, and it answers `initialize` and the `agents/` methods and refuses the rest (`-32000`, `no project is open here`) |
| `sessions/list` | `session?`, `shows?` | yes | Every session the project has kept, as [above](#sessions), with the agent `chosen` for a new turn and its `title`, its `check` without account identity or logout controls (`null` until one is made) and the project's `stamp`, which moves when a file the picture reads has changed; with `session`, that session's `state` too, as `session/state` answers. A viewer that has the session on screen and claims its `tickets` says so with `shows`, each time it asks |
| `session/state` | `session` | yes | The session's state: its `title`, its `state` (`idle`, `starting`, `working`), whether its agent is `connecting` with nothing asked of it yet, its `turn`, how many seconds that turn has run (`ran`) and how many its agent has sent nothing (`quiet`), both 0 when no turn runs, the `agent`, the agent's `modes` and `options`, `commands`, a number that moves when the commands the agent offers change (0 before it says any), `quota`, what the agent says of its plan's limits (each its `label`, the percent `used` and when it `resets`), `goal`, the goal the agent works towards with the fields of the [`goal` event](#events), or `null`, `goalActions`, what `session/goal` can do to it now, `background`, how many of its subagents are running, which can outlast the turn that began them, `steers`, whether what is asked while this turn runs can join it ([below](#what-is-asked-while-a-turn-runs)), `going`, whether its agent is at work with no turn running, as one does when its subagents finish after the turn that began them, `halted`, what `session/continue` would go on with (`turn`, a turn exojac stopped in the middle of; `queue`, what is queued and held; or empty), the revision the project `stands` at, the number of the `last` event, and the project's `stamp` |
| `session/events` | `session`, `since?` | yes | The session's events numbered after `since`, to the end of the run of 64 that `since` falls in, with the `next` to ask from and whether the run is `whole` ([above](#sessions)): for a client that polls, and to replay a session |
| `session/outline` | `session`, `child?` | yes | The session as its reader sees it, without its rows ([below](#reading-a-long-session)): every turn with the `passages` its rows are in, and what a client must know at once. With `child`, a subagent's turns |
| `session/passage` | `session`, `turn`, `since`, `until?`, `child?` | yes | The rows of a turn whose number is `since` or more and less than `until` (0 or absent, to the turn's end), each as it stands now, and the number of the `last` event they tell of. With `child`, a subagent's rows |
| `sessions/cancel` | | no | Cancels every turn that runs in the project, and holds what is queued, so that nothing goes on when the server next starts. A client calls it before it stops the server for good |
| `sessions/discover` | `search?`, `more?`, `cancel?` | no | Starts or polls a search for conversations the selected agent keeps in this project. See [Resuming a conversation](#resuming-a-conversation) |
| `session/join` | `search`, `remote` | no | Reuses a matching local session or asks the agent to open the selected conversation. No prompt is sent |
| `session/prepare` | `session?` | no | Connects the selected agent to a new or idle session so the caller can choose a model before the first prompt. Returns the session id without starting a turn. An agent that is starting, at work or connected already is left as it is |
| `session/prompt` | `text`, `session?`, `scope?`, `plan?`, `agent?`, `images?`, `submission?`, `later?` | no | The caller can supply a `submission` string to identify the resulting `turn` or `queued` event. Starts a turn in the session, or with no `session` in a new one, and answers with the `session` and its `turn`. While a turn runs in that session, what is asked waits instead and the answer is its `queued` id. An agent that can be steered is given it at once ([below](#what-is-asked-while-a-turn-runs)), unless `later` is true; otherwise what waits is asked as the next turn when this one ends, several plain messages of one agent as one. `scope` is ids of the picture's boxes (`layer:core`, `module:core.clock`) sent with what is asked; `plan` asks for the change as architecture first; `agent` names one in place of the one in use; `images` are sent with what is asked, each its `mime` (`image/png`, `image/jpeg`, `image/gif`, `image/webp`) and its `data` in base64, eight at most and 8 MB each, and are refused for an agent that takes none, except one marked `"context": true`, which is left out for it |
| `session/image` | `session`, `turn`, `index`, `tool?`, `joined?` | yes | An image a turn was asked with, counted from 0: its `mime` and its `data` in base64. With `tool`, the id of a tool call of that turn, an image that call's result holds. With `joined`, the id of a message that joined that turn, an image that message holds |
| `session/build` | `session`, `turn` | no | Starts the turn that builds what a plan turn proposed |
| `session/continue` | `session` | no | Goes on with the turn exojac stopped in the middle of, as [above](#sessions), and answers with the `session` and its new `turn`; or, where only the queue is held, asks what is queued. Refused where there is neither |
| `session/answer` | `session`, `request`, `option?` | no | Answers what the agent asked, with the id of one of the options it offered; with no option, refuses |
| `session/withdraw` | `session`, `id` | no | Takes back what waits by that id, so that it is not asked. What an agent has been handed is not taken back |
| `session/hasten` | `session`, `id` | no | Puts what waits by that id before what else waits, and gives it to the agent at once where it can join the running turn. Where it cannot, `session/cancel` after it stops the turn and asks it next, by itself |
| `session/commands` | `session` | yes | The commands the agent offers in this session, each its `name`, its `description` and a `hint` of what follows it. One is asked for as a prompt: `/` and its name, then what follows. Ask again when `commands` in the session's state moves |
| `session/goal` | `session`, `action` | no | Changes the goal the session's agent works towards: `clear`, `pause` or `resume`, as far as `goalActions` in the session's state offers it. `resume` in an idle session begins a turn. A goal is set by a prompt, `/goal` and what is to be reached |
| `session/cancel` | `session` | no | Stops the turn that is running in it, or an agent that is `going` with none; what waits there is then the next turn |
| `session/stopChild` | `session`, `child` | no | Stops one subagent by the `id` its `child` event gives. The turn goes on. Refused for one that is not running, and for one whose agent cannot stop it by itself (`stops` in its `child` event) |
| `session/undo` | `session`, `turn` | no | Puts the project's files back as they stood before that turn of the session, whatever changed them since |
| `session/page` | `session`, `method`, `given` | no | Requests `observe`, `act`, `input`, `look`, `wait` or `ask` in an active turn. Returns a session-local `ticket`. Pass the [tool arguments](code.md#exojacs-tools-for-an-agent) in `given`. Refused, except for `ask`, when no viewer has said that it `shows` the session for 30 seconds |
| `session/claim` | `session`, `ticket` | no | Claims one pending viewer command from the state's `tickets`, returning its method and arguments once. Questions go to the conversation instead |
| `session/reply` | `session`, `ticket`, `reply` | no | Reports the viewer's result for a claimed command. The viewer has 30 seconds from the request. After that the reply is an `error`, which says whether a viewer had claimed it |
| `session/result` | `session`, `ticket`, `withdraw?` | no | Returns `waiting` or consumes the `reply`. Set `withdraw` to discard the request. Ending a turn retires its tickets |
| `session/preview` | `session`, `app` | no | Offers the app on the App card as a `shown` event |
| `session/setMode` | `session`, `mode` | no | Sets the agent's own mode of asking, by its id |
| `session/setOption` | `session`, `id`, `value` | no | Sets one of the agent's own options |
| `session/rename` | `session`, `title` | no | Saves and returns the new `title`. After trimming whitespace, it must be a single line of 1 to 120 characters |
| `session/close` | `session` | no | Puts an idle session away: its agent is stopped, and its log is kept and listed |
| `session/remove` | `session` | no | Deletes an idle session's log and the images kept with it. Its checkpoints stay in git |
| `project/picture` | `focus?`, `view?`, `profile?`, `diff?`, `base?`, `at?` | yes | The architecture as [`--json`](arch.md#what-it-takes) prints it, as it stands or `at` a revision, marked with what changed since `base` when `diff` is true; and `wired`, false where the project has no `archwire.jac` and so nothing is drawn |
| `project/changes` | `base?`, `at?` | yes | What changed from `base` to `at`, or to the project as it stands: the files, lines, modules and layers, and each file with its module |
| `project/steps` | | yes | The steps of the project's history, as `exojac arch --steps --json` prints them |
| `agents/list` | | yes | The agents added, and the one in use; a variable by its name, never its value; an agent's `icon`, the SVG the registry gives it, as text, where one is kept; an agent's `local`, the `address`, `model` and `context` (tokens, 0 where the server does not say) of [a model of the user's own](code.md#a-model-of-your-own), else `null`; an agent's `update`, the release the registry kept in exojac's store lists in place of the one it was added at, when that is another, else empty. `adding` lists each agent an `agents/add` is at work on, for a client that asks while it waits for that call: its `name`, the `step` it is at (`fetching`, `unpacking`, `installing`) and how far (`done` of `of`: bytes of the archive's size while a build is fetched, 0 where the size is not known, and what npm has fetched while a package is installed) |
| `agents/registry` | `word?` | no | What the ACP registry has, and how each is run on this machine. The agents a client leads with come first and say `major`, each with its `icon`, the registry's SVG as text, empty where it could not be fetched |
| `agents/updates` | | no | Reads the ACP registry again where the copy kept in exojac's store is a day old or more, and some agent was added from it, then returns `agents/list`. A client asks it when it opens and every few hours; the `update` of `agents/list` and of `sessions/list` follows the kept copy |
| `agents/add` | `name`, `command?` | no | Adds an agent from the registry by its name, or a command of your own. One from the registry is fetched, or installed by npm, before the call answers |
| `agents/models` | `address?`, `key?` | no | The servers of models that answer, as `servers`: the ones at the usual addresses on this machine and the one the agent `local` works with, or the one at `address`, asked with `key`. Where no `key` is given, the server that agent works with is asked with the key kept for it. Each has its `name`, its `address`, whether it is `locked` (it asks for a key, or refused the one given) and the `models` it serves. An `address` where no server of models answers is refused |
| `agents/local` | `model`, `address?`, `key?` | no | Has the model call a tool, then adds the agent `local`, which works with it ([A model of your own](code.md#a-model-of-your-own)). `address` says which server where several serve the model, or one that is not at a usual address. Refused, with the reason, for a model that calls no tool or runs with too little context. While it is at work, `adding` in `agents/list` has it by the name `local`, its first `step` being `trying` |
| `agents/use` | `name` | no | Makes it the one in use |
| `agents/continues` | `on` | no | Whether a turn exojac stopped in the middle of is gone on with as a server starts, for every project. It is on until it is turned off, and `agents/list` says which (`continues`) |
| `agents/check` | `name` | no | Starts the agent and returns `agents/list` with its latest `check`. The check includes `version`, `ready`, `why`, `auth` and the available sign-in `ways`. Only `auth: "authenticated"` confirms sign-in. See [Agent accounts](#agent-accounts). |
| `agents/signout` | `name` | no | After user confirmation, rechecks the authenticated account and asks the agent to log out if it still matches and supports logout. Returns the updated agent list. Check `auth` again before offering sign-in. |
| `agents/apiKey` | `name`, `way`, `value` | no | Sends a key to the agent for the advertised `api_key` method with ID `way`. Returns the updated agent list. The key is neither returned nor saved in exojac's variables. |
| `agents/remove` | `name` | no | Removes it |
| `agents/setVariable` | `name`, `key`, `value?` | no | Sets a variable of the agent's environment, or with no value forgets it |

### Agent accounts

The check in `agents/list` reflects the latest check or account update from the agent.
A refusal for lack of sign-in changes `auth` to `unauthenticated`. An agent may also
report `authenticated`, `not_required` or `unknown`. Opening a session can establish
`ready` even when the agent cannot report an account.

For a confirmed sign-in, a driving client receives `account` with the active account's
`label` and `identity` (email or name, empty when unavailable), and `canLogout`. Watchers
and `sessions/list` receive the status alone.

Each sign-in method has an `id`, `name`, description in `about` and a `kind`. The agent
can run a `terminal` command, handle an `agent` request itself, accept a direct `api_key`
or use `env` variables. An environment method lists its `vars` with `name`, `label`,
`optional` and `set`, and may include a `link` for obtaining a key.

### Events

Every event has its number `n`, counted from 1 in a session, its `kind`, the `turn` it belongs
to, and the time it was made `at`, in seconds since 1970. One that a reader sees says the `row` it
began or changed and, where it began one, the `passage` ([above](#reading-a-long-session)). A session's
log, `.jac/arch/<session>.jsonl` in the project, is its events without those two, one a line, the
first of them `opened`.

| Kind | Fields | Says |
|---|---|---|
| `opened` | `protocol`, `session`, `title?` | A session began, by this id, its events those of this version of the protocol |
| `turn` | `text`, `scope`, `before`, `agent`, `how`, `images`, `queued?`, `submission?`, `continues?` | A turn began: what was asked, the revision the project stood at, and `how` (`""`, `plan`, or `build:<turn>`). Each of its `images` is its `mime` and the `file` it is kept in, under `.jac/arch/<session>/`; [`session/image`](#methods) gives one back. `queued` is the ids of what had waited and is asked with it. `continues` is the number of the interrupted turn it goes on with, else 0 |
| `history` | `role`, `text` | Earlier text returned by the agent during an explicit load, with role `User` or `Agent`. These entries have no local checkpoints or actions |
| `agent` | `name`, `id`, `how` | The session of its own that the agent is in for the turns from this one on: the agent's `name`, the `id` the agent knows that session by, and `how` it came to be in it. `new`: it began with this session. `resumed` and `loaded`: it is the one the agent was in before it was stopped, taken up again with all it knew, by ACP's `session/resume` or its `session/load`. `retold`: it is a new one, in which the agent was told what was said, the earlier one being one it could not take up. `lost`, with an empty `id`: the agent stopped as it took the earlier one up, so the turn failed, and that one is not asked for again |
| `queued` | `id`, `text`, `scope`, `how`, `images`, `submission?`, `agent?`, `joins?` | What was asked while a turn ran, waiting by its `id` for the `agent` it was asked of; its `images` are their `mime`s. `joins` is whether it could join a running turn: a plan, a build and a slash command cannot |
| `handed` | `id`, `during?` | What waited by that id was given to the agent, which takes it up when it can; it can no longer be taken back. `during` is the title of the tool call the agent was in, or empty |
| `joined` | `id`, `text`, `scope`, `images`, `during?` | What waited by that id was accepted into the running turn, with `images` as a `turn` has them. The agent reads it between two steps. It does not say when it has |
| `returned` | `id` | What the agent had been handed by that id was not taken up. It waits again, and is asked as the next turn |
| `withdrawn` | `id` | What waited by that id was taken back, or was queued again under another id after its server stopped, or could no longer be asked |
| `child` | `id`, `parent`, `title`, `role`, `state`, `stops`, `prompt?` | A subagent as it now stands, sent when it begins and each time it changes: the subagent that began it (`parent`, empty for the session's own agent), what kind it is as its agent names it (`role`), and its `state` (`running`, `requires_action`, `idle` once it is done, `cancelled`, `failed`, or `unknown` when its agent ended first). `stops` is whether its agent can stop it and go on with the turn. `prompt` is what it was asked, on the event that says so. What it does comes as `message`, `thought`, `tool` and `plan` events with its id as `child`, in the turn that began it, also after that turn has ended |
| `message` | `id`, `text`, `child?` | A piece of what the agent says; pieces with one `id` are one message. With `child`, the subagent of that id says it |
| `thought` | `id`, `text`, `child?` | A piece of the agent's reasoning, where it shares it |
| `tool` | `id`, `title`, `tool`, `status`, `files`, `input`, `said`, `diffs`, `images`, `child?` | A tool call as it now stands, sent again each time it changes: its kind (`read`, `edit`, `execute`, ...), its status (`pending`, `in_progress`, `completed`, `failed`, `cancelled`), and the files it names, each with its box in the picture. `input` is what the agent called the tool with, as the agent names it (a command is its `command`); `said` is what the tool gave back, as Markdown. When a command ends, `said` includes any terminal output the agent sent, in a fenced code block, and the exit code or signal if reported. Each of `diffs` is a change to one `file`: whether the file is `made` by it, the lines `added` and `removed`, and its `lines` as a unified diff's, with the number `left` out of a long one. A long text is cut in its middle, and says so there. Each of `images` is an image the tool's result holds (a picture the agent read), its `mime` and the `file` it is kept in beside the turn's; [`session/image`](#methods) gives one back by the call's id. One that is no PNG, JPEG, GIF or WebP, or is larger than 8 MB, is not kept, and `said` says so |
| `plan` | `entries`, `child?` | The agent's own list of steps, each with its status |
| `request` | `id`, `call`, `options`, `child?` | The agent asks for permission and waits for a response. When a subagent made the request, `child` gives its title. exojac's own tool `repo` asks the same way before it acts on a repository's host ([exojac's tools for an agent](code.md#exojacs-tools-for-an-agent)): its `call` has what is to be done as its `title` and the words to be sent as `said`, and its options are `allow` and `refuse` |
| `question` | `id`, `question`, `choices` | The agent waits for a text answer. Use `session/answer` with the id as `request` and the text as `option`, empty to skip. The agent receives `answer` and `skipped`. Only a person can answer through the viewer |
| `answer` | `id`, `option` | A permission decision or the text answering a question. An empty value refuses or skips it |
| `changed` | `files` | Files of the project were seen to differ from where the turn began, whatever changed them; each with its box in the picture |
| `moved` | `before`, `head`, `commits` | Git brought changes in while the turn ran, such as by a pull or a checkout, and the turn is measured from after them: `before` takes the place of the `turn` event's, `head` is the commit git moved to, and `commits` how many of the commits now in its history came in ([more](#what-git-brings-in-while-a-turn-runs)) |
| `shown` | `focus`, `view`, `file`, `line`, `app?`, `tool?`, `command?`, `args?`, `status?` | A viewer command and its arguments with status `applied` or `paused`, or the app offered for preview. Clicking the row repeats the command. Reading the log never executes a command |
| `usage` | `used`, `size`, `cost`, `currency` | What the agent says of its context and its cost |
| `goal` | `objective`, `status`, `checks`, `reason`, `tokens`, `seconds` | The goal the agent works towards as it now stands, sent when it is set and each time it changes. `status` is `active`, `paused`, `blocked`, `limited` (its budget is spent), `complete` once it is met, or `cleared`. `checks` counts how often the agent found it not met or met, and `reason` is what the last check said; `tokens` and `seconds` are what it took. What an agent does not report is 0 or empty |
| `end` | `stop`, `before`, `rev`, `how`, `files?`, `added?`, `removed?`, `outside?`, `plan?`, `drift?` | A turn ended: why (the agent's own word, such as `end_turn`; `cancelled`; `failed`; or `interrupted`, when exojac stopped while it ran), and the revisions it began and ended at. Where it has both, it says what changed in the project between them: how many `files`, and the lines `added` and `removed`. A plan turn names the files it changed `outside` the plan; a build names the `plan` it built and, as `drift`, the wiring it changed after it |
| `error` | `text`, `mends?` | Something failed: the agent stopped, or refused. `mends` names what would mend it where a client can offer that: `sign-in`, when the agent is not signed in, whether it refused the session or what was asked in it |
| `restored` | `rev`, `by?`, `of?` | The project's files were put back as they stood before the turn. In another session that worked since, `by` is the session the undo was asked in and `of` its turn |
| `configured` | | The agent's modes or options changed: ask `session/state` |

The revisions an event names are commits under `refs/exojac/turns/<session>/`, which any git
command reads: `exojac git diff <before> <rev>` is what changed in the project while a turn ran. Each
says when it was made, to the millisecond, in an `Exojac-At` trailer, which is what orders the
steps of sessions that worked at the same time.

### What git brings in while a turn runs

A pull, a merge, a rebase, a checkout or a reset can change thousands of files that nobody in the
session wrote. When git moves the project's `HEAD` during a turn, exojac moves the turn's starting
checkpoint with it and sends a `moved` event:

- **What came in is not the turn's.** The turn's `changed` events, its counts at the `end` and
  the picture's comparison leave it out. A commit the agent makes is still the turn's own work.
- **An undo keeps it.** `session/undo` puts back what was changed, on top of the commits that came
  in, also when they came in after the turn.
- **What you had not committed when the turn began is kept** in the checkpoint. Where a commit
  that came in changed the same lines, the checkpoint has yours.

exojac reads how `HEAD` moved from its reflog. In a repository that keeps none
(`core.logAllRefUpdates` is `false`) what comes in is counted as the turn's.

### What is asked while a turn runs

What is asked while a turn runs waits, by an id (`queued`). A plain message is then given to
the agent at once where the agent can be steered (`handed`), and joins the work it is doing.
`steers` in the session's state says whether this turn can take one. With `later`, the message
waits for the turn to end instead, and `session/hasten` gives it to the agent after all.

An agent says how it is steered when it starts. exojac uses the first of these it offers:

- **`agentCapabilities._meta.claudeCode.promptQueueing`** (the Claude adapter): the message is a
  prompt of its own. The agent takes it up between two steps. Where it does, the turn that was
  running ends, and the message begins the next turn (`turn`, with the id in its `queued`): so the
  events after it are that turn's, and a client shows the message where the agent took it up.
- **`_meta.steering.supported`** (the Codex adapter): the message is sent by `_session/steering`
  and joins the turn that is running (`joined`), which goes on. A message the agent does not
  accept, because its turn has just ended or it is compacting its context, waits again
  (`returned`).

What holds for each:

- **The agent reads a message between two steps of its own.** What a step is differs: Codex can
  read one while a command it started goes on, and Claude reads it when the command has ended.
  `during` in `handed` and `joined` names the tool call the agent was in.
- **What has been handed cannot be taken back.** `session/withdraw` refuses it.
- **A plan, a build, a slash command and a message for another agent wait for the turn to end,**
  as every message does while a plan or a build runs, and with an agent that cannot be steered.
  What waits is then the next turn, several plain messages of one agent as one.
- **`session/cancel` stops the running turn, and what waits is then asked.** What an agent was
  handed as a prompt and had not taken up is asked again as the next turn (`returned`). What had
  `joined` the turn is not: the agent accepted it and does not say whether it read it, so a client
  offers to send it again.
- **exojac never stops a turn to deliver a message.** To do that, call `session/hasten` and then
  `session/cancel`.
