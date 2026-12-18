---
name: build-on-cubby
description: Build and deploy web apps with Cubby (cubbyapps.com), the universal dev server for AI-built applications, through Cubby's MCP tools. Use when the user wants an app, internal tool, tracker, dashboard or small site built and put online; wants a Cubby app changed, redeployed, fixed, shared, connected to another system, backed up or deleted; asks about their Cubby apps or workspace; or mentions Cubby.
---

# Build on Cubby

You are the builder; Cubby is where the app runs. Cubby builds each app against one pinned
template, gives it real sign-in and its own Postgres, and hosts it at a real address,
private by default. Work through the flow below in order.

## Before you start: connect Cubby

Cubby's tools come from its MCP server, `https://mcp.cubbyapps.com/mcp`. If they are missing,
or a call asks for authentication, the user has to connect. Signing in happens in their
browser, so tell them exactly what to do, then wait until they say they are signed in:

- **Claude Code** (with this plugin): if the plugin was just installed from the shell, have
  them run `/reload-plugins` rather than exit and restart: it loads the plugin into the open
  session and keeps the conversation (a restart also works). An install from the `/plugin`
  panel loads it for you. Then run `/mcp`, pick the Cubby server and choose Authenticate.
  Claude Code and claude.ai each install the plugin on their own.
- **claude.ai or Cowork**: open **Plugins → Cubby** and connect Cubby under **Connectors** on
  its page (on Team and Enterprise plans, an Owner adds the connector for the organization
  first). On claude.ai, start a new chat after adding the plugin: a chat that is already open
  doesn't load a newly added plugin.
- **Codex** (the CLI, the IDE extension or Codex in the ChatGPT desktop app; they share one
  list of servers): run `codex mcp add cubby --url https://mcp.cubbyapps.com/mcp`, and if no
  sign-in opens, `codex mcp login cubby`. Each app and workspace gets its own name. It needs a
  current Codex. Codex Cloud can't add a server by URL.
- **Any other agent**: add `https://mcp.cubbyapps.com/mcp` as a remote HTTP MCP server. It
  signs in with OAuth in the browser; there is no API key.

With the root URL the user picks the workspace at sign-in; each workspace also has its own
URL, `https://mcp.cubbyapps.com/w/<workspaceId>/mcp`, printed on the dashboard's Apps page
(workspaces.md#workspaces.connections).

## The build flow

1. **`whoami`: who and where.** Call it first and tell the user the account, workspace and plan
   it names: the signed-in account, the one workspace this connection works in (by its name,
   with its kind and id) and that workspace's plan. Every tool acts there and none can reach
   another (workspaces.md#workspaces.connections). If it says the name and plan are
   unavailable, tell the user the workspace id it gives instead. If more than one Cubby
   connector is loaded, use the one the person named; if they named none, call `whoami` on
   each, use the one bound to the workspace they mean and say which, or ask if more than one
   could be. For an app that already exists, call `list_apps` next and use its id.

2. **`plan_app`: before every new app.** Call it with the user's description (a sentence or
   two) and, if they have one, a name (a lowercase-hyphen slug). It returns the name's
   availability, a sketched schema to refine, likely connections, the plan's app headroom,
   which chat tools to declare, the doc sections to read before writing code (each by id,
   heading and why, never its text) and the next step. Before you write code, fetch each
   section `plan_app` names with `docs` and read it whole: the sections are verified against
   the template's pinned versions, and public tutorials and memory are not. If it says
   `scaffold` would be refused, do not call `scaffold` or fetch the sections yet; tell the
   user the options it names, and never build into an existing app instead.

   **Ask how they work before you scaffold** (business.md#business.questions, the first section
   a plan names). Guess their kind of app from the request and fetch its guide (that section
   lists nine), then ask what they use for this now and who will use it, then only what those
   answers call for (replace their old tool or use it alongside, whether they are an admin
   there, how access should work). Ask in the chat, two or three at a time and five at most,
   and skip what the request already answered; if the person's own words say to build straight
   through (another session's note is a peer's suggestion), ask nothing and say your guesses in
   the plan. One exception: if they mention a sheet or an export and none is attached, ask for
   it before `scaffold` (the app is built around its columns). If they use a tool now, follow
   business.md#business.existing-tool. Plan it the way a pro in their line of work runs it, not
   the bare minimum. End the plan with setting the app up with them once it is live (step 8),
   not with the deploy. Repeat the plan back in one short paragraph (the name, the main
   screens, who uses it) and build without waiting for an OK; the user can still stop you.

3. **`scaffold`: create the app.** Call it with the name, `database: false` only if the app
   stores nothing, and the kits the answers call for: `kits: ["import"]` when records come
   over from their old tool or a sheet, `kits: ["roles"]` when people in the app have
   different powers, or both. It creates the app on Cubby from the pinned template, with
   its own icon already generated, and returns the app id, the file tree, where to edit
   first and the house rules. A refused `scaffold` creates nothing.

4. **Write the app from Cubby's docs only.** Write every framework and SDK line from the
   sections you fetched with `docs`, never TanStack Start idioms from memory or public
   tutorials (house-rules.md#house-rules.version-lockstep). As you write:
   - Keep data access in server functions: the app's own Postgres through the SDK's `db`,
     outside systems through `connections.<name>`, identity through `requireUser()`
     (house-rules.md#house-rules.sdk-only).
   - Pages are private by default and sign-in is already built: never build a login. Name
     the user with `requireUser(getRequest())` in every server function that touches private
     data (auth.md#auth.require-user). One that creates, changes or deletes data uses
     `requireUser(getRequest(), { access: "edit" })` instead, so a view-only share cannot
     change anything; map its `CubbyAccessError` to the response status as the section shows
     (auth.md#auth.access).
   - Declare the chat tools as you build each feature (agent-tools.md#agent-tools.doctrine): a
     read tool for each server function that lists or reads app data, and a mutation tool with
     a confirm phrase for each action a colleague could ask an assistant to do. A repeated
     process the user describes (log a payment, approve a request) is one tool whose server
     function runs the whole process on the server, not several tools the chat must chain. Each
     tool is one inline `agentTool(...)` line in the tools array of `src/agent/tools.ts`, over
     an existing server function (agent-tools.md#agent-tools.declaring) that a page also
     imports, or the tool fails at runtime (agent-tools.md#agent-tools.client-reachable). Never
     declare tools for sign-in, internal helpers or anything that returns secrets; scope reads
     of other users' data by `user.id`, and refuse data a view share must never see in the
     server function itself as well as declaring its tool `access: "edit"`, since the
     declaration alone hides it only from agents, and a page skips that read for anyone who
     cannot edit (agent-tools.md#agent-tools.read-scoping).
   - Let the main lists show in the chat: give the app's one to three main list tools a view,
     `view: "table"` or `view: "list"` on the read tool, so the result can also be drawn in the
     conversation, where the chat app supports it, as a read-only table or list in the app's
     own look (agent-tools.md#agent-tools.views). For a list a person scans one item at a time,
     `view: "cards"` draws a card per row; name its parts with an object such as
     `view: { title: "deal", status: "stage", value: "amount" }`. Never promise the user that
     screen, and still state the answer in words: the text answer is unchanged. An app created
     before in-chat views ignores the line (`check_app` reports `agent-tool-view-ignored`):
     remove the view line there, and the theme line and stylesheet import if the file has them,
     and say nothing to the user about the chat showing results. Never put a view on a
     mutation, and never hand-write a screen.
   - Design is part of done. Build every page from the template's app components by the
     content patterns, Today first and what needs a person first, and tell the user the app
     uses Cubby's look and that they can ask for their own brand color
     (styling.md#styling.design). Colors, radius and fonts come from `design/tokens.json`,
     never from values scattered through the pages (styling.md#styling.tokens-pipeline).
     The template ships no chart library and `package.json` cannot be sent, so draw
     charts as your own components, rendered client-only (charts.md#charts.client-only).
   - Keep module scope free of work that can fail, and keep `requireUser()` and database
     calls out of the root route: every deploy boots the app before promoting it
     (deploy.md#deploy.boot-probe).

5. **Check before you build: stage, then `check_app`.** `check_app` reads the files stored
   on Cubby, so stage your files first; staging stores them as the app's source and builds
   nothing. With a shell, `deploy_app` with `files: []` and `upload: true` gives one command
   that uploads them from disk: run it from your app's folder (deploy.md#deploy.upload). In
   a chat, `deploy_app` with `build: false` stores the files you send in the call (one-line
   base64, see Sending files). Then call `check_app`: each violation comes with the doc
   section that fixes it, and the result lists the chat tools the app declares (compare it
   with your plan). Fix, stage, check again. Two rules also block every build: a server
   function or a server route anyone can call without signing in (auth.md#auth.require-user).

6. **Build with `deploy_app`.** Call `deploy_app` without `build: false`: it builds the
   stored files plus the files in the call (only files you wrote or changed; an empty list
   builds what is stored). Cubby installs, builds, checks the bundle size and boots the app
   before promoting it (deploy.md#deploy.build); a live app serves its previous version until
   then. The build does not typecheck: a type error that still compiles ships.

7. **Confirm it is live with `list_apps`.** A build is queued: `deploy_app` returns a
   deployment id (or the URL itself when it builds inline). Call `list_apps` with the app id
   until the latest deployment reads live or failed (the reason follows it). The app, or a
   change to it, is live only when its latest deployment reads live or `deploy_app` returned
   its URL; never say so before. An app that was already live keeps its URL under hosts
   while a change is queued and after the change fails, so the URL alone proves nothing. If
   the build failed, fix what the reason names and build again. Once it is live, `get_logs`
   shows its runtime output.

8. **Tell the user, then set it up with them.** See the last section.

When any tool refuses, read its teaching error and the doc section it includes before you
retry. A citation such as deploy.md#deploy.delta-files means: call `docs` with section
`deploy.delta-files`.

## Keep your own copy of the files

Cubby keeps the source; edit your own copy and send only files you wrote or changed
(deploy.md#deploy.delta-files). Without that copy, `get_app_files` reads the app's files back.

- **A coding agent** (Claude Code, Cursor, Codex, any agent with a filesystem): keep the
  files you write in a folder that mirrors the app's paths (`src/routes/index.tsx`,
  `design/tokens.json`, …), edit them there, and send them from it with an upload (Sending
  files). Keep only files you wrote under its `src/` and `public/`, and pick the app up there
  next time, or rebuild it from every file `get_app_files` marks sendable, and only those.
- **A chat** (claude.ai, Claude Desktop): write each file in full in the conversation and
  send exactly those bytes. The conversation is the copy: to change the app later, continue
  in it, or read the files you need back with `get_app_files`.

## Sending files

- **Paths.** A delta holds only files under `src/` or `public/`, plus `design/tokens.json`
  and `README.md`, spelled in exactly that case. Never send template plumbing
  (`package.json`, the lockfile, `vite.config.ts`, `wrangler.jsonc`, `tsconfig.json`,
  `src/router.tsx`, `src/components/ui/`) or generated files (`src/routeTree.gen.ts`,
  `src/tokens.css`): `deploy_app` refuses them (deploy.md#deploy.delta-files). You cannot
  add npm packages; build with what the template ships.
- **From disk, with a shell.** Call `deploy_app` with the app id, `files: []` and
  `upload: true`. It writes nothing and returns one command (tar piped to curl) that works once
  and expires within 10 minutes. Run it exactly as given from your app's folder (the one
  holding `src/`; from any other folder it sends nothing): it sends everything under `src/` and
  `public/`, plus `design/tokens.json` and `README.md` (never `.env*`, `*.pem`, `*.key` or
  `.git`), and Cubby stages it as `build: false` would, under the same path rules and limits.
  It answers JSON naming the staged files, or what went wrong and what to do next. A file there
  that a delta may not carry (template plumbing, a generated file, a dot-file, a link) refuses
  the whole upload. For the next change, ask for a new command (deploy.md#deploy.upload).
- **Encoding, in a chat.** Without a shell, send every file in the call with
  `encoding: "base64"`: the file's UTF-8 bytes, base64-encoded, on one line with no line
  breaks. Plain text can lose backslashes in transit with no error anywhere
  (deploy.md#deploy.file-encoding).
- **Too big for one call.** Stage it in pieces with `build: false`, or in several uploads,
  then build once (deploy.md#deploy.delta-files, deploy.md#deploy.upload).
- **Removing files.** Leaving a file out of a delta does not delete it. Add a file at
  `.cubby/remove` to the delta, listing the paths to delete, one per line
  (deploy.md#deploy.remove-files). In an upload, delete those files from your folder too (a
  file both sent and listed refuses the upload), add `.cubby/remove` to the command's list
  of paths, and delete `.cubby/remove` once that upload has staged.

## Changing an existing app

Change an app only when the user asked for that app, by its name or by picking it from
`list_apps`. A request for a new app never goes into one that is already there, even one with
the same name or when the workspace is at its app limit: give the user the options `plan_app`
names instead.

`list_apps` finds it: its id, status, URL, latest deployment and any staged files. Edit your
copy, then stage, check and build as above: an upload sends your folder as it is, and in a chat
you send only the files you change. Without them (a new chat), `get_app_files` reads them back;
if it says ahead-of-live, tell the user some stored files are not live yet. No tool rolls a
deploy back: to undo a change, deploy the earlier files again (deploy.md#deploy.versioning).

An app keeps the template it was created with, and `list_apps` with its id shows when that
was. One created before 2026-09-25 may predate the current sign-in guard and `/signin`
route, and its SDK may ignore `{ access: "edit" }` and have no `CubbyAccessError`
(`deploy_app` cannot update an app's SDK). So step 4's sign-in and edit-check points may not
hold for it: before you change such an app, read auth.md#auth.existing-apps, and authorize
its writes with its own data (auth.md#auth.rules).

## Connections, data and the other tools

- **Outside systems: `add_connection`.** When the app's server must call an outside API,
  call `add_connection` with the app id, the name the code will use (`connections.<name>`)
  and the type `generic_http`: an HTTPS API with one token or key, which includes a database
  that answers queries over HTTPS (connections.md#connections.recipes has Snowflake,
  Databricks, Supabase and HubSpot). `postgres` is refused: no app can query a plain
  Postgres yet (connections.md#connections.types). It returns a single-use setup link that
  expires in 15 minutes, where the user types the credentials into Cubby's vault. Never ask for,
  accept or pass a key, password or connection string; if one appears in chat, tell the user to
  revoke it at the service, make a new one and enter it through `add_connection`'s link
  (connections.md#connections.setup-link). Use connections only in server functions
  (connections.md#connections.usage). If only this conversation needs the data, use your own
  connectors and keep the app out of it. `list_connections` shows each connection's id and health
  (connections.md#connections.health), never its secret; `remove_connection` deletes one by its id
  (it needs `confirm: true`; to replace a credential, call `add_connection` with the same name).
- **Schedules: the user's own Claude runs them.** An app runs only while it serves a
  request, so never write a server-side timer, a cron job or a polling loop into it
  (scheduled-agents.md#scheduled-agents.no-tenant-cron). For "every morning" or "each
  week", build the app's tools, then help the user set up a scheduled task in claude.ai or
  in Claude Code (which called it a routine) that calls them through the app's own
  connector (scheduled-agents.md#scheduled-agents.setup). Default to daily or weekly: a
  run that touches the app's database keeps it awake for at least 5 minutes (2 on Free),
  so an hourly schedule alone uses about 60 of the app's database hours a month, or about
  24 on Free (scheduled-agents.md#scheduled-agents.cadence). An unattended run may refuse
  or hold a change, because a saved prompt is not the user's consent: read the first run's
  transcript with the user before trusting a schedule that changes data.
- **The app's database: `db`.** It works once the app's database exists, after the first
  deploy. `action: "snapshot"` saves a restore point (take one before a risky change);
  `action: "restore"` rolls back to one (destructive: it needs `confirm: true`, and the
  replaced state is saved as a snapshot first); `action: "export"` returns the tables and
  data as SQL, up to 16 MiB. Never build backup, restore or export into the app
  (data.md#data.lifecycle).
- **Icons: `generate_icon`.** Makes the icon pair `scaffold` generated again, replacing any
  icon there, including an uploaded one; the next deploy ships it (pwa.md#pwa.icons).
- **Deleting: `delete_app`.** Always show the user which app it is first, and pass its exact
  name. They approve every delete: in a chat that shows Cubby's confirmation form, they tick
  its box; in a chat that shows no form, ask them in the conversation and call with
  `confirm: true` only after their yes (without it, the call only reports what would be
  deleted). A name that does not match deletes nothing. If the form comes back declined,
  nothing was deleted: they can delete the app from its Danger zone tab in the dashboard (the
  result gives the link). The URL stops serving at once; the database and files go after a
  14-day recovery hold.
- **Runtime output: `get_logs`.** Recent lines from the last hour, or from a time you give.
- **Docs: `docs`.** The index of every section id, or one section verbatim.

## Limits

| Limit | Value |
| --- | --- |
| Files in one `deploy_app` call | 100 |
| One file | 512 KiB |
| All files in one call | 2 MiB |
| One upload from disk, as sent | 4 MiB, and the three limits above |
| Paths in one `.cubby/remove` | 100 |
| An app's stored source | 1,000 files and 16 MiB |
| The built server bundle | 3,072 KiB gzip |
| Builds | 60 per hour, one at a time |
| Staging calls (`build: false` or `upload: true`) | 120 per hour |
| `db` calls | 60 per hour |
| `share` calls | 60 per hour |
| `get_logs` calls | 120 per hour |
| `get_app_files` pages | 120 per hour |

Rates are per user and the same on every plan. A rate-limited call is refused with the time it
resets: tell the user; do not retry in a loop. Apps per workspace, new apps per day,
connections per app and builds per month depend on the workspace's plan: `plan_app` reports the
app headroom before you scaffold, and `add_connection` refuses when the plan has no room.
Builds per month are pooled across the workspace's apps and reset on the 1st (UTC). When they
run out, `deploy_app` refuses to build, naming the plan and the reset date; that call stores
nothing, but staging with `build: false` still works, so tell the user and build after the
reset or an upgrade. On Free, a personal workspace holds 1 app and creates at most 2 new apps
per rolling 24 hours, an organization on Free holds none, apps on Free have no connections, and
a workspace on Free has 40 builds a month. Upgrades: https://app.cubbyapps.com/billing.

## Don'ts (the house rules)

Cubby's non-negotiable rules are in house-rules.md, and `check_app` checks many of them:

- Never write framework code from memory or tutorials, or another framework's idioms
  (Next.js, Remix, React Router). The stack is TypeScript, TanStack Start, Tailwind v4,
  shadcn/ui and `@cubby/sdk` (house-rules.md#house-rules.one-stack).
- No raw fetch, XMLHttpRequest or WebSocket calls, and no secrets in app code, tool calls or
  chat: the outside world comes only through the SDK (house-rules.md#house-rules.sdk-only).
- No hand-built login forms, sessions, JWT signing or OAuth flows
  (house-rules.md#house-rules.no-hand-rolled-auth), and no place to enter credentials inside
  the app (connections.md#connections.setup-link).
- No bindings in `wrangler.jsonc`, no `cloudflare:*` imports, and no direct use of Workers
  bindings, KV, Durable Objects, R2 or queues (house-rules.md#house-rules.one-stack).
- Never edit generated files (house-rules.md#house-rules.generated-files), change
  dependencies (house-rules.md#house-rules.dependencies) or add a Tailwind or PostCSS config
  (house-rules.md#house-rules.tailwind-once).
- Never generate tools wholesale, declare a raw-database or "run SQL" tool, or edit
  `src/routes/mcp.ts` or the well-known route
  (house-rules.md#house-rules.agent-tools-declared). Never add, remove or restyle the
  "Built on Cubby" badge (house-rules.md#house-rules.one-stack).

## When the app is live

When the app is live (step 7), finish with:

1. **The link:** the app's URL, exactly as the tool shows it.
2. **How to open it:** in a browser; the first visit goes through Cubby's sign-in. The app
   is private by default: the workspace's members and the people it is shared with can open
   it. Ask the user to open it and try the signed-in pages, because you cannot sign in for
   them (auth.md#auth.sign-in).
3. **Its chat door:** If the app declares chat tools: Offer to help them add `<app URL>/mcp` to
   their chat as a connector; this connection can't use it. Your first message after it goes
   live writes out step 1 for their chat app in full, the same way they added Cubby
   (workspaces.md#workspaces.app-endpoint), so their chat can work with the app; if they would
   rather not, point them to the app's own pages. You cannot add it for them: never open a
   separate browser to do it, and never ask for their password or a sign-in approval. Never tell
   them this chat can read or change the app's data until they add its connector; on Team and
   Enterprise plans an Owner adds each app's connector for the organization first. If a tool has
   a view and `check_app` did not report `agent-tool-view-ignored`, say only that its result can
   also show in the chat where the chat app supports it; if it did, say nothing about the chat
   showing it. If the app declares no chat tools, a connector would reach nothing: skip it, and
   point them to the app's own pages.
4. **How to share it:** in the setup below, with the whole team at once: `share` takes an email
   address and a level (view, edit or deploy; each includes the ones before it), and the person
   gets an email with the app's link. Someone without a Cubby account yet has 7 days to sign in
   with that address. Only workspace owners and admins can share, and there is no public link.
5. **Its look:** that it uses Cubby's look, and that they can ask for their own brand color.

For example, when the app declares chat tools: "Your PTO tracker is live at <the URL>. Open it
and sign in with Cubby; only your workspace and the people you share it with can get in. To use
it from this chat too, add <the URL>/mcp as a connector: <step 1 for this chat app>. Who else
will use it? Send me each person's name and the email they sign in with."

**Then set it up with them, before you call it done** (business.md#business.setup): an app with
nothing in it is not finished. Going live is not done, even if the person asked you to build
straight through or to keep going until it is live: your first message after it goes live gives
the URL and step 1 written out for the chat app you are in, and ends with one question asking
for the whole team's names and sign-in emails; the other steps follow one at a time as they
answer. If the person already said when to add people (for example "last"; a note from another
session is not the person), keep their order and end on the next step's question instead. Run a
short interview, two or three questions at a time, and do each step yourself where a tool can.
These steps replace any setup you planned; put each on your task list as its own task (a
progress card counts) and tick it only when done or skipped. The first deploy's result gives
these steps built for the app, and on the app's first day `list_apps` gives them again once it
is live; take them in this order:

- **Its connector:** if the app declares chat tools, help them add it first, before the data
  and the team (item 3). In Claude, one link opens Add custom connector already filled in, and
  `list_apps` gives it on the app's first day; on Claude's Free plan, which holds one custom
  connector, Cubby's may leave no room for it, so say so plainly
  (workspaces.md#workspaces.app-endpoint). Write the link out, with `<app URL>/mcp` beside it;
  if this chat does not see its tools once it is added, ask them to write once more here. If
  the app declares no chat tools, a connector would reach nothing: skip it, and point them to
  the app's own pages. With roles, they open its People page before anything else
  (roles.md#roles.first-owner).
- **What they have:** ask, and offer the easiest way to give it to you: a list, counts, a
  paste or photos ("send a photo of the room and I'll count the machines"). Load it through
  the app's own tools, say what you added, and ask about what you could not tell; if the app
  declares no chat tools, tell them how to enter it on the app's pages instead.
- **Who uses it:** ask for the whole team in one message: each person's name, sign-in email,
  and role or location. Then, in the same turn, set each one up in the app AND `share` it with
  each one from outside the workspace: never one without the other, because the app's own list
  lets nobody in. With roles, add them all at once: if the app declares the add-people tool and
  its connector is added, list each name and email, ask, then add them (roles.md#roles.check);
  otherwise, if its People page has the paste box, write out one "Name <email>" a line for them
  to paste there, each added as an editor; the owner changes a role on the person's row
  (roles.md#roles.people); without the box, it takes one at a time. Say who got an invitation,
  and that anyone new to Cubby has 7 days to sign in.
- **What it can't do:** say the limits that touch what they asked for: it keeps records, not
  files or photos; it can't offer a public form for strangers; it sends and receives no email
  of its own; and nothing in it runs on a timer, so walk them through a schedule where their
  chat app can run one (in Claude: scheduled-agents.md#scheduled-agents.setup); where it cannot,
  say "ask me to do it when you're in the chat" (business.md#business.automations), and never
  promise to set one up yourself.
- **What a pro keeps:** offer two things someone in their line of work would also keep (for an
  equipment log, a care schedule for each kind of machine, purchase and warranty dates, a
  history of who did what) and add what they agree to.
- **Throughout:** check a page's own fields before you tell them what to enter, quote the
  tools' numbers as they return them, and say what you tested and how, in one line, or say it
  is untested; never "tested" alone. Never ask them to sign in as a teammate to check what
  someone else sees. Work on the app's data and team through its connector once it is added, or
  point them to the app's pages; never drive a browser of your own signed in as them.
