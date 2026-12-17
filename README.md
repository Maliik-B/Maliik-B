# Hi, I'm Maliik

Full-stack engineer and gameplay programmer. I design the systems I build: production software in TypeScript, and multiplayer and roguelike games.

- **Hiring for software?** Start with my [merged fixes in react-email](https://github.com/resend/react-email/pulls?q=is%3Apr+author%3AMaliik-B+is%3Amerged) and [Nibble](https://trynibble.app), a production platform I run.
- **Hiring for games?** Start with [Engineer's Gauntlet](https://github.com/Maliik-B/dst-engineers-gauntlet) (netcode, with measurements), [RogueEr](https://github.com/Maliik-B/RogueEr) (a multiplayer rules engine) and [Mythworn](https://github.com/Maliik-B/Mythworn) (combat systems and balance).

## Open Source

**[resend/react-email](https://github.com/resend/react-email/pulls?q=is%3Apr+author%3AMaliik-B+is%3Amerged)**: six merged fixes, each with tests.

- Five in the Tailwind component, which turns classes into CSS that email clients accept. [#3933](https://github.com/resend/react-email/pull/3933) and [#3937](https://github.com/resend/react-email/pull/3937) make theme values and variable fallbacks resolve correctly. [#3951](https://github.com/resend/react-email/pull/3951) and [#3954](https://github.com/resend/react-email/pull/3954) stop Gmail from throwing styles away over a shadow color it can't read. My #3954 also made some colors break the render, so I fixed that in [#3988](https://github.com/resend/react-email/pull/3988).
- One in the Next.js preview app: uploading a template updates the existing one instead of creating a duplicate ([#3572](https://github.com/resend/react-email/pull/3572)).

**Supabase**: my fix for non-nullable JSON column types ([#1085](https://github.com/supabase/postgres-meta/pull/1085)) is in their SDK through a maintainer's pull request that credits mine ([supabase/sdk #125](https://github.com/supabase/sdk/pull/125)).

## Nibble

**[trynibble.app](https://trynibble.app)** | Android app in closed testing on Google Play

A product recall platform I built and run on my own. It reads recalls from 33 government agencies in 11 countries and the EU, and checks each one against your household's allergens, medications, pets and vehicles.

- 40 ingest jobs (APIs, RSS, CSV, PDF, scraped pages) write into one Postgres schema, with one transaction per batch
- Found that FDA recalls classified weeks after they began never reached the database, and recovered 317 records on the first run
- Rebuilt the jobs to fail loud after a source went silently stale
- React, TypeScript, Express, PostgreSQL on Supabase, Capacitor, Stripe and RevenueCat, 14 languages

*The repository is private. I'm happy to walk through it on a call.*

## Games

- **[Engineer's Gauntlet](https://github.com/Maliik-B/dst-engineers-gauntlet)** (Lua): a co-op wave-defense mode for Don't Starve Together, [live on the Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3753820770). Against my own unoptimized version, replication churn fell from 1,500 updates a second to 0. The [netcode writeup](https://github.com/Maliik-B/dst-engineers-gauntlet/blob/main/docs/netcode-decisions.md) covers each decision.
- **[RogueEr](https://github.com/Maliik-B/RogueEr)** (TypeScript, Colyseus, Phaser 4): multiplayer poker in alpha, where players vote to change the rules each round. The server runs the game and sends each player only their own cards.
- **[Mythworn](https://github.com/Maliik-B/Mythworn)** (Godot 4, GDScript): a narrative card game in development at Oddseed Games, my own studio. It has seeded runs and a balance harness that plays the real combat engine. [mythworn.com](https://mythworn.com)
- **[Turing Tables](https://github.com/Maliik-B/turing-tables)** (React 19, TypeScript): a deckbuilder where some opponents are a live Gemini model and you score by catching the scripted ones. [Playable here](https://maliik-b.github.io/turing-tables/).

## Also

**[Waypoint IEP Server](https://github.com/Maliik-B/waypoint-mcp)** (TypeScript): an MCP server that gives Claude a lesson and one anonymized student's education plan, so it can suggest changes for that student. Built for the [Waypoint Learning Challenge](https://github.com/igoldstein19/waypoint-challenge).
