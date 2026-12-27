# Chat Commands and Permissions

Commands are defined in `phasmo_helper/content/commands.json`; aliases, help, permissions, cooldown metadata, visibility, and enabled state are data.

- Evidence: `!ev emf5 yes`, `!ev orbs no`, `!mode 2`.
- Behavior: `!be 12 yes`, `!behavior wraith no`, `!observed 7`.
- Setup: `!map willow`, `!difficulty professional`, `!players 4`, `!setup`.
- Conditions: `!weather fog`, `!responds alone`, `!gender male`.
- Sanity and timers: `!sanity 90 85 80 75`, `!huntat 65`, `!incense`, `!hunt`, `!cooldown`.
- Community: `!guess Deildegast`, `!vote Wraith`, `!unguess`, `!unvote`, `!votes`.
- Information: `!tests Deogen`, `!ignored`.

Viewer-safe investigation commands are available to everyone by default. Moderator or higher is required for full reset, Next Round/new contract, actual-ghost confirmation, manual candidate overrides, ignore-list changes, and room lifecycle operations. Content reload remains owner-only and hidden.

Default roles are Owner, Broadcaster, Moderator, VIP, Subscriber, Follower, Viewer, and Guest. Alias commands use the same permission gate as their canonical command. Dev Admin can define custom groups and explicit permanent or expiring user grants. Denials and disabled actions take precedence.
