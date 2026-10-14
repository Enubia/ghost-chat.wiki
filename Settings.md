## Settings

Open settings with the gear icon in the title bar. The settings panel expands the window to the side; toggle the gear again to close it. Settings are saved automatically.

If you are unsure about an option, leave the default and ask in the `#questions` channel on the [Discord server](https://discord.gg/UVMX32dDcy).

The panel is organised into six tabs: **General**, **Twitch**, **YouTube**, **Kick**, **Themes**, and **Report a bug**.

### General

| Option | Description |
|--------|-------------|
| **Language** | Interface language. English and German are bundled; more are welcome via translation PRs. |
| **Show Timestamps** | Prefix each message with the time it arrived. |
| **Show Waiting Message** | Show a "Waiting for messages…" placeholder when a connected channel is quiet. |
| **Vanish Hotkey** | Global hotkey that toggles [vanish mode](Getting-Started#vanish-mode-transparency--click-through). Requires one of Ctrl, Alt, or Shift plus another key (e.g. `Ctrl+Shift+V`). |

### Twitch

| Option | Description |
|--------|-------------|
| **Default Channel** | Channel pre-filled on the home screen. |
| **Fade Messages** | Automatically fade out old messages. |
| **Fade Timeout (seconds)** | How long a message stays before fading (1–300). |
| **Show Bots** | Show or hide messages from known chat bots. |
| **Hide Commands** | Hide messages that start with `!` (chat commands). |
| **Hide Badges** | Hide subscriber, moderator, and other badges. |
| **User Blacklist** | Comma-separated usernames to hide entirely. |
| **Events** | Show inline notifications for channel events (no login required): **Subscriptions**, **Raids**, **Announcements**, and **Other Events**. |

### YouTube

| Option | Description |
|--------|-------------|
| **Channel / Video URL** | An `@handle`, channel ID, or full video URL. Use **Detect** to resolve the current live stream from a handle or channel. |
| **Fade Messages** | Automatically fade out old messages. |
| **Fade Timeout (seconds)** | How long a message stays before fading (1–300). |
| **User Blacklist** | Comma-separated usernames to hide entirely. |

### Kick

| Option | Description |
|--------|-------------|
| **Default Channel** | Channel pre-filled on the home screen. |
| **Fade Messages** | Automatically fade out old messages. |
| **Fade Timeout (seconds)** | How long a message stays before fading (1–300). |
| **User Blacklist** | Comma-separated usernames to hide entirely. |

### Themes

Pick the **Active Theme** from the dropdown. Three themes ship built in — **Default**, **Compact**, and **Bubble** — and are read-only. To customise a look, **Duplicate** a built-in theme and edit the copy.

Each custom theme exposes:

- **Typography** — font family, font size, and line height.
- **Message** — background, padding, border radius, spacing between messages, text color, text weight, text shadow, and a **Top to Bottom** toggle to show newest messages at the top.
- **Username** — font weight, and whether to show a colon after the name.
- **Elements** — badge size, emote size, and optional avatars with adjustable avatar size.

Use **Export** and **Import** to share themes as files.

> Tip: export your theme and ask an AI chatbot to adjust it for you, then import it back.

### Report a bug

Send a bug report straight from the app. No GitHub account is needed, and reports go to the maintainer privately.

| Field | Description |
|-------|-------------|
| **Title** | Short summary of the problem (5–120 characters). |
| **What happened** | What went wrong and what you expected instead. |
| **Steps to reproduce** | Optional. How to make the bug happen again. |
| **Discord username** | Optional. Only visible to the maintainer, so they can reach you for details. |
| **Include diagnostics** | On by default. Attaches the app version, OS, connected platforms, and recent log lines (which may contain channel names, never tokens or passwords). Expand **Preview what will be sent** to see exactly what is included. |

If the report service is unreachable, Ghost Chat opens a prefilled GitHub issue in your browser instead. It contains your title, description, steps, app version, and OS only (no logs or Discord username).

The maintainer may publish a redacted summary of your report as a public GitHub issue labeled `in-app`; your diagnostics and Discord username stay private.

<img src="https://raw.githubusercontent.com/Enubia/ghost-chat/main/images/report.png" alt="Report a bug tab" width="280">
