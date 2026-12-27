# Streamer.bot Integration 2.1

Streamer.bot is an adapter. The hosted service owns command lookup, permission checks, validation, execution, responses, logging, and analytics. The supported production setup uses one shared HTTP action for the Phasmo command triggers.

1. In Streamer.bot, open **Platforms > Twitch > Accounts**.
2. Authenticate the channel owner as the **Broadcaster Account** so Streamer.bot can monitor chat and Twitch events.
3. Optionally authenticate a separate **Bot Account** for outgoing messages.
4. Enable one action named `Phasmo - Send Chat Command` and attach the supported command triggers to it.
5. Configure its GET request with the hosted command endpoint, room, passcode, user, command, and encoded raw input.

Use this query structure:

```text
?room=ROOM&code=PASSCODE&user=%userName%&command=%command%+%rawInputUrlEncoded%
```

Use `+` between `%command%` and `%rawInputUrlEncoded%`. Do not put `%20%` between adjacent Streamer.bot variables. Keep the room passcode private and update the single shared action when it changes.

The site reports `Streamer.bot ready - awaiting command` before the first successful request and `Streamer.bot active` with a processed-command count afterward.

The optional local Python bridge remains available for advanced token-based or multi-provider deployments. Profiles can route channels/bots to default rooms. The provider-neutral `IChatProvider` boundary permits future EventSub, Discord, Kick, or YouTube adapters without moving command logic out of the service.
