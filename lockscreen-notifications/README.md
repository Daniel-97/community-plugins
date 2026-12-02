# Lockscreen Notification Widget

A Noctalia v5 plugin that lists unread notifications on the lock screen
(and optionally the desktop): everything received since the list was last
cleared, with app icons and relative ages. Each notification renders as a
rounded card over the lock backdrop.

## Plugin

| Field | Value |
| --- | --- |
| ID | `daniel-97/lockscreen-notifications` |
| Entries | Service: `watcher`; desktop widget: `widget` |

## Requirements

Install `dbus-monitor` (dbus tools), `pgrep` (procps), and `busctl`
(systemd) on `PATH`.

## Usage

Install **Lockscreen Notification Widget** from the Noctalia plugin store
(Settings → Plugins) and enable it. The `watcher` service starts with the
plugin and begins collecting notifications.

Then add the widget from the lockscreen editor:

```sh
noctalia msg lockscreen-widgets-edit
```

or from the desktop editor (`noctalia msg desktop-widgets-edit`), by picking
**Lockscreen Notification Widget** in the add-widget list and placing it like
any other widget.

- While locked, the list shows notifications received and not yet
  acknowledged.
- The list empties when the control center is opened (the closest
  observable event to Noctalia's own read marker).

## Settings

The plugin settings UI has no section primitive, so the manifest order is what groups the controls; the less common options sit behind **Show advanced**.

### Display

| Setting | Type | Default | Description |
| --- | --- | --- | --- |
| `max_items` | int | 6 | Max notifications listed (in-memory cap is 30) |
| `show_body` | bool | false | Show the body under each summary line |
| `body_length` | select | "normal" | Body truncation: short 80, normal 160, long 240 Unicode characters |
| `show_icons` | bool | true | Show the sender icon or the app-provided image |
| `show_age` | bool | true | Show the age on the right of each card |
| `summary_length` | select | "normal" | Title truncation (40/60/90 chars) and fixed widget width (≈364/442/520 px at 130%) |
| `card_background` | select | "subtle" | Card look: subtle tint, solid surface, liquid glass (translucent frosted fill with a bright rim), or no background |

### Behaviour

| Setting | Type | Default | Description |
| --- | --- | --- | --- |
| `group_notifications` | bool | true | Merge same app + title into one card with a count badge; off gives each notification its own card |
| `order` | select | "newest" | Newest notifications at the top, or arrival order |
| `language` | select | "auto" | Widget texts language: auto (system locale), English, Italiano |

### Advanced

These are hidden behind **Show advanced** in the plugin settings.

| Setting | Type | Default | Description |
| --- | --- | --- | --- |
| `age_format` | select | "relative" | Age as relative ("2 hours ago"), absolute ("18:42"), or both. Only visible when `show_age` is on |
| `preview_when_empty` | bool | false | Show invented example cards equal to `max_items` when the list is empty; the first card explains the setting. Stays until disabled |

## Notes

- Notifications are captured by eavesdropping
  `org.freedesktop.Notifications.Notify` calls with a spawned
  `dbus-monitor` process, respawned automatically if it dies (checked
  with `pgrep` every 30 s). Noctalia v5 keeps its own history encrypted
  with no public unread API, so this is an approximation: "received since
  the list was last cleared", not the shell's exact unread model.
- The widget only sees notifications an application actually sends to the
  session bus. App-internal unread badges are not readable: if a chat
  client reconnects after suspend and marks messages unread without
  calling `Notify`, the widget has nothing to show.
- The list is memory-only by design: notification content (bodies,
  contact names) never touches the disk, so service restarts (plugin
  reloads, settings changes) start from an empty list. Privacy over
  continuity.
- The control center opening is detected by polling `noctalia msg status`
  every 2 s, but only while the list has entries; the shell exposes no
  panel-open event to plugins. Besides `dbus-monitor` and the `pgrep`
  watchdog, this is the only process the service spawns.
- When a notification's daemon id could not be linked from the `Notify`
  method return, the service queries the daemon's active notifications
  with `busctl ... GetNotifications` and matches them by summary/body.
  This recovers the id from the daemon itself instead of the monitor
  stream; daemons that do not implement the method skip this fallback.
  Replies larger than 64 KiB are skipped so inline avatars cannot exhaust
  the callback CPU budget.
- App icons are resolved through `noctalia.appIconPath` (desktop-entry
  hint, then the notification's `app_icon`, then the app name); unknown
  senders get a generic glyph. Apps that send an `image-path` hint get
  their own image as the leading image of the card. The service snapshots
  that file into the session runtime directory (`$XDG_RUNTIME_DIR`, tmpfs)
  while the notification is captured, because browsers such as Chromium
  write site icons into a per-notification temp directory that is deleted
  when the toast closes; keeping only the path would render an empty icon
  at the next unlock. Snapshots are capped at 64 KiB and deduplicated by
  content, and live only in session memory, not on disk. Inline
  `image-data` images (Signal sends the chat avatar that way) cannot be
  decoded in the plugin sandbox — no image encoder is available to
  plugins. Their oversized `dbus-monitor` lines are skipped before
  parsing, so a large avatar cannot exhaust the watcher's stream callback.
- With the body hidden, cards show the icon, app name, group badge and age on the first
  row, with the semibold title below, aligned with the app
  name. A missing title never falls back to the hidden body.
- With the body enabled, cards with a real icon (the app icon or an image supplied by the app)
  omit the app name, so the title gets the whole row; the app name is
  shown only when the icon is missing or icons are disabled.
- Consecutive notifications with the same app and summary are grouped
  into one entry with an occurrence count (`(2)`, `(3)`...) and the
  latest body, wherever the older entry sits in the list; a grouped
  entry is renewed at the newest position.
- The card width follows the title-length setting (short/normal/long),
  which keeps long titles from widening the widget. The height stays
  dynamic so the lockscreen repaints fully; keep `box_height` auto-fit
  (`0.0`) for that, since a fixed height can bring back partial repaints.
- Notifications withdrawn by their sending app (read in the app itself,
  like chat apps marking as read) leave the list: the daemon-assigned ids
  are correlated through captured method returns, and either a successful
  `CloseNotification` reply or a `NotificationClosed` signal with reason 3
  queues removal after about one second. If a newer notification with the
  same title and app (or desktop-entry) arrives in that window, the close is
  treated as a replacement and the earlier card is kept. Every occurrence of
  a genuinely closed id is removed at once. Expired or user-dismissed toasts
  stay, matching Noctalia's own unread model.
- A withdrawal can only be observed when the app or portal still reports
  it: many daemons drop the id as soon as the toast expires, and a later
  `CloseNotification` then returns `NotFound` with no signal. If no close
  confirmation reaches the plugin, a message read after its toast expired
  keeps its entry until the list is cleared. This is a property of the
  D-Bus notification lifecycle, not of the plugin.
- Some apps implement replacement by closing the previous notification
  and immediately posting a new one with `replaces_id=0`. A close near a
  newer notification in the same app/title thread keeps the earlier card,
  so consecutive messages are not lost. If the closed id had already
  expired or been dismissed, a later reason-3 close is treated as a real
  read and removes it even when a new message arrives at the same time.
  Atomic `replaces_id` updates also keep the earlier message: grouping off
  leaves a separate card, while grouping on merges it only when the title
  matches.
- Standard XML/HTML entities in summaries and bodies (`&amp;`, `&lt;`,
  `&gt;`, `&quot;`, `&apos;`, and numeric references) are decoded when
  captured, so escaped text such as `&amp;` appears as `&`.
- Transient notifications (marked so by their own app — media-player
  track changes, OSDs) are not captured: the app itself declared them
  ephemeral, so they never enter the list.
