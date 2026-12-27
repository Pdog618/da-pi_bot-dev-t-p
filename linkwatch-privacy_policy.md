# LinkWatch: Privacy Policy

Last updated: 12/26/2026

LinkWatch is a Discord bot that checks the invite links a server lists and alerts the server if one stops working or opens a different server. This page explains what data it uses. `/privacy` shows a short version in Discord.

LinkWatch is run by da-pi_bot-dev.

## What LinkWatch stores

- **Server settings:** the server's ID, the ID of the channel chosen for alerts, and why the last alert couldn't be posted, if there was a problem.
- **Watched links:** each invite code, its label, when it was added, its status, its expiry date, when it was checked, and which alerts were sent.
- **Other servers:** if a watched code, or its lowercase version, opens a different server, that server's ID and name.
- **If the bot is no longer in a server:** when it noticed that, so it knows when to delete the data.

LinkWatch doesn't save user IDs, usernames, messages or member lists. Labels are saved as typed, so please don't put personal information in them.

## What LinkWatch uses but doesn't save

- When someone uses a command, Discord sends the bot details such as who used it, where, and their permissions. LinkWatch uses these to check permissions and reply.
- Discord also sends basic information about the servers the bot is in, such as channels, roles and permissions. LinkWatch keeps this in memory while it runs, so it can post alerts.

LinkWatch can't read your messages. It uses no privileged intents and never sends direct messages.

## Error reports and logs

If something breaks, technical details are written to the bot's log and may be sent to a private Discord channel that only we can see. They can include a server's ID. We use them only to fix problems. Logs and reports are deleted after [LOG AND REPORT RETENTION PERIOD].

## Who receives data

- **Discord:** LinkWatch asks Discord where each invite code leads, and posts alerts through Discord.

We don't sell data, use it for advertising, or combine it to build profiles of people or servers. We may disclose data if the law requires it.

LinkWatch never opens a link that someone types. It uses only the invite code, to ask Discord about it.

## How long data is kept

- Data is kept while LinkWatch is in the server.
- If the bot is removed from a server, that server's data is deleted straight away. If the bot was offline when it was removed, the data is deleted about 7 days after it notices.
- Deleted data can remain in backups for up to 14 days until those backups are replaced. Backups are used only to recover from a failure.

## How to delete data

- **One link:** anyone with Manage Server can use `/link remove`.
- **Everything for a server:** anyone with Manage Server can use `/delete-server-data`. This can't be undone.
- **Your own data:** LinkWatch doesn't store data under your user ID, so the "Delete my data" button in `/privacy` normally has nothing to remove. If you think a label, log or error report contains information about you, contact us and we'll delete it.

Depending on where you live, you may have other rights over your personal data, such as asking for a copy or a correction. Contact us to use them.

## Where data is stored

On a computer run by us in the United States. We limit who can access it, but no system is completely secure.

## Age

LinkWatch is for people who are old enough to use Discord in their country.

## Changes

If this policy changes, we'll update the date at the top. We'll announce important changes in our support server.

## Contact

https://discord.gg/RTtzmS56nT
