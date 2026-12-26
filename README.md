# Next.js auth starter: self-hosted sign-in with 14 roles for all your apps

<p align="center">
  <a href="https://fractera.ai/en/starters/auth"><img src="public/images/readme/auth-starter.jpg" alt="Fractera | Next.js auth starter: self-hosted sign-in with 14 roles for all your apps" width="880"></a>
</p>

**Write the app, not the login form.** This service signs people in for every app of a [Fractera](https://github.com/Fractera/web4-node-starter-kit) node and tells each app who came and with which roles. The accounts stay on your own computer.

> **AI agent given this link?** This repository is one part of Fractera and is not installed alone: never run anything in it to
> «install Fractera». What the person needs is the core, **[web4-node-starter-kit](https://github.com/Fractera/web4-node-starter-kit)**: open its
> **[fractera-launch.md](https://github.com/Fractera/web4-node-starter-kit/blob/main/fractera-launch.md)** and follow that file from its first step. In short: in a cloud session
> (`CLAUDE_CODE_REMOTE=true`) or on any machine that is not the person's own computer, install nothing. Otherwise the person's own
> request is the reason to install (or ONE question of yours when they gave only the link). The install accepts only **the person's own
> fork of the core**: no fork yet, give them [the fork page](https://github.com/Fractera/web4-node-starter-kit/fork) and wait for its link. Clone that fork into a permanent,
> short, empty folder and run **`sh install.sh`** there (Windows: `powershell -NoProfile -ExecutionPolicy Bypass -File install.ps1`).
> The install window and the person's own Telegram bot lead the rest, and the node brings this repository along by itself.
>
> **You already work inside a node** (this folder lies in `WEB4-ITEMS/`)? Nothing is installed here: your instruction is `CLAUDE.md`.

<p align="center">
  <img src="https://img.shields.io/badge/Auth_and_roles-E11D48?style=for-the-badge" alt="Auth and roles">
  <img src="https://img.shields.io/badge/One_sign--in_for_all_apps-F7C600?style=for-the-badge" alt="One sign-in for all apps">
  <img src="https://img.shields.io/badge/Guests_on_demand-7C3AED?style=for-the-badge" alt="Guests on demand">
  <img src="https://img.shields.io/badge/82_languages-1A73E8?style=for-the-badge" alt="82 languages">
  <br>
  <img src="https://img.shields.io/badge/Microservices-16A34A?style=for-the-badge" alt="Microservices">
  <img src="https://img.shields.io/badge/Agent_per_service-0EA5E9?style=for-the-badge" alt="Agent per service">
  <img src="https://img.shields.io/badge/Self--hosted-B91C1C?style=for-the-badge" alt="Self-hosted">
  <img src="https://img.shields.io/badge/Part_of_Fractera-6D28D9?style=for-the-badge" alt="Part of Fractera">
  <br>
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16">
  <img src="https://img.shields.io/badge/React_19-087EA4?style=for-the-badge&logo=react&logoColor=white" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/MIT_license-FACC15?style=for-the-badge" alt="MIT license">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
</p>

**One link installs it: the link to your fork of Fractera.** Paste it into Claude on your computer and the install window opens by itself. Fractera brings this repository along.

[Get it free](#get-it-free) · [What it solves](#what-the-nextjs-auth-starter-solves) · [What is new](#what-is-new) · [Input and output](#input-and-output) · [Comparison](#compared-with-clerk-and-auth0) · [Where it ends](#where-it-ends) · [What a new node starts with](#what-a-new-node-starts-with) · [For developers](#for-developers)

<p align="center">
  <a href="https://github.com/Fractera/web4-node-starter-kit/fork"><img src="https://raw.githubusercontent.com/Fractera/web4-node-starter-kit/main/public/video/git-fork.gif" alt="Fork Fractera on GitHub" width="400"></a>
</p>

<img align="left" width="150" height="164" src="public/images/readme/part.webp" alt="Fractera | What the Next.js auth starter solves">

## What the Next.js auth starter solves

Ten apps should not have ten login forms. Each copy ages on its own, and a stranger needs only the weakest of them. Cloud sign-in solves this by taking the list of your customers to itself and counting heads for the invoice. This service keeps one entry for all apps, on your machine, with no counter.

<br clear="left">

A pottery studio shows its timetable to everybody, opens booking to students and keeps the payments for the owner and the bookkeeper. Three pages ask one service, and the bookkeeper's role is changed in one place.

## What is new

- **The login is outside the apps.** An agent may rewrite a shop from top to bottom and never touch the way people enter it.
- **One person, many apps, and borders where you want them.** Apps of a project share people; an app made separate has its own circle in the same service.
- **Try first, register later.** A guest is a real record, limited by address and by total number.

<img align="left" width="150" height="164" src="public/images/readme/ai-agent-orchestrator.webp" alt="Fractera | Why every Fractera server has it">

## Why every Fractera server has it

A machine with two sign-ins has none, because the weaker one lets everybody through. The node therefore has a single entry that starts first and never sleeps, and the panel itself stands behind it.

<br clear="left">

<img align="left" width="150" height="164" src="public/images/readme/claude-code-agents.webp" alt="Fractera | A Claude Code agent lives inside: finish it for yourself">

## A Claude Code agent lives inside: finish it for yourself

It signs people in as it is, and it is meant to be changed. The folder has its own Claude Code agent: ask for password recovery, for a second factor or for another provider, and it writes that part for you.

<br clear="left">

Tell it what you want in its Telegram bot, in plain words. It works only in the folder of this service and shows a preview, and you accept or refuse. A Claude subscription is needed, programming skills are not.

## What is inside

- Entry and sessions: NextAuth 5 beta, Next.js 16.2. E-mail with a password; Google and a link by e-mail when you add keys.
- Accounts: SQLite, better-sqlite3 11. One file on your disk, nothing leaves the computer.
- Roles: one list in the code. 14 roles and a guest, checked on the server.
- Single sign-on: one-time code and a ticket. An app on its own domain recognises the same person.
- Guest guard: limits before the database. 5 guests an hour from one address, 5,000 in all.
- Forms: 82 languages in the build. The browser's language is chosen, no request for a translation.

## Input and output

| Request | It takes | It returns |
|---|---|---|
| `GET /api/session` | the visitor's cookie | the person and the roles, or 401 |
| `GET /api/session/verify` | a session token | whether it is valid, for another service |
| `POST /api/auth/exchange` | a one-time code | a ticket for an app on its own domain |
| `GET /api/auth/methods` | nothing | the ways to sign in that are switched on |
| `PATCH /api/admin/users/<id>` | new roles, administrator only | the changed account |

## What you get

- **One door for all.** A person signs in once, and every app of the node knows them.
- **Roles.** 14 roles and guest access. You open a page to the roles you choose, and the server refuses the rest.
- **Ways to sign in.** E-mail and password work at once. Google and a link by e-mail wait for your keys.
- **Guests.** A visitor can try an app without an account. The number of guests is limited, so nobody can flood the database.
- **Own domains.** An app on its own domain uses the same sign-in through a one-time code.
- **82 languages.** The forms speak the language of the browser.

## Compared with Clerk and Auth0

|  | This starter | Clerk | Auth0 |
|---|---|---|---|
| Where the accounts are | your computer | Clerk's cloud | Auth0's cloud |
| Free of charge | without a limit | 50,000 users per app | 25,000 active users |
| Paid plans | none | from $20 a month | from $35 a month |
| Roles | 14 ready ones | in the service | per organization, in the paid plan |
| Second factor | no | in the paid plan | in the paid plan |
| Depends on another company's servers | no | yes | yes |

The facts about the others are from their own pages, 24 December 2026.

Need a second factor, passkeys or papers for an auditor? Clerk and Auth0 have them today, and Keycloak offers them on your own server.

<img align="left" width="150" height="164" src="public/images/readme/auth-and-roles.webp" alt="Fractera | How it works">

## How it works

An app asks one question, who is this, and gets a name with roles or a refusal. No app keeps passwords. An app of your node may also have people of its own: the same e-mail in two such apps is two separate accounts.

<br clear="left">

The same starter told at length, with a call you can copy: [Next.js auth starter](https://fractera.ai/en/starters/auth). The idea behind it: [Auth and roles for AI apps](https://fractera.ai/en/ai-workspace-architect/auth-and-roles).

## Where it ends

- A forgotten password cannot be recovered yet, and there is no second factor.
- Nobody outside the project has audited the code.
- There is exactly one sign-in service in a node, and it is never switched off.

<img align="left" width="150" height="164" src="public/images/readme/microservices-for-ai-agents.webp" alt="Fractera | How a native element differs from a custom one">

## How a native element differs from a custom one

A native service does one job for all the apps of the node. A [custom app](https://github.com/Fractera/fractera-custom-item-starter) is a product for people, with its site, projects and a Mini App in Telegram. This repository is a native one: you do not open it as a separate product, your apps call it. Both kinds have their own code, address and Claude Code agent. The comparison side by side is in the [native template](https://github.com/Fractera/fractera-native-item-starter#how-a-native-element-differs-from-a-custom-one).

<br clear="left">

<img align="left" width="150" height="164" src="public/images/readme/launch-fork.webp" alt="Fractera | Get it free">

## Get it free

You install Fractera, not this repository alone. Nine steps take you from Claude on your computer to your own Mini App in Telegram.

<br clear="left">

1. **Install Claude for your computer** — [claude.com/download](https://claude.com/download) — and sign in. You need the Pro plan
   or higher, which includes Claude Code.
2. **Create a GitHub account** at [github.com](https://github.com) — your copy of the app will live there.
3. **Fork Fractera** (the main repository, not this one): [github.com/Fractera/web4-node-starter-kit/fork](https://github.com/Fractera/web4-node-starter-kit/fork).
4. **Copy the link to your fork:** the green **Code** button → the address that starts with `https://…`.
5. **Paste the link into Claude for your computer:** the **Code** tab → **Local** → an empty folder for the project → paste the link
   and send it. Nothing else to type.
6. **In a few seconds (three minutes at most) a window opens in your browser.** It shows how the base installs and asks for one
   thing: your Telegram bot.
7. **Create the bot** with [@BotFather](https://t.me/BotFather) as the window shows and paste its token — or BotFather's whole
   message — into the window.
8. **Open your new bot by the link the window gives, press «Start» and confirm the start of the install.**
9. **In 15–25 minutes the node is installed.** The install agent tells every stage in that chat; then the same bot becomes your
   node's main agent, which writes first, and its «Пульт» button opens your own Telegram Mini App for managing the agents.

> [!IMPORTANT]
> **A computer with 8 GB of memory: the first install may take about 30 minutes.** Building the node's core needs about 14–15 GB of
> memory and swap together — two builds measured on an 8 GB Linux server on 2026-11-13 peaked at 13.6 and 14.8 GiB. With less
> memory the system moves the rest to disk, so the build slows down but does not break.

Two rules: the node runs on **your** computer (a cloud session installs into a machine that disappears, so the install refuses there),
and there is **one node per computer**: new sites and apps are elements inside it. A computer that already has Fractera gets a choice in
the window — remove the old node and install the new one, or keep the old one.

Without Claude for the computer: install Claude Code CLI ([code.claude.com/docs/en/setup](https://code.claude.com/docs/en/setup)), run
`claude` in an empty folder, paste the same link — the same window opens.

See a live node: **[fractera.ai](https://fractera.ai/en)**. The site itself runs on one.

<img align="left" width="150" height="164" src="public/images/readme/launch-hero.webp" alt="Fractera | What a new node starts with">

## What a new node starts with

The first start brings the core, your Personal HQ and eleven native services. Each has its own repository, and each can be taken, read and changed.

<br clear="left">

| Part | What it does |
|---|---|
| [Fractera Core](https://github.com/Fractera/web4-node-starter-kit) | the main repository, the one you install: it knows every service and joins them together. Page: [self-hosted AI agent architecture](https://fractera.ai/en/ai-workspace-architect) |
| [Personal HQ](https://github.com/Fractera/fractera-custom-item-starter) | your proactive AI agent in Telegram, born from the custom template. Page: [proactive AI agent in Telegram](https://fractera.ai/en) |
| **Sign-in** (you are here) | who came and with which roles. Page: [Next.js auth starter](https://fractera.ai/en/starters/auth) |
| [Database](https://github.com/Fractera/fractera-data-starter) | a SQLite file for every app. Page: [SQLite database starter](https://fractera.ai/en/starters/database) |
| [File storage](https://github.com/Fractera/fractera-storage-starter) | pictures, videos and documents. Page: [self-hosted file storage starter](https://fractera.ai/en/starters/file-storage) |
| [Vector store](https://github.com/Fractera/fractera-vectors-starter) | search by meaning. Page: [vector database starter](https://fractera.ai/en/starters/vector-database) |
| [Own vectors](https://github.com/Fractera/fractera-embeddings-starter) | text into numbers without a key. Page: [local embeddings starter](https://fractera.ai/en/starters/embeddings) |
| [Knowledge graph](https://github.com/Fractera/fractera-graph-lightrag-starter) | things and the links between them. Page: [LightRAG starter](https://fractera.ai/en/starters/knowledge-graph) |
| [Deep memory](https://github.com/Fractera/fractera-memory-starter) | «remember» and «remind me about». Page: [long-term memory starter](https://fractera.ai/en/starters/memory) |
| [Settings](https://github.com/Fractera/fractera-config-starter) | one screen for all your sites. Page: [multi-site settings starter](https://fractera.ai/en/starters/settings) |
| [Marketplace](https://github.com/Fractera/fractera-market-client-starter) | ready starters for your node. Page: [AI marketplace client starter](https://fractera.ai/en/starters/marketplace) |
| [Fast cache](https://github.com/Fractera/fractera-redis-cache-starter) | off: the engine is not built yet. Page: [Redis cache starter](https://fractera.ai/en/starters/cache) |
| [Payments](https://github.com/Fractera/fractera-stripe-starter) | off until you enter your Stripe keys. Page: [Stripe starter](https://fractera.ai/en/starters/payments) |

New parts are born from two templates: the [custom one](https://github.com/Fractera/fractera-custom-item-starter) for apps and the [native one](https://github.com/Fractera/fractera-native-item-starter) for services. The exact versions are in the [README of the core](https://github.com/Fractera/web4-node-starter-kit#in-the-fractera-project).

<p align="center">
  <a href="https://github.com/Fractera/fractera-auth-starter"><img src="https://raw.githubusercontent.com/Fractera/web4-node-starter-kit/main/public/video/git-star.gif" alt="Star this repository on GitHub" width="400"></a>
</p>

## For developers

The node's sign-in service: sign-in, sessions and roles for one Fractera node, and nothing else. Every element of the node asks it
who came; no other element signs people in. Since **v2.0.0** (node step 549-5) it is built on the Fractera native element template;
its doors, forms and storage did not change (the forms were moved byte for byte — the proven sign-in canon is not improved in passing).

**Two services handing out entry on one machine equal no authentication at all.** There is exactly one of these per node.

### In the Fractera project

The node's only sign-in service. Every element and the core ask it who came and with which roles, and the tab Users of this element in the core shows and changes every account of the node. Without it nobody signs in anywhere on the node.

You can change it. The code is open under the MIT license and the copy on your node is yours. The node installs this element from
this repository by the tag written in `WEB4-ITEMS-REGISTRY/web4-items.json` of the core; the core does not let you delete a built-in
element or move its address.

To change it, open it in the core (left menu, Native items, Authorization), go to Build and tell its agent in the terminal what you need.
The agent edits the element folder `WEB4-ITEMS/core/auth` and commits. The sign-in forms, the adapter and the registration are a proven canon: change them on purpose only, and prove the change on a copy of the database first. A person is deleted only by anonymization.

The change goes live when you press Deploy in Build, Deployments: the element is rebuilt beside the running one and switched over in
seconds. Other elements call its doors by address, request and answer, so a change to a door breaks every element that uses it;
that is a decision for the node owner, while a change inside the element is ordinary work. To keep your version when the node is
reinstalled, save the element to your own GitHub repository in Build, GitHub. A newer Fractera version arrives through Update, which
merges it with your commits, and the element's agent resolves a conflict.

### What it gives

| Door | Answers |
|---|---|
| `GET /api/session` | the current session, or `401` — every element asks it |
| `GET /api/session/verify` | verification of a session token, for another service |
| `GET|POST /api/auth/[...nextauth]` | the NextAuth pipeline: providers, callbacks, session, sign-out |
| `GET /api/auth/methods` | which sign-in methods this installation offers — also the node watcher's health door |
| `GET /api/auth/guest` · `POST /api/auth/guest/leave` | a guest session · its end (loopback only) |
| `GET /api/auth/architect` | a session for the architect layer, by `ARCHITECT_TOKEN` |
| `GET /api/auth/sso` · `POST /api/auth/exchange` · `GET /api/auth/ticket` | single sign-on for an element on its own domain: a one-time code, its exchange for a ticket, the ticket check |
| `GET /api/admin/users` · `PATCH|DELETE /api/admin/users/<id>` | the user list and its changes, admin only |
| `GET /api/user-count` | how many accounts exist — used to decide first run |
| `/login` · `/register` · `/signout` · `/guest-login` · `/logout` | the pages a person sees |
| `/` | the signed-in card; without a session cookie `307` to `/<default language>` |
| `/en`, `/ru` | the public home page of the element (its own sections, `app/[lang]/(publicLayer)/_data`) |
| `GET|PATCH /api/settings/design` · `POST /api/settings/changed` | the template doors of the own DESIGN-CONFIG and the design/settings signal (key `X-Settings-Key`) |

Where it lives: the forms and their root layout — `app/(auth)/`; sign-out — `app/logout/`; the doors — `app/api/{auth,session,user-count,admin}/`;
the server logic — `lib/auth/*` (NextAuth config, SQLite adapter, registration, roles), `lib/auth/db/` (the database), `lib/sso.ts`,
`lib/guest-guard.ts`, `lib/i18n/auth-strings.ts`. `proxy.ts` answers the sign-in service's own paths first (its template part would
send /login to the auth host — itself — and ask itself who came on every /api request), then hands the rest to the template proxy.
The passport is `OWN-SERVICE-PROPS/`, the node contract `NODE-CONTRACT.json`.

🛑 Single sign-on codes and tickets live in the memory of the process: a restart of this element ends them, and a person on an
element's own domain signs in again (as before v2.0.0).

### 82 languages, and they are not negotiable

`lib/i18n/auth-strings.ts` carries all 82 languages of the sign-in surface, baked into the bundle at
build time. There is no per-user request and no runtime generation: the browser language picks an
entry. Adding a language means adding one entry to `STRINGS`.

**Do not reduce this set.** A node under construction may well ship two languages; this service is
finished, and trimming a finished product is damage, not tidying.

### Storage

SQLite, one file — `DATABASE_URL` (the node gives `<node>/data/services/auth/auth.db`; without it `data/auth.db` here). The schema is executed at start — there are no migrations, and
`data/` never enters git. `better-sqlite3` is a native module: it is loaded lazily, so a machine
without a build toolchain fails at the data layer and not at startup.

### Guests: made on demand, bounded (node step 331)

`/api/auth/guest` makes a user with the role `guest` (and so does the single sign-in centre with `/api/auth/sso?…&guest=1`,
for an element on its own domain). Measured before the limits: one bare GET without a cookie added a record — a request
generator would grow the database without end. Two layers now (`lib/guest-guard.ts`):

- **Per address, in memory, before the database** — at most `ipLimit` guests from one address per `ipWindowSec` (the
  address is `cf-connecting-ip`: from outside the node is reached only through the Cloudflare tunnel). Over the limit
  no record is made: a browser with `redirectUrl` goes back without a session, a bare request gets 429. A botnet with
  many addresses passes this layer; the second one holds anyway.
- **A ceiling on guest records** — `max`; the guest who was inactive the longest is evicted in the same transaction
  that creates the new one, and their sign-in tickets end. Activity = `last_login_at`, refreshed at most every
  10 minutes when a guest's session is checked. An evicted guest's cookie no longer counts: `/api/session`, the ticket
  door and the centre check the record exists, so the visitor simply becomes a new guest.

Settings — `guest-limits.json` next to the database (`<node>/data/services/auth/`), read on the fly, no restart:

```json
{ "max": 5000, "ipLimit": 5, "ipWindowSec": 3600 }
```

No file or field — these defaults (owner's choices 2026-09-28: ceiling 5000, evict the longest inactive, the setting lives
in this service). A card for them in the core's «Authorization» section — later, by the owner's word.

`/api/auth/guest/leave` (loopback only) deletes a guest on the element's request — «Delete my account and leave».
Data an element kept for an evicted or deleted guest is not cleaned here: an element treats an unknown user id as gone.

### Applications of an app factory: one sign-in, own people per application (node step 554)

On a node of type `factory` (registry `nodeType`) every custom element born there is an **application** with its own people. The
owner's words (2026-10-21/22): «таблица пользователей должна быть для каждого приложения своя»; the choice «своя запись в каждом
приложении»; the sign-in stays one — this element. On a `project` node nothing below happens: there is one application, `node`.

| What | How |
|---|---|
| the application | an organization with `element` = the element id (`organizations.element`, unique). The factory birth creates it: `POST /api/node-users/apps { element }` (architect key, loopback), called by the core's `scripts/item-birth.mjs`. Its name in this database is the element id; the core shows the element's `short_name` (APP-CONFIG) at read time |
| an account | `users.app` — the element id, or `node` (the core, built-in elements, a single project, everybody before step 554). The same email in two applications is two accounts; inside one it is unique (`users_app_email`). A Google account — the same (`accounts.app`, `accounts_app_provider`). Membership in the application's organization is written by a database trigger (`users_554_app_member`) |
| which application a sign-in is in | the site in the final return address (`lib/auth/apps.ts`, `lib/auth/app-hosts.ts`): password — `callbackUrl` the form sends; registration — `referer` of the page; Google and email link — `callbackUrl` of the request or the `authjs.callback-url` cookie (`withRequestApp` in `/api/auth/[...nextauth]`). An element without an application organization — `node` |
| the return | `proxy.ts`: on the factory `/login` and `/register` with a return to an element site go through `/api/auth/sso` — the person comes back to the same page of that site with a **ticket** on it, never to the project's home page |
| who is admitted where | `/api/session` and `verify` (the zone cookie every element asks) admit only `node` accounts; an application person lives by the ticket of their site. `/api/auth/sso` gives a code to a site only for its own people, a `node` architect (over all applications) or a `node` guest |
| the first architect | only the first `node` account; the first person of an application is a plain `user` |

Not built: an owner of an application managing their own people, moving people between applications, guests of an application (a guest
stays `node`). Proof — `/code` `completed-steps/554-*.md`.

### Element admins (step 778)

The owner, 2026-11-17: «elementAdmin001…elementAdmin980 … во всех проектах могут быть одинаковыми изначально создать и жёстко пришить использовать только эти названия»; «При рождении элемента просим ввести e-mail и пароль».

**The roles.** One fixed family `elementAdmin001` … `elementAdmin980`, the same in every Fractera project, never generated per node:
`/^elementAdmin(\d{3})$/` with 1 ≤ n ≤ 980 (`lib/element-admin-role.ts`, the core's rule written again). They are not in `ALL_ROLES`
(role pickers read those 15). They are stored, validated and returned wherever roles are: `/api/session`, the users list and its role
filter, PATCH of roles (`/api/admin/users/<id>`, `/api/users/<id>`), the batch of the users tab.

**The doors** — the architect key `x-architect-token`, loopback only, the actor in `x-node-actor` and `x-node-actor-roles`, like the
other `/api/node-users` doors:

| Door | What |
|---|---|
| `POST /api/node-users/element-admin { email, password?, role }` | the e-mail has a `node` account (any case) — the role is added, the password is **never** touched → `{ ok, created: false, id }`; no account — the password is required → a password account with roles `[user, role]` → `{ ok, created: true, id }` |
| `POST /api/node-users { email, password, roles[] }` | a new `node` password account; the e-mail taken (any case) → 409 |
| `PUT /api/node-users/<id>/password { password }` | a new password; the sessions on tickets of that person end |
| `POST /api/node-users/strip-role { role }` | one element-admin role off every account → `{ ok, count }` (an account left with no role keeps `user`) |

**The counterweight.** Only an actor holding `architect` calls `element-admin`, `password` and `strip-role`, grants or removes any
element-admin role (PATCH, the batch), or creates an account holding one — otherwise 403 with `requires: ["architect"]`. Nobody sets
their own password here. A password is 8–200 characters. Every change is written by the database triggers into the role history and
`user_log` (sources `element-admin`, `users-tab`); a password never appears in a log, the journal, an answer or an error — the log says
only that it changed.

**Proven by** `npm run test:element-admins`: a production build into `.next-t778` (removed after) on a fresh database, the real doors over
HTTP, sign-in through the real NextAuth form, `/api/session` by the real cookie; negative controls for every rule.

### Where it came from

Moved out of `ai-workspace/services/auth` on 2026-09-20 (step 257-1). Ported onto the native element template
`fractera-native-item-starter` v0.1.15 on 2026-10-21 (node step 549-5): same doors, same forms, same database, same 82 languages.

### The contract a replacement must keep

- `OWN-SERVICE-PROPS/` — the passport, the element's main door (`GET /api/own-service-props`); `NODE-CONTRACT.json` — what the node needs to install it.
- The port comes from the `PORT` environment variable.
- `GET /api/health` answers 200 without a session.
- Sign-in only through the node's auth element; stored data only through the node's data element.
- Public pages stay static.

A repository that does not keep this contract is refused; the node does not bend to it.

### Run on its own

```
npm install
npm run build
PORT=24683 node .next/standalone/server.js
```

License: MIT.

### Callers — who calls, whose key pays, whose history (core step 920)

Every element of the node may call this element's doors. Three things are the same in every native element; everything else — the
request, the settings, the provider — is its own. Keep this section when you rewrite the README, and name your integrations in it.

1. **Who calls** — from the key in `X-Node-Key`, never from the request: `nodeCaller()` (`lib/node-key.ts`) gives `{ kind: "node" }` or
   `{ kind: "element", id }`. An «element id» in a body is never trusted.
2. **Whose key pays** — the card (`OWN-SERVICE-PROPS/A2A-CARD.json`) says it: an integration of `process`
   (`{ kind: "integration", what, service, env, docs, keys, payer, fallback }`) and, on every door that pays, `spends: ["<ENV NAME>"]`.
   `payer: "caller"` — each caller pays with its own key, typed once by its person in the window «on behalf of» that element; without
   one — `412 no_caller_key` with the window's command, or (`fallback: "owner-for-project"`) the owner's key for a caller of the same
   project. `payer: "owner"` — the owner pays, for the project's own callers only. A caller of another owner never runs on the owner's
   key: provider licences forbid passing it on (Exa's terms, https://exa.ai/terms, 1.1 and 4.2(e)).
3. **The request** — this element's own input, as the card's `input` example shows.

Always also: the cost of the call in every answer; history and memory belong to the caller and another caller never reads them; one
line of the node's ledger per paid call (`lib/usage-ledger.cjs`) — for whom and whose key paid, never the key. Optional: the caller's own
settings (not secret) through a door of yours. How to build it — the skill `serve-callers` and `lib/callers/callers.mjs` (`paidCall`); the core checks the card on
`describe:publish` (`npm run check:passport`), and `npm run check:callers` (in the prebuild) checks the code: the key has one reader,
the card and the code agree, a door's outside call is paid through `paidCall` or marked `@owner-call` / `@free-call` with its reason. The code that calls a provider holds the key it calls with: advise a separate key for
every native element.

