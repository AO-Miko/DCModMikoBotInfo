---
title: Privacy Policy
---

# Privacy Policy

**Last updated: 3 December 2026**

This policy explains what data the modbot Discord bot ("the bot") collects, why, how long it is kept, and how to have it deleted. The bot is run by a single developer ("we"). It is a moderation and auto-moderation bot that server administrators add to their Discord servers.

## What we collect and why

| Data | Why | How long |
|---|---|---|
| **Message text** of recent messages in servers that use the bot, with the names of attached files (not the files themselves; messages from bots and webhooks are not saved) | Moderation transcripts attached to warn, timeout, kick, ban and `/purge` log entries, and moderator message search | 7 days by default (a server's host may set up to 30, or turn it off); at most 150,000 messages per server. Older messages are deleted automatically. |
| **Message content as it arrives** | AutoMod rules, tag triggers, AFK notices | Checked in memory and not stored, apart from the saved text above |
| **Member info:** user ID, nickname, roles, join date | Join/leave logs, raid detection, role hierarchy checks, readable logs | While you are in the server; removed when you leave |
| **Usernames** of users the bot has seen | Showing names next to IDs in logs | Until not seen for 180 days (at most 5,000 kept) |
| **Moderation cases:** user ID, moderator ID, action, reason, time | The server's case history | Until a moderator deletes the case or the server's data is deleted |
| **Reports** made with the bot: reporter, reported user, reason, linked message | Letting moderators handle reports | Until the server's data is deleted |
| **Feature data:** tags you create, AFK status and message, suggestions and votes | Running those features | Until you or a moderator removes it, or the server's data is deleted |
| **Server settings:** configured channels, roles and AutoMod rules | Running the bot in that server | Until the server's data is deleted |

We do **not** collect presence data (online status or activities), and we do not read direct messages sent to the bot.

## Who can see it

- Data from a server is shown only to **that server's moderators**, through the bot's logs and commands.
- The bot's developer can access the database to run and fix the bot.
- We **never sell or rent** your data, and we never use it for advertising or for training AI models. It is shared only as the bot needs to work, with the services listed under [Third parties](#third-parties) below (for example, the title someone types in a suggestion search is sent to TMDB or AniList).

## Third parties

- **Discord:** the bot runs on Discord, and [Discord's Privacy Policy](https://discord.com/privacy) applies to your use of Discord.
- **Hosting:** the bot and its database run on [Discloud](https://discloudbot.com), which keeps backups of the hosting environment.
- **TMDB and AniList:** when someone uses movie, TV or anime suggestions, the title they type is sent to [TMDB](https://www.themoviedb.org) or [AniList](https://anilist.co) to look it up. Nothing else is sent with it: no user ID, username or other account details. Don't type personal information into a title search.
- **Trello:** if a server links Trello boards, the bot fetches those boards from Trello on the server's behalf.

## Security and encryption

- **Encrypted in transit:** everything the bot sends and receives travels over encrypted TLS connections: the Discord gateway and API, and the HTTPS requests to TMDB, AniList and Trello.
- **Encrypted at rest:** the personal data the bot saves is encrypted in the database with AES-256-GCM: message text, attachment names and authors' names, usernames, saved member details (nickname, roles and join date) and AFK nicknames. Each value is locked to its own server and message or user, and the key is kept separately from the database, in the bot's private configuration. Without the key, a copy of the database does not reveal any of them. Discord IDs are kept unencrypted so records can be found.
- **Not encrypted:** everything else in the database is stored without this encryption: moderation case and report reasons, tags, AFK messages, suggestions and server settings. It is protected by the restricted access below.
- **Restricted access:** the database and the key can be reached only by the developer. Links that carry secrets (such as Trello keys and tokens) are hidden in the bot's own logs.

## Deleting your data

- **Members:** to ask for your saved messages, username or other data to be deleted, contact us (see below) with your Discord user ID. Moderation records a server needs to keep for its own safety may be kept, but we will delete everything else.
- **Servers:** when the bot is removed from a server, the saved copies of that server's members, channels and roles are deleted automatically, and saved messages expire on their usual schedule. The settings, moderation cases and tags stay, so that they are kept if the bot is added back. A server owner can ask us to delete all of them.

We aim to answer requests within 30 days.

## Children

Discord requires users to be at least 13 years old (or older where local law requires it). The bot is not meant for anyone below Discord's minimum age.

## Changes

If this policy changes, the new version will be posted on this page with a new date. Its full history can be seen in this page's [GitHub repository](https://github.com/AO-Miko/DCModMikoBotInfo).

## Contact

For privacy questions and data requests, join the support server at [discord.gg/EV6tPxpq8J](https://discord.gg/EV6tPxpq8J) and message the developer privately there. That way we know which Discord account the request is about, and nothing private is posted publicly.

For anything else, you can also open an issue at [github.com/AO-Miko/DCModMikoBotInfo/issues](https://github.com/AO-Miko/DCModMikoBotInfo/issues). Issues are public, so do not post personal information in one.
