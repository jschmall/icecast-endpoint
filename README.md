# Icecast Endpoint

Streams your recorded calls live to an Icecast server, such as a
[Broadcastify](https://www.broadcastify.com) feed. It's a plugin for
[Trunk Recorder Pro](https://github.com/TrunkRecorder/trunk-recorder-pro).

Each feed is one continuous audio stream, like a scanner's speaker output. Calls
play as they're recorded, and there's silence between them. You choose which
systems and talkgroups each feed plays. A feed can also be stereo, with
talkgroups panned left and right so two calls can be heard at once.

> This plugin is for Broadcastify's **live audio feeds**. To upload individual
> calls to **Broadcastify Calls**, use the
> [Broadcastify plugin](https://github.com/TrunkRecorder/trunk-plugin-broadcastify) instead.

## What you need

- Trunk Recorder Pro v0.4.0 or later.
- Somewhere to stream to, either:
  - a Broadcastify feed: your Broadcastify username and password are enough,
    or copy the feed's server, port, mount and source password from its
    **Technical** tab; or
  - any Icecast mount: its server, port, mount and source password.

Nothing else to install. The MP3 encoder is built in.

This plugin 0.6.1 and later needs Trunk Recorder Pro 0.6.0 or later. On Trunk
Recorder Pro 0.5.x, use the plugin's 0.6.0.

## Getting started

1. **Install the plugin.** In the recorder, open **Plugins**, choose the
   **Install & settings** tab, find **Icecast Endpoint** under **Find
   plugins**, and press **Install**. It's installed off, and the recorder takes
   you to its card in **Setup**, on the **Plugins** tab. From a terminal:
   `trunk-pro plugin install icecast-endpoint`.
   (Or download the build for your computer from the
   [releases page](https://github.com/jschmall/icecast-endpoint/releases),
   unpack it, press **Add from a file…** on the Plugins page and choose the
   `icecast-endpoint` program. The store doesn't update a copy added this way.)
2. **Turn it on**, and start recording. With no feeds yet, its card says
   **No feeds yet**; that's expected.
3. **Add a feed.**
   - **Broadcastify:** type your **Broadcastify username** and **Broadcastify
     password** at the bottom of its settings, press **Load my Broadcastify
     feeds**, open the feed to stream to under **Your Broadcastify feeds**,
     and press **Use this feed** (see
     [Using a feed from your Broadcastify account](#using-a-feed-from-your-broadcastify-account)).
   - **By hand** (any Icecast server, or a Broadcastify feed's Technical tab):
     under **Feeds**, add a feed and fill in **Server**, **Port**, **Mount**
     and **Password**.
4. **Choose what it plays** (optional). Pick a **System**, and under
   **Talkgroups** choose **Every talkgroup**, **Only some** or **All but
   some** (see [Choosing talkgroups](#choosing-talkgroups)). Left as it is,
   the feed plays every call. To hear talkgroups side by side, list some under
   **Talkgroups on the left** and **Talkgroups on the right** (see
   [Stereo](#stereo)).

Settings take effect as you save them, without restarting the plugin: a
change to the feeds reconnects them, and other changes (such as typing the
Broadcastify login) leave them streaming. Settings with a mistake leave the
feeds as they were, and the card says what's wrong.

The plugin's card shows **streaming to** your feed once it's connected. To
hear it, open your feed's page on Broadcastify, or
`http://<server>:<port>/<mount>` for your own Icecast server.

## Settings

Each feed has these settings. Only Server, Mount and Password have to be
filled in.

| Setting | |
|---|---|
| Name | What to call the feed in the recorder's log. |
| Server | The server's host name, such as `audio9.broadcastify.com`. |
| Port | The server's port. Default: 80. |
| Mount | The mount point, such as `/abcd1234`. |
| Username | Leave it as `source` unless your server says otherwise. |
| Password | The mount's source password. |
| Protocol | **Automatic** works with any Icecast server. Choose PUT or SOURCE only if your server needs one of them. |
| Bitrate (kbps) | Default: 16, what Broadcastify recommends for a mono feed (32 for stereo). Other choices: 8, 24, 32, 40, 48, 64, 80, 96, 112, 128, 160, 192, 224, 256 and 320. Below 32000 Hz the most is 160; at 32000 Hz and up the least is 32. Otherwise the settings aren't taken, and the recorder says why. |
| Sample rate (Hz) | Default: 22050, what Broadcastify recommends. Other choices: 16000, 24000, 32000, 44100 and 48000. |
| Volume | How loud the calls play: 1 is as recorded, 2 twice as loud, 0.5 half as loud, from 0.1 to 10. If your recorder's audio is quiet, try 2 or 3. Loud parts are clipped, so raise it only as far as you need. Default: 1. |
| System | The system whose calls the feed plays. Empty: every system. |
| Talkgroups | Which talkgroups the feed plays: **Every talkgroup** (the default), **Only some** or **All but some**. See [Choosing talkgroups](#choosing-talkgroups). |
| Only these | With **Only some**: the talkgroups the feed plays. |
| Except these | With **Only some** or **All but some**: talkgroups the feed never plays. |
| Talkgroups on the left, Talkgroups on the right | Talkgroups heard in only one ear. See [Stereo](#stereo). |
| Show the talkgroup as the title | Turns on alpha tags for the stream: its title shows the talkgroup playing, such as "Fire Dispatch (101)", using the recorder's alpha tag for that talkgroup. Off by default. Not every server accepts titles. |
| Title | What the title says: `{alias}` (the talkgroup's alpha tag), `{talkgroup}` (its number), `{system}`, `{radio}` (the ID of the radio talking) and `{radioAlias}` (that radio's name in the recorder, or its ID if it has none). Default: `{alias} ({talkgroup})`, "Fire Dispatch (101)". `{alias}` alone leaves off the number; `{system} - {alias}` names the system too; `{alias} ({talkgroup}) - {radioAlias}` says who's talking, "Fire Dispatch (101) - Engine 12", and changes as other radios talk. A radio that isn't known is left out. A talkgroup with no alpha tag shows as "Talkgroup 101". |
| Title when quiet | The title once nothing has played for **Quiet after** seconds, so listeners don't see the last call's talkgroup during a quiet stretch. Empty (the default) clears the title; or say what the feed is, such as "Scanning". |
| Quiet after (seconds) | How long after the last call the title changes to **Title when quiet**. Default: 5. 0 keeps the last call's title until the next call. |
| Stream name, Description, Genre, Website | What listeners see about the stream. Stream name defaults to the feed's Name, and Genre to `Scanner`. |
| List publicly | Asks the server to list the stream in its public directory. Leave it off for Broadcastify. |
| Longest delay (seconds) | Calls that happen at the same time play one after another (on a stereo feed, each side on its own). When more than this much audio is waiting, the oldest waiting call is dropped. Default: 60. For a feed meant to sound live, 10 to 15 keeps it close to real time. |

You can add as many feeds as you like, each with its own mount. A system can
also have feeds of its own, set in its *shared settings* on the system's card
in Setup. Those feeds play only that system's calls, and the plugin's own
feeds don't play that system. To leave a system out altogether, turn the
plugin off for it under **Systems** on the plugin's card in Setup → Plugins.

### Choosing talkgroups

Every talkgroup list (Only these, Except these, and the left and right lists)
takes:

- numbers: `101`
- ranges: `1000-1099` is every talkgroup from 1000 to 1099 (`1000 - 1099`
  works too)
- patterns: `*` stands for any digits and `?` for one, so `507*` is every
  talkgroup starting with 507, and `12???` every five-digit one starting with 12

Separate them with spaces, commas or semicolons. The settings form checks each
entry as you type it. If a list has something that isn't a talkgroup, the
settings aren't taken: the feeds keep playing as they were (or, when the
plugin starts with them, it won't start), and the recorder says which feed and
which entry, such as `Feed County: talkgroups: "10OO" isn't a talkgroup`.

**Only some** with nothing listed (here or on a side) isn't taken either:
list the talkgroups, or choose **Every talkgroup**.

#### Feeds set up with version 0.4.0 or earlier

Before 0.5.0, a feed had **Talkgroups** and **Leave out talkgroups** lists
instead of the menu. A feed saved that way keeps playing what it did, until
you choose something in its Talkgroups menu:

| Saved before | Plays as |
|---|---|
| Talkgroups listed (with or without Leave out talkgroups) | **Only some**: those, minus the ones left out |
| Only Leave out talkgroups | **All but some**: every talkgroup but those |
| Only talkgroups on a side | **Only some**: just the talkgroups on the sides |
| Nothing | **Every talkgroup** |

The plugin logs a warning for each such feed, saying what it plays. The old
lists don't show in the form: choose the menu, fill in its lists, and save.
Once the menu is chosen, the old lists no longer apply.

### Stereo

A feed can play several talkgroups at once, panned left and right, like two
scanners wired to the two sides of one input. List talkgroups under
**Talkgroups on the left** and **Talkgroups on the right**, and the feed
becomes stereo:

- A call on the left is heard only in the left ear, and one on the right only
  in the right. Other talkgroups play in the center, in both ears.
- The left, the center and the right each play their own calls one at a
  time, and all three play at once. A left call and a right call that happen
  together are both heard live; two left calls take turns.
- With **Only some**, talkgroups on a side are played even when they're not
  under **Only these**: with Only these empty, the feed plays only the
  talkgroups on the sides. To play every other talkgroup in the center as
  well, choose **Every talkgroup** (or **All but some**).
- A talkgroup on both sides plays in the center. **Except these** still wins
  over everything.

With **Show the talkgroup as the title** on, the title is the call that began
playing (or, if **Title** names the radio, changed radio) last, and **Title when quiet** once none has played for **Quiet after**
seconds.

### Broadcastify

The defaults, 16 kbps mono MP3 at 22050 Hz, are what Broadcastify recommends
for a feed, and for a stereo feed (with talkgroups on the left or right) it
recommends 32 kbps at 22050 Hz, so set Bitrate to 32. These are
recommendations, not limits: Broadcastify's servers take higher settings too.
If your feed's Technical tab lists other values, use those. If you're moving
a feed from another streaming setup, such as Liquidsoap or a scanner's
software, you can keep the bitrate and sample rate it used.

A stereo feed may also need to be set up as stereo on Broadcastify's side.
Check your feed's settings there before you switch an existing mono feed.

#### Using a feed from your Broadcastify account

Rather than copying a feed's **Server**, **Port**, **Mount** and **Password**
from its Technical tab, load them from your Broadcastify account:

1. Turn the plugin on and start recording (its buttons only work while it
   runs; it runs with no feeds yet).
2. Type your **Broadcastify username** and **Broadcastify password** (the ones
   you log in to broadcastify.com with) at the bottom of its settings.
3. Press **Load my Broadcastify feeds**. Your account's feeds are listed under
   **Your Broadcastify feeds**, a row each: its name, feed ID, server and
   mount. The password is cleared: it isn't kept.
4. Open the feed to stream to and press **Use this feed**. It's added, or the
   feed already streaming to that mount gets its server, port and password.
   Press it on another to add that one too.

Then choose the feed's **System** and **Talkgroups**: until you do, it plays
every call. **Use this feed** also checks that this computer can connect to the
feed's server, and says so if it can't.

The list's buttons work until the plugin restarts, and while the feeds are as
they were when you loaded them; otherwise load them again. Typing the username
and password doesn't interrupt the stream: only a change to the feeds restarts
them.

#### On a city, county, school or company network

Networks like these often block what a recorder needs: the login goes to
`api.broadcastify.com` over HTTPS (port 443), and the stream to your feed's
server (such as `audio9.broadcastify.com`, port 80). When something on the
network is in the way, **Load my Broadcastify feeds** says what it ran into
instead of just failing:

| It says | What's happening |
|---|---|
| couldn't look up api.broadcastify.com | The computer isn't on the internet, or the network's DNS filter blocks the name. |
| didn't answer within 7 s / the connection was refused | A firewall is blocking or dropping the connection. |
| the secure connection was intercepted | A firewall or web filter that inspects HTTPS stood in for Broadcastify. |
| something on your network answered in place of api.broadcastify.com | A block page or a proxy answered, such as "Access Denied". |
| a proxy on your network wants a login | The network's proxy needs credentials. |
| couldn't connect to audio9.broadcastify.com port 80 | The login worked, but the stream's way out is blocked: the feed won't connect. |

Ask the network's IT staff to allow outbound HTTPS to `api.broadcastify.com`
and outbound connections to your feed's server and port. A proxy set for the
recorder (`HTTPS_PROXY` or `ALL_PROXY`) is used.

## Sent, failed and skipped

The plugin's health on the **Plugins** page counts each recorded call, as it
does for upload plugins, though a feed is one continuous stream:

| Count | The call |
|---|---|
| Sent | Played in full on every feed it's on, while the feed was connected. |
| Failed | Dropped because more than the Longest delay was waiting, played while the feed couldn't reach the server, dropped in part or whole because the feed fell far behind, or not played before the feed stopped (new feed settings, or the recorder stopping). The message says which feed, and why. |
| Skipped | On no feed (its system or talkgroup isn't one a feed plays), encrypted, or not heard live, such as a call recorded before the plugin started. |

A call is counted once it has played, which for a call waiting behind others
can be a little after it was recorded. A call on two feeds counts once. On a
busy system most calls are skipped: only the talkgroups your feeds play are
sent.

The card also shows **callsPlayed**, **callsDropped**, **chunksDropped** and
**backlogSeconds** (how far behind live the busiest feed is).

## When something's wrong

The plugin's card, and the recorder's log, say what's wrong:

| Message | What to do |
|---|---|
| wrong username or password | Check the Password (and Username) against your feed's Technical tab. |
| the server refused the mount (in use by another source…) | Something else is already streaming to that mount, such as an old scanner setup. Stop it, or use another mount. |
| there's no such mount | Check the Mount. |
| can't find … | The Server's name couldn't be looked up. Check its spelling, and your internet connection. |
| can't connect to … | Check the Server and Port, and your internet connection. The plugin keeps retrying on its own. |
| No feeds yet | Add a feed, or load one from your Broadcastify account (see [Getting started](#getting-started)). |

For what **Load my Broadcastify feeds** and **Use this feed** can say, such as
a username and password Broadcastify didn't accept or a network in the way, see
[On a city, county, school or company network](#on-a-city-county-school-or-company-network).

If the connection drops, the plugin reconnects by itself, waiting a little
longer after each try, up to a minute.

## What it sends where

Each feed sends audio of the calls it plays, as MP3, to the server you set.
With **Show the talkgroup as the title** on, it also sends the talkgroup's name
and number, and the radio's ID or name if **Title** has `{radio}` or `{radioAlias}`. **Load my Broadcastify feeds** sends your Broadcastify username and
password to `api.broadcastify.com` (over HTTPS, in the request body), only when
you press it. Nothing else leaves your computer, and passwords never appear in
the log.

## Building from source

```sh
cargo build --release
cargo test
```

To test against a local Icecast server in Docker, run `scripts/icecast.sh up`,
then `cargo test -- --ignored`.

## License

The plugin itself is under the MIT license (see [LICENSE](LICENSE)).

It statically includes the [LAME](https://lame.sourceforge.io) MP3 encoder, through the
[mp3lame-sys](https://github.com/DoumanAsh/mp3lame-sys) and
[mp3lame-encoder](https://github.com/DoumanAsh/mp3lame-encoder) crates, under the
GNU Lesser General Public License v3.0. The LGPL-3.0 text, and the GPL-3.0 text it builds on, are in
[licenses/](licenses/). LAME's source is available from https://lame.sourceforge.io and, as built
into this plugin, from the mp3lame-sys repository (https://github.com/DoumanAsh/mp3lame-sys).

You can rebuild the plugin from this source with `cargo build --release`, to replace the LAME
build it includes with your own (for example, a modified mp3lame-sys).

The licenses and notices of every other dependency are in
[THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md). Release packages include LICENSE,
THIRD-PARTY-LICENSES.md and the licenses/ directory.
