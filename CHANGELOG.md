# Changelog

## [0.7.0]

Built with trunk-recorder-plugin 0.23.0, for Trunk Recorder Pro v0.7.0. It works with Trunk
Recorder Pro 0.6.0 and later, as 0.6.3 does.

### Added

- **The title can say who's talking** (#9). **Title** takes `{radio}`, the ID of the radio talking,
  and `{radioAlias}`, its name in the recorder, or its ID if it has none:
  `{alias} ({talkgroup}) - {radioAlias}` is "Fire Dispatch (101) - Engine 12". The title changes as
  other radios talk, in step with the audio. A radio that isn't known is left out, with the
  separator or brackets around it.

The default title is as before; nothing to do after updating.

## [0.6.3]

Built with trunk-recorder-plugin 0.23.0, for Trunk Recorder Pro v0.7.0. It works with Trunk
Recorder Pro 0.6.0 and later, as 0.6.2 does. Contributed by @aaron42net (#8).

### Fixed

- Every call a feed plays now gets a result. A call a feed dropped because it fell far behind, or
  didn't finish before it stopped (new feed settings, or the recorder stopping), got none, and the
  recorder kept its files for an hour. It is now reported Failed, with the feed and the reason.
- A call stuck for 15 minutes, once 1000 calls are waiting, is reported Failed ("not streamed in
  time") instead of dropped without a result.
- A call routed again in the middle of it (new feed settings) gets one result, and a call the old
  feed played is no longer reported Skipped when the new settings put it on no feed.

No settings changed; nothing to do after updating.

## [0.6.2]

Built with trunk-recorder-plugin 0.23.0, for Trunk Recorder Pro v0.7.0. It works with Trunk
Recorder Pro 0.6.0 and later, as 0.6.1 does.

### Changed

- Built on SDK 0.23.0, the SDK Trunk Recorder Pro 0.7.0 ships with. None of the SDK changes
  since 0.21.0 (call copies, alerts, problems, tone pattern kinds, call fates) touch what this plugin
  uses, so 0.6.1 keeps working on 0.7.0 too. No settings changed; nothing to do after updating.

## [0.6.1]

Built with trunk-recorder-plugin 0.21.0, for Trunk Recorder Pro v0.6.0 and later. Trunk Recorder
Pro 0.6.0 changed what goes between the recorder and its plugins, so 0.6.0 and earlier releases of
this plugin don't work with it, and this one doesn't work with Trunk Recorder Pro 0.5.x: there,
stay on 0.6.0.

### Changed

- Built on SDK 0.21.0: the manifest subscribes with the SDK's `Topic` names (the same names on the
  wire). No settings changed; nothing to do after updating.
- The Bitrate hint in the settings form lists every MP3 bitrate the encoder takes (up to 320 kbps),
  and the limits by sample rate: 32 kbps and up from 32000 Hz, at most 160 kbps below it. It listed
  up to 128 kbps.

## [0.6.0]

Built with trunk-recorder-plugin 0.16.1, for Trunk Recorder Pro v0.4.0 and later. Contributed by
@blantonl (#6).

### Added

- **Use a feed from your Broadcastify account.** Type your Broadcastify username and password and
  press **Load my Broadcastify feeds**: the plugin logs in to Broadcastify (`api.broadcastify.com`,
  as the Broadcastify appliance does) and lists your feeds under **Your Broadcastify feeds**, a row
  each (name, feed ID, server, mount). The password isn't kept: it's cleared once they're loaded.
  **Use this feed** on one adds it with its server, port, mount and source password, or fills in the
  feed already streaming to that mount (on whichever Broadcastify server it was), and checks that
  the computer can connect to the feed's server.
- **It says when the network is in the way.** A city, county, school or company network often blocks
  the login or the stream. Rather than failing, the button says what it ran into: a name the
  network's DNS won't look up, a firewall dropping or refusing the connection, HTTPS intercepted by
  a firewall or web filter, a block page or proxy answering in Broadcastify's place, a proxy wanting
  a login, or a feed server it can't connect to; and to ask IT to allow outbound HTTPS to
  api.broadcastify.com and connections to the feed's server. A proxy set for the recorder
  (`HTTPS_PROXY`, `ALL_PROXY`) is used.

### Changed

- **The plugin starts with no feeds** (it said "Add a feed" and stopped), so a feed can be filled in
  from Broadcastify. It says there are none yet, in the log and on the plugin's card.
- **New settings restart the feeds, not the plugin** (`live_settings`): the plugin saves the feed it
  fills in itself, which only a plugin taking settings as it runs may do. Feeds reconnect, as they
  did when the plugin restarted, but only when the feeds changed: typing the Broadcastify login
  leaves them streaming. Settings with a mistake leave the feeds as they were.
- The log lists a feed's talkgroups once each when "Only some" and the sides name the same ones.
- Dependencies: ureq 3 (HTTPS, rustls), for the Broadcastify login. THIRD-PARTY-LICENSES.md adds
  its licenses (ISC, BSD-3-Clause, CDLA-Permissive-2.0 for Mozilla's root certificates).

## [0.5.4]

Built with trunk-recorder-plugin 0.16.1, for Trunk Recorder Pro v0.4.0 and later. Contributed by
@blantonl (#5).

### Added

- **The title says when it's quiet** (#4). With **Show the talkgroup as the title** on, the title
  no longer holds the last call's talkgroup through a quiet stretch: once nothing has played for
  **Quiet after (seconds)** (default 5), it changes to **Title when quiet**: empty (the default)
  clears it, or a name such as "Scanning". The next call names itself again. 0 keeps the last call's
  title, as before.
- **Title**: what the title says, with `{alias}`, `{talkgroup}` and `{system}`. The default,
  `{alias} ({talkgroup})`, is as before ("Fire Dispatch (101)"); `{alias}` alone leaves off the
  talkgroup number. A talkgroup with no alpha tag is still "Talkgroup 101".

### Changed

- **Feeds with titles on now clear the title after 5 s of quiet** (the new default). Set **Quiet
  after (seconds)** to 0 to keep the last call's title, as before. A feed that hasn't played a call
  yet sends no title.

## [0.5.3]

Built with trunk-recorder-plugin 0.16.1, for Trunk Recorder Pro v0.4.0 and later.

### Fixed

- **Back-to-back transmissions with conversation mode off.** Trunk Recorder Pro v0.5.1 ends each
  transmission on its terminator and keeps its channel for the next, whose first audio then reaches
  the plugin just before its start. The plugin routed such a call on that audio alone: its title was
  "Talkgroup 101" whatever its alpha tag, and a feed that plays it only for a patched talkgroup left
  it out. Its first audio now waits (half a second at most) for the start. Earlier versions could do
  the same when one transmission followed another on a channel.

## [0.5.2]

Built with trunk-recorder-plugin 0.14.0, for Trunk Recorder Pro v0.4.0 and later.

### Changed

- **A system's own feeds keep working on Trunk Recorder Pro v0.4.0.** From v0.4.0, a system can set
  only the settings a plugin offers it (upstream "Plugins: a system sets only what a plugin offers",
  SDK 0.13.0). Icecast Endpoint now offers **Feeds**: a system's card in Setup shows its feeds, and
  feeds a system already had apply again. They play only that system's calls, as before.
- **On or off, system by system.** Trunk Recorder Pro v0.4.0's **Systems** setting on the plugin's
  card turns it off for a system: none of that system's calls reach any feed.

## [0.5.1]

### Changed

- Release packages now include license texts and third-party notices: THIRD-PARTY-LICENSES.md (the
  licenses of every dependency, generated by cargo-about) and a licenses/ directory with the
  LGPL-3.0 and GPL-3.0 texts that cover the bundled LAME MP3 encoder.
- LICENSE names the copyright holder (Jared Schmall).

## [0.5.0]

Talkgroups are chosen with the recorder's **Talkgroups** menu, lists take ranges, and a mistyped
talkgroup stops the plugin with a message instead of being quietly ignored. Built with
trunk-recorder-plugin 0.8.0, for Trunk Recorder Pro v0.2.10 and later. Feeds set up with 0.4.0 keep
playing what they did.

### Why

Trunk Recorder Pro now has one way of choosing talkgroups everywhere: its delay rules, its signals,
and every plugin (Broadcastify, OpenMHz and Rdio Scanner were changed the same way). Its plugin SDK
went from 0.5.0 to 0.8.0 to match (upstream "Talkgroups chosen one way everywhere" and "Talkgroups:
no legacy settings"). This release brings icecast-endpoint into line, so a feed's talkgroups look and
behave like the rest of the app.

### Added

- **Talkgroups**, a menu on each feed, in place of the Talkgroups and Leave out talkgroups lists:
  - **Every talkgroup** (the default): the feed plays every call of its system (or of every system).
  - **Only some**: the feed plays the talkgroups under **Only these**, except those under **Except
    these**.
  - **All but some**: the feed plays every talkgroup except those under **Except these**.
  Each list shows only while it applies. A list that's hidden keeps what's in it, in case you choose
  that option again, but doesn't apply.
- **Ranges** in every talkgroup list: `1000-1099` is every talkgroup from 1000 to 1099 (either way
  round, and `1000 - 1099` with spaces works too). Numbers (`101`) and patterns (`507*`, `12???`) work
  as before.
- Entries can be separated by **spaces, commas or semicolons**: `101 102; 200-299` is three entries.
- The settings form draws all four lists (Only these, Except these, Talkgroups on the left,
  Talkgroups on the right) as the app's talkgroup inputs (`x-talkgroups`), and checks each entry as
  it's typed.

### Changed

- **A bad talkgroup entry stops the plugin.** Before, an entry that wasn't a number or pattern (say
  `10OO` with letter Os) never matched anything, so its talkgroup silently didn't play. Now the
  plugin won't start, and its card says which feed, which list and which entry, for example
  `Feed County: talkgroups: "10OO" isn't a talkgroup: give numbers, ranges like 1000-1099, or
  patterns like 507* (* for any digits, ? for one)`. The left and right lists are checked the same
  way (`Feed County: talkgroups on the left: …`). Every feed is checked before any starts streaming.
- **Only some with nothing listed** (under Only these or on a side) stops the plugin too, asking you
  to list the talkgroups or choose Every talkgroup, rather than playing nothing.
- **Talkgroups on the left and right** take ranges and separators like the other lists. Their help
  text says so. With **Only some**, they play even when they aren't under Only these (as they did
  under Talkgroups before); with **Every talkgroup** or **All but some** they only choose the side.
- **The start-up log line** describes a feed's talkgroups in the form's words: `only 101, 1000-1099;
  except 1050` or `all but 202`, where it used to say `allow …; deny …`. The sides are listed as typed
  and split into entries: `101, 102 on the left`.
- **Built with trunk-recorder-plugin 0.8.0** (was 0.5.0). What the SDK versions in between brought,
  and what this plugin does with them:
  - 0.6.0: a call's result can carry how long the plugin's own work took (`took_ms`), and call
    records say when the recorder's clock was off (`clock_off`). Not used: a feed has no upload
    time of its own to report; the recorder still measures each call's age at delivery.
  - 0.7.0: plugin pages, buttons (`x-actions`), settings taken without a restart (`live_settings`),
    the `tone_pattern` topic, and systems' names, FCC licenses and sites in `hello`. Not used yet:
    changing a feed still restarts the plugin, which reconnects its feeds.
  - 0.7.1 and 0.8.0: the Talkgroups menu, ranges and checked lists, adopted here.
  - The plugin protocol (API version 1) is unchanged, so this build talks to the recorder as 0.4.0
    did.

### Compatibility

- **Feeds saved by 0.4.0 or earlier keep working.** Their old `talkgroups` and `excludeTalkgroups`
  settings are still read for any feed that has no Talkgroups menu choice saved:
  - Talkgroups listed (with or without Leave out talkgroups) play as **Only some**: those, minus the
    ones left out.
  - Only Leave out talkgroups listed plays as **All but some**.
  - Only talkgroups on a side play as **Only some**: just the sides' talkgroups, as before.
  - Nothing listed plays as **Every talkgroup**, as before.
  The plugin logs a warning for each feed using its old lists, saying what it plays, for example
  `Feed County: playing the talkgroups saved by an earlier version (only 101); choose Talkgroups on
  the feed to see and change them`.
- The old lists don't show in the settings form. **Once you choose a Talkgroups option on a feed and
  save, the menu wins** and the old lists no longer apply, even if they're still in the saved
  settings. Check the menu matches what the warning says before saving.
- Old lists now get the same checks as the new ones: an entry in them that isn't a talkgroup stops
  the plugin with a message naming it, where 0.4.0 ignored it.
- Unchanged: audio, encoding, connections, stereo panning, volume, titles, the Longest delay, the
  sent / failed / skipped counts, and every other setting. A system's own feeds (set on its card under
  Systems) get the same menu.

### Upgrading

1. Update the plugin. Your feeds start as before; check the log for a warning on each feed that's
   still using its old talkgroup lists.
2. For each such feed, open it, choose **Only some** or **All but some** under Talkgroups, fill in
   **Only these** / **Except these** as the warning describes, and save. Feeds with no talkgroup
   lists need nothing.
3. If the plugin won't start after updating, its card names the feed and the entry that isn't a
   talkgroup: fix it, or remove it.

## [0.4.0]

Sent, failed and skipped counts for each call on the Plugins page.

### Added

- The plugin reports what became of each recorded call, so the recorder's health page counts calls
  sent, failed and skipped, as it does for upload plugins:
  - **Sent:** played in full on every feed it's on, while the feed was connected.
  - **Failed:** dropped because more than the Longest delay was waiting, or played while the feed
    couldn't reach the server. The message names the feed and the reason.
  - **Skipped:** on no feed (a system or talkgroup no feed plays), encrypted, or not heard live
    (recorded before the plugin started, or replayed with `trunk-pro plugin run`).
- A call is counted once it has played, so a call waiting behind others counts a little after it's
  recorded. A call on two feeds counts once. A call heard on several sites counts as the copy the
  recorder kept.

### Changed

- The plugin now also subscribes to `call.concluded`, to know each recorded call's files. It asks
  for no extra audio formats, so the recorder does no extra work for it.

### Upgrading

- Nothing to change: there are no new settings.

## [0.3.0]

A volume setting, steadier audio, and corrected Broadcastify advice.

### Added

- **Volume**, a new setting on each feed: how loud the calls play, from 0.1 to 10. 1 plays them as
  recorded (the default, and what earlier versions did), 2 twice as loud, 0.5 half. On a stereo
  feed it applies to both sides. Loud parts are clipped.

### Changed

- Each call now waits for 150 ms of its audio (or 150 ms after its first audio) before it plays.
  Audio that reaches the plugin a little late no longer leaves short silences inside a call; before,
  a call could break up for a few tens of milliseconds near its start. Calls start 150 ms later.
- The README and the settings form say what Broadcastify *recommends* (16 kbps mono at 22050 Hz, or
  32 kbps for stereo) instead of what it requires: its servers take higher settings too. The README
  suggests a Longest delay of 10 to 15 seconds for a feed meant to sound live.

### Fixed

- Stopping the plugin while a call was still going, with another call waiting behind it, could make
  the plugin send up to minutes of silence before stopping, or run past the time the recorder
  allows and be killed. Now everything waiting plays, and the stream closes.

### Upgrading

- Nothing to change: Volume starts at 1, and feeds sound as before apart from the 150 ms.

## [0.2.0]

Stereo feeds, with talkgroups panned left and right.

### Added

- **Talkgroups on the left** and **Talkgroups on the right**, two new settings on each feed,
  written like Talkgroups (`507*`). Listing any talkgroup on either side makes the feed stereo.
- On a stereo feed, calls on the left are heard only in the left ear, calls on the right only in
  the right, and every other talkgroup in both ears.
- The left, the center and the right each play their own calls one at a time, and all three play
  at once. A left call and a right call that happen together are both heard live, like two
  scanners wired to the two sides of one input.
- Talkgroups on a side are always played, even when they're not under Talkgroups. With
  Talkgroups empty, a stereo feed plays only the talkgroups on its sides; put `*` in Talkgroups to
  play the rest in the center too. A talkgroup on both sides plays in the center, and Leave out
  talkgroups still wins over everything.
- Stereo is true stereo (left and right encoded separately), not joint stereo, which Broadcastify
  recommends against.

### Changed

- With **Show the talkgroup as the title** on, a stereo feed's title is the call that began
  playing last. Mono feeds work as before.
- **Longest delay** applies to each side of a stereo feed on its own.
- The README says that **Show the talkgroup as the title** turns on alpha tags for the stream.

### Upgrading

- Nothing to change: feeds without talkgroups on a side stay mono, and stream exactly as in 0.1.0.
- Before making a Broadcastify feed stereo, set Bitrate to 32 (Broadcastify's recommended stereo bitrate) and
  check that the feed is set up as stereo on Broadcastify's side.

## [0.1.0]

First release.

- Streams live call audio as MP3 to one or more Icecast mounts, such as Broadcastify live feeds.
- Plays silence between calls, so the stream stays connected.
- Plays calls that happen at the same time one after another. When more audio is waiting than the
  longest delay you set, the oldest waiting call is dropped.
- Lets you pick each feed's system and talkgroups, with allow and leave-out patterns. A system can
  also have feeds of its own.
- Connects with PUT (Icecast 2.4 and later) or SOURCE, and picks one automatically by default.
- Can show the talkgroup playing as the stream's title.
- Reconnects on its own, waiting up to a minute between tries. The plugin's card shows each feed's
  state and counts calls played and dropped.
- Built-in MP3 encoder (LAME). There's nothing else to install.
