# Hi, I'm Maliik

I'm a full-stack developer in Fort Lauderdale. Most of my time goes into [Nibble](https://trynibble.app), a recall app I built and run on my own, where the fun part is normalizing messy government data that has to come out right. I also make games, mostly multiplayer and card games.

## Software

### Open source

**[resend/react-email](https://github.com/resend/react-email/pulls?q=is%3Apr+author%3AMaliik-B+is%3Amerged)**: six merged fixes, each with tests.

- Five in the Tailwind component, which turns classes into CSS that email clients accept. [#3933](https://github.com/resend/react-email/pull/3933) and [#3937](https://github.com/resend/react-email/pull/3937) make theme values and variable fallbacks resolve correctly. [#3951](https://github.com/resend/react-email/pull/3951) and [#3954](https://github.com/resend/react-email/pull/3954) stop Gmail from throwing styles away over a shadow color it can't read. My #3954 also made some colors break the render, so I fixed that in [#3988](https://github.com/resend/react-email/pull/3988).
- One in the Next.js preview app: uploading a template updates the existing one instead of creating a duplicate ([#3572](https://github.com/resend/react-email/pull/3572)).

**Supabase**: my fix for non-nullable JSON column types ([#1085](https://github.com/supabase/postgres-meta/pull/1085)) is in their SDK through a maintainer's pull request that credits mine ([supabase/sdk #125](https://github.com/supabase/sdk/pull/125)).

### Nibble

**[trynibble.app](https://trynibble.app)** | Android app in closed testing on Google Play

It reads recalls from 33 government agencies in 11 countries and the EU, and checks each one against your household's allergens, medications, pets and vehicles.

- 40 ingest jobs (APIs, RSS, CSV, PDF, scraped pages) write into one Postgres schema, with one transaction per batch
- Found that FDA recalls classified weeks after they began never reached the database, and recovered 317 records on the first run
- Rebuilt the jobs to fail loud after a source went silently stale
- React, TypeScript, Express, PostgreSQL on Supabase, Capacitor, Stripe and RevenueCat, 14 languages

*The repository is private. I'm happy to walk through it on a call.*

### Waypoint IEP Server

[An MCP server](https://github.com/Maliik-B/waypoint-mcp) in TypeScript that gives Claude a lesson and one anonymized student's education plan, so it can suggest changes for that student. Built for the [Waypoint Learning Challenge](https://github.com/igoldstein19/waypoint-challenge).

## Games

- **[Engineer's Gauntlet](https://github.com/Maliik-B/dst-engineers-gauntlet)** (Lua): a co-op wave-defense mode for Don't Starve Together, [live on the Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3753820770). Against my own unoptimized version, replication churn fell from 1,500 updates a second to 0. The [netcode writeup](https://github.com/Maliik-B/dst-engineers-gauntlet/blob/main/docs/netcode-decisions.md) covers each decision.
- **[RogueEr](https://github.com/Maliik-B/RogueEr)** (TypeScript, Colyseus, Phaser 4): multiplayer poker in alpha, where players vote to change the rules each round. The server runs the game and sends each player only their own cards.
- **[Mythworn](https://github.com/Maliik-B/Mythworn)** (Godot 4, GDScript): a narrative card game in development at Oddseed Games, my own studio. It has seeded runs and a balance harness that plays the real combat engine. [mythworn.com](https://mythworn.com)
- **[Turing Tables](https://github.com/Maliik-B/turing-tables)** (React 19, TypeScript): a deckbuilder where some opponents are a live Gemini model and you score by catching the scripted ones. [Playable here](https://maliik-b.github.io/turing-tables/).

I'm looking for a full-stack role on a small team, and I'm open to gameplay programming too. You can reach me at maliikbrn100@gmail.com.
