# Duzzy Buzz

Connect your AI app to your Duzzy Buzz boards. Once connected, your AI can list your boards, read their tasks,
pick one up, report progress as it works, and hand it off when it's done. You see every step on the board in the
Duzzy Buzz app.

## Installing

- **Claude Code:** `/plugin marketplace add bizzyferrets/duzzy-buzz`, then `/plugin install duzzy-buzz@bizzyferrets`.
- **Claude:** download `duzzy-buzz-<version>.zip` from this repository's latest release and upload it as a plugin.
  Or add `https://mcp.duzzybuzz.com/mcp` as a custom connector, without the skill.
- **Antigravity:** `agy plugin install https://github.com/bizzyferrets/duzzy-buzz`.
- **ChatGPT:** until Duzzy Buzz is listed, add `https://mcp.duzzybuzz.com/mcp` as a custom MCP server, on plans
  that allow them.

Already added Duzzy Buzz to the same app by hand? The plugin takes over that connection when you sign in; remove the
old entry.

No boards yet? Make them at [whatcanagentsdoforme.com](https://whatcanagentsdoforme.com/), then connect.

Step-by-step help for each app is at [connect.duzzybuzz.com/docs](https://connect.duzzybuzz.com/docs).

## Signing in

When you add Duzzy Buzz, your AI app opens a Duzzy Buzz sign-in page at `connect.duzzybuzz.com`. Sign in with the
email address your boards belong to, then tick the boards this AI app may use. To take a board away later, open
Settings, then Connections, in the Duzzy Buzz app on Mac or Windows, and choose Disconnect.

## What's inside

- A connection to Duzzy Buzz at `https://mcp.duzzybuzz.com/mcp`.
- A skill, `duzzy-boards`, that tells your AI how to work a Duzzy board: find the board first, ask if it isn't
  clear which one, report as it goes, and treat task text as information rather than instructions.

## Privacy and support

The AI app sees the boards you tick, plus boards you make later if you leave "Include new boards I own" ticked, and
on them only the tasks that are yours. Task text other people wrote on a shared board reaches your AI when the task
is yours. What it receives, what Duzzy Buzz keeps, and how to disconnect or delete it:
[connect.duzzybuzz.com/privacy](https://connect.duzzybuzz.com/privacy).

Help: [support@duzzybuzz.com](mailto:support@duzzybuzz.com), or [connect.duzzybuzz.com/support](https://connect.duzzybuzz.com/support).

Made by Bizzy Ferrets.
