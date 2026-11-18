# Guardian Bot

A multi-server Discord security bot: anti-nuke, anti-raid, anti-spam,
anti-ping, warnings with auto-escalation, full-guild snapshots/rollback,
a button-driven ticket system with transcripts, an Appy-style application
system, and per-server configuration - all backed by SQLite.

## Requirements

- Rust **1.75+**
- A Discord application + bot token

No system SQLite needed: `rusqlite` is built with the `bundled` feature, so
the database engine compiles in.

## Setup

```bash
cp .env.example .env      # DISCORD_TOKEN is the only required value
cd rust
cargo build --release
./target/release/guardian-bot
```

Enable both privileged intents on the bot in the Discord Developer Portal -
**Server Members** and **Message Content**. The bot requests `GUILD_MEMBERS`
and `MESSAGE_CONTENT`, and the gateway refuses the connection without them.

Slash commands are registered **globally** at startup, from the bot's own
`ready` handler - there's no separate registration step. They're available in
every server the bot is in; propagation to brand-new servers can take up to
~1h.

Sharding is automatic (`start_autosharded`), so there's nothing extra to run
as the bot grows; every shard lives in the one process.

### Deploying updates

[`deploy.sh`](deploy.sh) pulls, builds, and restarts in one go:

```bash
./deploy.sh            # pull, build, restart
./deploy.sh restart    # build and restart, no pull
./deploy.sh start      # start only if it isn't already running
./deploy.sh stop
./deploy.sh status     # running? on which commit?
./deploy.sh logs       # tail -f
```

It builds *before* stopping anything, so a commit that doesn't compile
leaves the running bot alone rather than taking it down with nothing to put
back. It refuses to run on a dirty working tree, retries the pull with
backoff, and stops the bot with SIGTERM, escalating to SIGKILL only if it
hasn't exited within 15 seconds. It also re-execs itself when a pull changes
the script, so a fix to `deploy.sh` applies to the run that fetched it.

**Run it as root.** It sorts out privileges on its own: git and cargo run as
whoever owns the checkout, so a root-driven deploy leaves no root-owned files
behind, and `systemctl` runs as root without reaching for `sudo`. Running it
as the service account works too, though with a systemd unit installed that
account then needs to be able to run `systemctl` itself.

Without systemd it manages the process itself, writing `guardian-bot.pid`
and appending to `guardian-bot.log` (both git-ignored). If a systemd unit
named `guardian-bot` is installed it defers to `systemctl` instead, so the
two never fight over the same process. A minimal unit:

```ini
[Unit]
Description=Guardian Bot
After=network-online.target

[Service]
WorkingDirectory=/opt/Security-Bot
ExecStart=/opt/Security-Bot/rust/target/release/guardian-bot
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

No `KillSignal` override is needed: the bot handles SIGTERM (systemd's
default) as well as SIGINT, and disconnects its shards cleanly on either.

### Duplicate cleanup on restart

After posting its panels and boards at boot, the bot clears any earlier copies
of them it left behind, so each channel ends up with exactly one.

It removes **only its own panels and boards**, identified by the custom ids on
their own buttons (or, for chain-of-command boards, which carry no buttons, by
the board's title in a message the bot posted in that board's channel).
Everything else in those channels is left alone. The channels are not wiped:
doing that on every restart would take staff conversation and pins with it,
irreversibly, to solve a problem that only concerns the bot's own messages.

### Per-server setup

In each server, a bot/server owner runs:

```
/setup quick
```

This auto-creates a working **Muted** role (with send/speak denied on every
existing channel) plus a private **Guardian** category with `#mod-logs`,
`#mod-alerts`, and `#message-logs` channels, and wires them all up -
no manual role/channel creation or ID-copying required. Pass
`mod_role:@YourStaffRole` to set the mod role at the same time, or set it
after with `/setup roles mod_role:@YourStaffRole`. Running `/setup quick`
again reuses whatever it already created instead of duplicating it.

### Server logs (ProBot-style)

```
/setup logs [mod_role:@Staff]
```

Creates a private **Logs** category with one channel per log type, each
named `🗃️│<type>-log`, and routes every log there. The embeds follow ProBot's
layout: the member as author, a bold emoji headline, detail fields (old/new
values, responsible moderator, reason), and the server name in the footer.
The log types follow [ProBot's list](https://docs.probot.io/docs/modules/logs):

| Group | Channels |
|---|---|
| Members | `ban-log`, `unban-log`, `join-log`, `leave-log`, `kick-log`, `timeout-log` |
| Voice | `voice-join-log`, `voice-leave-log`, `voice-move-log`, `voice-disconnect-log`, `voice-switch-log`, `voice-state-log` |
| Channels | `channel-create-log`, `channel-delete-log`, `channel-update-log`, `channel-permissions-log` |
| Roles | `role-create-log`, `role-delete-log`, `role-update-log`, `role-given-log`, `role-removed-log` |
| Messages | `message-delete-log`, `message-edit-log` |
| Server | `mod-command-log`, `invite-log`, `server-update-log`, `nickname-log` |

Running it again reuses existing channels (matched by name) instead of
duplicating them. The bot needs **Manage Channels** and **View Audit Log**.
The code is in `rust/src/systems/server_logs.rs`.

Other subcommands: `/setup view` (show current config), `/setup roles`,
`/setup channels`, `/setup whitelist` (anti-nuke immunity), `/setup
failsafe` (roles targeted by `!failsafe`).

## Configuration

Behavioral thresholds (spam/raid/nuke detection, rate limits, warn
escalation) have bot-wide defaults set via environment variables - see
[`.env.example`](.env.example) for the full list, all optional with
sensible defaults. Each server can override any of them for itself with
`/config antinuke|antiraid|antispam|moderation`, switch anti-nuke,
anti-raid, anti-spam and anti-ping on or off with `/config module`, and go
back to the defaults with `/config reset`. Overrides are stored in that
server's settings row only.

Per-server identity settings (mod role, mute role, log channels, anti-nuke
whitelist, failsafe roles) are configured live with `/setup` in each server
and stored in SQLite - they do **not** come from `.env`, so one server's
configuration never leaks into another's. Detection state (spam counters,
join velocity, nuke-response tracking) is tracked per guild in memory, so
activity in one server never trips detection in another; those windows are
seconds long, so losing them on a restart is fine by design. Mod rate
limits and active lockdown state (raid/panic) are also per guild **and**
persisted to SQLite, so a restart mid-lockdown or mid-rate-limit-window
doesn't silently drop protection or reset a mod's daily limits - see
`recover_lockdown()`/`recover_mutes()`, run per guild as each one arrives
(`guild_create`) in
`rust/src/main.rs`.

### Owner override

`BOT_OWNER_IDS` (comma-separated; `BOT_OWNER_ID` singular also still works
and is merged in) is always fully trusted: immune to anti-nuke, rate
limits, and every permission guard. It also unlocks hidden, non-slash
owner commands (`!failsafe`, `!restore`, `!snapshot`, `!snapshots`,
`!rollback`, `!ownerhelp`) usable only via plain messages from one of
those accounts. Falls back to a hardcoded default ID if unset. Every
invocation of a hidden owner command is written to the local
`security_log.jsonl` forensic trail regardless of outcome.

## Commands

| Tier | Commands |
|------|----------|
| 🌐 Everyone | `/help` `/limits` |
| 🛡️ Moderator | `/mute` `/unmute` `/kick` `/ban` `/unban` `/purge` `/lockdown` `/warn` `/warnings` `/clearwarns` |
| 🔒 Server owner / bot owner | `/panic` (toggles lockdown on/off) `/setup` `/police` `/config` `/status` `/antiping` `/nuketest` |
| 🔑 Bot owner only | `/servers` `/leave` |
| 👑 Server owner only | `!backup` |

`/tickets`, `/applications` and `/chainofcommand` are switched off: their
code is still here, but they aren't registered with Discord. To bring one
back, take its name out of `DISABLED` in `rust/src/commands/definitions.rs`.
Panels and boards already posted keep working.

Bot owners (`BOT_OWNER_IDS`) can run every command except `!backup` in every server, with no
roles or server permissions. Moderation commands also let them act on
whitelisted users and on people ranked above them. The only limits left are
Discord's: nobody can action the server owner, and the bot can't touch
anyone whose top role is above its own.

### Backups

`!backup` works like Xenon's backups. It's a text command, not a slash
command: type it in any channel. Only the server's owner can use it; anyone
else, bot owners included, gets a refusal. `!backup` on its own lists the
commands.

- `!backup create` saves the server's name, icon and settings, its roles,
  channels with their permission overwrites, emojis, bans, and each member's
  roles and nickname. It replies with an ID.
- The backup belongs to you, not the server. `!backup load <id>` restores
  it into any server you own, so it also clones servers.
- A load asks you to confirm first and shows what it's about to delete.
  Every part switched on is rebuilt from scratch, nothing already there is
  kept or matched up: `roles` deletes every role the bot can manage and
  recreates the backup's, `channels` deletes every channel (the one you ran
  the load from goes last, and the report then comes by DM) and recreates
  the backup's, `emojis` replaces all emojis, and `messages` replays every
  saved message. Existing roles and channels are never matched or reused:
  `delete_roles` / `delete_channels` also delete every one of them, even on
  their own. Messages and member roles only come back alongside `channels` /
  `roles`, since they go into the freshly created ones.
- Options go after the ID as `name` (meaning true), `name=true` or
  `name=false`, e.g. `!backup load abc123 roles channels messages dm_invite`.
  `delete_roles`, `delete_channels` and `ban_members` default on; `roles`,
  `channels`, `settings`, `emojis`, `bans`, `members`, `messages` and
  `dm_invite` default off. So a bare `!backup load <id>` deletes every role
  and channel and bans everyone, and recreates nothing; add `roles channels`
  (and anything else) to restore the backup. An unknown option is refused rather than
  ignored. `dm_invite` DMs every saved member who
  isn't in the server a 7-day invite, one a second; it never runs unless you
  set it to `true`. It only reaches people who still share a server with the
  bot and have DMs open.
- `ban_members` (on by default) bans everyone currently in the server before the member
  and invite steps. Bots, the server owner, bot owners and whoever ran the
  load are left alone, and nobody is DMed for being banned. Add
  `dm_invite` to invite the backup's members back afterwards: a banned
  person can't use an invite, so the bans this load made on people it is
  inviting are lifted first. Anyone who no longer shares a server with the bot
  can't be DMed and stays banned. Turn it off with `ban_members=false`.
- A load runs as much as it can at the same time: deletes, bans (200 per
  request), emojis, then roles, then channels (categories, then their
  children), then settings, messages and member roles together. Order and
  parents are set in one request each. Discord's rate limits still apply, so
  the slow parts are messages (a webhook posts about 5 every 2 seconds, one
  channel at a time but several channels at once) and invite DMs (4 at a time).
- `!wipe` resets the server to a blank slate: it bans every member and
  deletes every role and channel, with nothing recreated and no backup taken
  first. It asks the owner to confirm with a **Wipe the server** button (only
  the person who ran it can press it, 60s) before doing anything; the bot-owner
  gate and keeping the command name secret are the rest of the protection. Bots, the server owner,
  bot owners and whoever ran it are not banned. **Bot owner only** (unlike
  `!backup`, which is server-owner only). It is its own `!` command, not a
  `!backup` subcommand, and its name is read from `backup_wipe_command.txt` at
  the repo root, so you can rename it - or set it to a word only you know - by
  editing that file and restarting; it defaults to `wipe` (so `!wipe`). The
  file is created for you with the default on first run if it doesn't exist.
  Run bare (`!wipe`) it wipes the server it's sent in; `!wipe <server id>`
  wipes that server from anywhere, including a DM or another server, and leaves
  the channel you ran it from alone. Guild IDs listed in `WIPE_BLACKLIST` in
  `.env` are immune for everyone, bot owners included - not just to `!wipe` but
  to every destructive command (a wipe-style `!backup load`, `!rollback`, and
  `!failsafe`) - a safety net against a mistyped or careless purge. The GWPD
  server (`1561145119384535062`) is always on that list, baked in rather than
  env-controlled, since it's the operator's own server rather than just one
  the bot happens to be in.
- `!backup cancel` stops a load after the current step.
- `!backup list`, `!backup info <id>` and `!backup delete <id>` manage your backups. You can keep up
  to 25 manual backups.
- `!backup interval on 24` backs the server up on a schedule (every 6 to
  168 hours); `!backup interval off` stops it and `!backup interval` shows it. Each one replaces the last, and the
  schedule stops if the server changes owner.
- Backups also keep the last 250 messages in each text channel.
  `messages` on a load replays them through a temporary webhook, under
  each author's name and avatar and with the original date underneath. All
  of them are posted, even into a channel that already has them, so use it
  with `channels` on (fresh channels) unless you want copies. Nobody is
  pinged, pins are re-pinned, and reactions and threads
  aren't restored. Attachments come back as links, which Discord expires
  after about a day. A webhook posts about 5 messages every 2 seconds, so a
  big server takes a while.

## Security systems

- **Anti-nuke** - watches the audit log for channel/role mass-delete or
  mass-create, ban/kick floods, webhook abuse, dangerous permission
  escalation, unauthorized bot adds, and mass emoji/sticker deletion.
  Responders strip dangerous roles and ban (or kick, or de-perm) the
  executor.
  On top of the per-category limits there is one shared counter
  (`NUKE_TOTAL_THRESHOLD`, default 3) fed by every destructive action. Without
  it, an attacker could stay just under each individual threshold and rack up
  more than twenty actions across categories before anything fired. The shared
  counter caps the total no matter how the actions are mixed. Set it to `0` to
  turn the aggregate check off and fall back to per-category limits only.

  Detection is deliberately front-loaded: counting is a plain in-memory
  operation done before any network call, so the response fires on the
  earliest audit-log entry that crosses the line rather than one HTTP round
  trip later. Only one response runs per user at a time, so entries still
  arriving from actions already performed cannot start a second overlapping
  run.

  The response is ordered around one question: what actually stops them? That
  is the ban, so it is the first request made and nothing queues in front of
  it. Stripping roles and kicking are fallbacks for when the ban is refused,
  and the alerts come last. The whitelist re-check in front of the ban is
  settled from ids alone whenever it can be, which is any time the server
  whitelists no *roles*, so in that common case the ban goes out with no
  preceding round trip at all.

  What this cannot do is undo an action that already happened. Anti-nuke reads
  the audit log, so it is inherently reactive: a bot issuing deletes in
  parallel will have issued several before Discord emits the first entry. The
  above minimises what lands after the threshold is crossed. If you want a
  hard ceiling instead of a fast reaction, the lever is permissions - keep
  Manage Channels, Manage Roles and Ban Members off anyone who is not
  whitelisted, so the actions cannot start.

  Anti-nuke never locks the whole server down on its own. It acts on the
  account responsible and leaves everyone else working; `/panic` is there when
  a human decides a server-wide lock is warranted.
- **Anti-raid** - join-velocity detection with a timed lockdown, plus
  optional quarantine (kick) of brand-new accounts joining during
  lockdown.
- **Server-wide lockdown** (`/panic`, and the automatic raid lock) - takes
  away every way of talking, not just Send Messages: threads have their own
  permission, so denying Send Messages alone leaves every existing thread
  writable. Send Messages, Send Messages in Threads, and both Create Thread
  permissions all go together, across text, announcement, forum, voice and
  stage channels. An explicit *allow* on another role's overwrite out-ranks
  @everyone's deny, so those are stripped too and handed back on lift.
  Members with Administrator still bypass channel overwrites; that is
  Discord's own rule, and it is what keeps the owner able to act.

  Lifting restores **only what the lock actually changed**. Each edit is
  recorded when the lock goes on, so a channel that was already read-only
  beforehand is never recorded and never reopened, and a permission an admin
  changed while the lock was active is left alone. A lockdown that predates
  this record (written by an older build) falls back to clearing the
  permissions everywhere, which is the old behaviour.
- **Anti-spam** - message flooding, duplicate flooding, mass mentions,
  invite links, and scam/phishing/IP-grabber links.
- **Anti-ping** - configurable per-server protection for staff/VIPs from
  being pinged, with warn/mute/timeout responses (`/antiping`).
- **Snapshots & rollback** - periodic full-guild snapshots (roles + role
  membership, channels + permission overwrites). `!rollback` is a full,
  destructive restore to exactly match the latest snapshot: deletes any
  role/channel not in it, corrects permissions/overwrites that drifted on
  everything else, and re-syncs role membership (adds *and* removes
  members to match). Requires a ✅ reaction to confirm before it touches
  anything, since it will delete anything created since the snapshot was
  taken - legitimate or not.
- **Failsafe** - `!failsafe` backs up and deletes the roles configured
  via `/setup failsafe` for that server and kicks every bot; `!restore`
  rebuilds them (permissions, position, channel access, members) from
  that backup.

## Ticket system

A button-driven ticket panel: one embed with a button per ticket type,
each type routing to its own log/transcript channel.

**Configuring it:**

- `/tickets addtype key:<id> label:<text> emoji:<emoji> log_channel:<#channel>` - add or update a type
- `/tickets removetype key:<id>`
- `/tickets listtypes`
- `/tickets category category:<#category>` - where new ticket channels get created (auto-creates a "Tickets" category on first use if you never set one)
- `/tickets panel [channel]` - post the panel, or refresh it in place if one's already posted

**The flow, end to end:**

1. A user clicks a type button on the panel → gets a short modal ("Briefly
   describe your issue").
2. Submitting it creates a private channel under the ticket category,
   visible only to them, the configured mod role, and the bot. A welcome
   embed posts with their reason and **Claim**/**Close Ticket** buttons.
   One open ticket per user per type is enforced - clicking again just
   points them at their existing one.
3. **Claim** (staff only) marks who's handling it and updates the status
   field on the welcome embed.
4. **Close** (staff or the ticket opener) generates a full HTML transcript
   of the channel (dark-themed, styled to resemble Discord itself),
   posts it - along with a summary embed (opener, closer, claimer,
   duration, reason) - to that ticket type's configured log channel, then
   deletes the channel a few seconds later.

**Zero-touch setup for this specific deployment:** if `GUILD_ID` is set in
`.env`, the exact panel channel and five ticket types (Report Player,
General Support, Ban Appeals, Staff Reports, Police Reports - each with
its own log channel) requested for this bot are seeded automatically on
first boot, and the panel is posted automatically once it's up - no
commands needed. This seed only ever runs once, only for that one guild,
and never overwrites an existing configuration; every other server (or
this one, to reconfigure) uses the `/tickets` commands above.

## Application system

An Appy-style application system: a panel with an **Apply** button per
application type, a DM interview the applicant fills in, and a staff review
step with **Accept**/**Deny** that grants roles on acceptance.

**Panels group by channel:** applications that share a panel channel are
rendered as **one embed with a button per application** rather than one embed
each, laid out like the ticket panel: plain labels, wrapped into rows of five.
Closed applications stay on the panel, greyed out and marked closed, rather
than vanishing.

To put every application on one panel, run
`/applications setpanelchannel key:all channel:#your-channel`. It moves them
all, deletes the panels left behind in the channels they came from, and posts
the combined one. So the two family applications (Gambino + Colombo, which share
a channel) appear as a single panel with two buttons, while Staff and GWPD
each get their own single-button panel. `/applications panel key:<key>`
posts/refreshes the whole panel for that application's channel.

**Configuring it** (`/applications`, bot/server owner only):

- `/applications open key:<key|all>` / `close key:<key|all>` - open or close applications to control intake; the shared panel's buttons and embed update live to reflect each application's state
- `/applications list` - show every configured application, its open/closed state, panel/review channels, accepted roles, and question count
- `/applications panel key:<key> [channel]` - post or refresh the panel for this application's channel (combined if the channel hosts more than one application)
- `/applications setreview key:<key> channel:<#channel>` - where submitted applications go for staff review
- `/applications setpanelchannel key:<key> channel:<#channel>` - where the Apply button panel is posted
- `/applications addrole key:<key> role:<@role>` / `removerole` - roles granted on acceptance
- `/applications setquestions key:<key> questions:<q1|q2|q3>` - replace an application's questions, in order, separated by `|`

**The flow, end to end:**

1. An applicant clicks **Apply** on a panel. The bot DMs them a
   `{label} Application` intro that says to type **cancel** to stop, then
   asks the questions one at a time, each a plain "Question n of total"
   embed that is never edited afterwards, waiting for a reply to each - no
   limit on the number of questions, and image/file-only answers are
   captured too. There's a per-question timeout (10 min); typing
   **cancel** stops it. If their DMs are closed
   they get a clear ephemeral note telling them to open DMs and retry;
   only one in-progress interview per user at a time.
2. When the last question is answered, the completed application is posted
   to that type's review channel as an orange-barred embed titled
   `{username}'s '{Label} Application' Application Submitted`, with the
   applicant's avatar as a thumbnail, every question numbered in order, and
   a **Submission stats** field (user id, username, mention, interview
   duration, when they joined the guild, and when they submitted). Staff
   get four buttons: **Accept**, **Deny**, **Accept with reason**, and
   **Deny with reason**. The applicant gets a confirmation in their DMs.
3. **Accept** (staff, or on `gwpd`/`gambino`/`colombo` anyone already
   holding one of that app's accepted roles) grants the application's
   configured roles to the applicant right away, marks the embed green,
   retires the buttons, and DMs the applicant. **Accept with reason** does
   the same after a short modal for an optional note shared with the
   applicant.
4. Once decided, the application **leaves the review channel** and is filed in
   that application's accepted or denied channel, carrying the reason and who
   decided it. So the review channel only ever holds what still needs a
   decision. Set those with `/applications setoutcome key:<k> accepted:#x
   denied:#y`; without them, or if filing fails, the application stays put and
   is simply marked, since a decided application in the wrong channel beats one
   that has vanished.
5. **Deny** (same reviewers as Accept) denies right away with no reason,
   marks the embed red, retires the buttons, and DMs the applicant.
   **Deny with reason** opens a short modal for an optional reason first,
   then DMs the applicant with it.

**Peer review:** on the police and crime-family applications (`gwpd`,
`gambino`, `colombo`), existing members - anyone already holding one of
that app's own accepted roles, not just staff with the mod role - can
review new applications for that same app. Staff applications still
require the mod role.

Reading applicants' DM replies requires the **Direct Messages** gateway
intent (added alongside the existing Message Content intent), so no extra
Developer Portal toggle beyond what the bot already needs.

**Opening and closing:** each application can be opened or closed with
`/applications open`/`close` (pass `all` to do every application at once).
While closed, that application's button on the panel is disabled and
relabelled (on a combined panel only that one button changes; the others
stay active); if someone still manages to click a stale button, the
submission is refused. Reopening re-enables it. New applications default
to open.

**Zero-touch setup for this specific deployment:** if `GUILD_ID` is set,
four applications are seeded automatically on first boot and their panels
are posted once the bot is up, with zero commands required:

| Key | Panel channel | Review channel | Roles on accept | Questions |
|-----|---------------|----------------|-----------------|-----------|
| `gambino` | family panel | Gambino reviews | 3 roles | 7 |
| `colombo` | family panel (same as Gambino) | Colombo reviews | 3 roles | 7 |
| `staff` | staff panel | staff reviews | 1 role | 6 |
| `gwpd` | police panel | GWPD reviews | 3 roles | 14 |

The police application was `nypd` (NYPD) until the department became the
GWPD. A saved `nypd` application is renamed to `gwpd` on boot, keeping its
place, questions, roles and channels, and buttons on applications submitted
before the rename keep working.

**The GWPD server** (`1561145119384535062`) is set up by its own id, not by
`GUILD_ID`, and gets the GWPD and Staff applications, each on its own panel,
and a ticket panel:

| What | Channel |
|------|---------|
| GWPD application panel | `1561145645295865997` |
| Staff application panel | `1561145643370815608` |
| Pending GWPD applications | `1561145698274119790` |
| Pending Staff applications | `1561145699423227924` |
| Ticket panel | `1561145649196572752` |

Accepting a GWPD application gives five roles (`1561145546926989353`,
`1561145545848782938`, `1561145541184987199`, `1561145530132996128`,
`1561145537481285754`); accepting a Staff one gives `1561145522436177921`.
Decided applications stay in their pending channel: the embed turns green or
red with an Outcome line, and the buttons are retired. The Staff application uses
the same 14 staff questions as the wasteland server, with no age or
time-in-server requirement. (The panel was first put
in `1561145643370815608`; a server set up before the move has it moved over
and the old panel deleted on boot.)

Its ticket panel has Report Player, Staff Report, Police Report (the
wasteland panel's "Faction Report"), General Support and Ban Appeal. Staff
reports are given only to role `1561441031738761236`, not the mod role, and
are confidential: the channel name and topic don't name the reporter, the
security log leaves out who opened one and why it closed, and message logging
doesn't copy what's said in it. The other types fall back to the server's mod
role.

Nobody can review their own application, anywhere. If a pending channel ever
also holds an Apply panel (applicants can see it), only the bot owner, the
server owner, Administrators, staff (the mod role) and holders of the
application's accepted roles can Accept or Deny there. No ticket log channel or
category is set there yet.

Because Gambino and Colombo share the family panel channel, they post as a
single combined panel with two buttons. On boot the bot reconciles any
leftover separate/duplicate panels in a shared channel down to one combined
message, so upgrading from the earlier one-embed-per-app layout cleans
itself up.

Each panel's description is a **REQUIREMENTS** block whose age and
member-time minimums are per-application (`app.minAge` / `app.minMemberTime`,
display-only): Staff is age 15 / member 2 weeks, the crime families are age
14 / member 3 days, and GWPD is age 14 / member 1 week. These are seeded on
a fresh install and backfilled once onto an already-seeded home guild.

As with tickets, this seed runs once, only for that one guild, and never
overwrites an existing configuration; anything else uses `/applications`.

## Police manual

`/police manual setup [channel]` (bot/server owner only) posts a single
static embed, the officer guide & procedures reference, to a channel
(defaults to the channel the command was run in). It's one continuous
orange-barred sheet covering officer conduct, use of force, traffic stops,
vehicle pursuits, felony stops, hostage situations, active shooter
response, and arrest procedures, ending in a final-notes reminder. Nothing
about it is per-guild configurable beyond where it's posted - re-run the
command to post an updated copy or move it to a different channel.

## Chain of command

Auto-updating embeds listing a role hierarchy, each role mentioned next to
whoever currently holds it (or `(none)`). A server can have more than one
independent **board** - each identified by a `key` (defaults to `default`),
posted to its own channel. A board can optionally be split into labeled
**groups** (e.g. "Ranks" then "Sub Classes") that render as sub-headers
within the same embed.

- `/chainofcommand setroles roles:<@role1 @role2 ...> [key]` (bot/server
  owner only) - replace a board's whole list with one flat, unlabeled
  group; role order is mentioned or by ID, space- or comma-separated
- `/chainofcommand setgroup label:<label> roles:<...> [key]` - add or
  replace one labeled group within a board, keeping any other groups
- `/chainofcommand removegroup label:<label> [key]` - remove a group
- `/chainofcommand setup [channel] [title] [key]` - post the board
  (defaults to the channel the command was run in); re-run pointed at a
  different channel to move it
- `/chainofcommand refresh [key]` - force an immediate re-render
- `/chainofcommand view [key]` - show a board's configured channel and groups
- `/chainofcommand list` - list every board configured for the server

Once posted, each board keeps itself in sync: any time a member gains or
loses one of its tracked roles, or a holder leaves the server, it's
re-rendered within a few seconds (multiple changes in quick succession
collapse into a single re-render per board). Boards also refresh once per
guild on bot startup, in case roles changed while it was offline. Role
mentions resolve live, so a role rename shows up automatically without
needing a refresh.

The home guild (`GUILD_ID`) is seeded with two boards out of the box: the
original 9-role `default` board, and a `police` board (its own channel,
split into "Ranks" and "Sub Classes" groups) - both one-time seeds that
never overwrite a later manual change.

## Data

Runtime state (guild settings, anti-ping config, warnings, muted-role
stashes, snapshots, failsafe backups, `!backup` backups and schedules, ticket config, open-ticket tracking,
application config) lives in `guardian.db`, a SQLite database (via
`rusqlite`, WAL mode) created automatically on first boot. Legacy
JSON files (`antiping.json`, `mutedroles.json`, `warnings.json`, etc.) are
imported into it once if present, then no longer used. All of these are
git-ignored - they're state, not source. A `security_log.jsonl` forensic
trail is also appended locally for every security event, so it survives a
wiped log channel.

## Code layout

The crate lives in [`rust/`](rust/) (serenity + tokio + rusqlite), with
`src/main.rs` as the entry point: the `EventHandler`, boot sequence, and
background timers. The rest is split by responsibility:

- `src/common/` - low-level shared pieces: env config and constants
  (`config`), SQLite persistence and the forensic log (`db`), the client
  (`client`), embed/logging helpers (`embeds`), permission checks
  (`permissions`), and cached-guild snapshots (`guildinfo`)
- `src/state/` - per-guild config get/set (and the one-time home-guild seed
  migrations) for each persisted table: guild settings, mod rate limits,
  lockdown, anti-ping, muted-role stash, warnings, tickets, applications,
  chain of command
- `src/systems/` - feature logic: mute/unmute, anti-spam, anti-ping,
  anti-raid, anti-nuke, snapshot/rollback, failsafe, message logging, hidden
  owner commands, `/setup` helpers, the ticket system, the application
  system, the police manual, and the chain-of-command boards
- `src/commands/` - slash-command definitions (`definitions`) and the
  `/`-command dispatch (`handler`)

`src/common/guildinfo.rs` exists because serenity's cache hands back a guard
that cannot be held across an `.await`; anything that needs role positions or
permissions *and* makes API calls copies what it needs out of the cache first
via `GuildInfo`.

State files resolve relative to the crate's parent directory (the repo root),
so `guardian.db` and friends sit alongside this README rather than inside
`rust/`. Those paths are baked in at compile time, which means the binary
writes to the same place no matter which directory you launch it from. If you
copy the binary to a machine that doesn't have the repo at the same path, set
`GUARDIAN_DB_FILE` explicitly, or just rebuild on the target.

## Development

```bash
cd rust
cargo check --all-targets   # type check
cargo clippy --all-targets  # lints - currently clean
cargo test                  # unit tests
cargo build --release
```

GitHub Actions (`.github/workflows/ci.yml`) runs check, clippy (with warnings
denied), tests, and a release build on every push/PR.

**What's covered by automated tests vs. only by manual testing:** the tests
cover the anti-nuke counter logic (that a category-rotating attack trips the
shared aggregate counter, and that a single-category burst still trips its
own) and the police-manual text, which is asserted to be exactly 3667 UTF-16
units and therefore under Discord's 4096 embed-description limit.

Anything requiring a live gateway connection is not covered, and has only
been exercised by hand: the actual anti-nuke/anti-raid/anti-spam detection
firing against real Discord events, role/channel snapshot-and-restore,
mute-role stashing, the whole ticket flow, and the whole application flow
(Apply button, DM interview, staff accept/deny, role granting). Treat this
bot as reviewed-and-tested-where-practical, not as verified against live
abuse scenarios at scale.
