# Hi, I'm Maliik

Full-stack engineer and gameplay programmer. I design the systems I build: production software in TypeScript, and multiplayer and roguelike games.

- **Hiring for software?** Start with [Nibble](https://trynibble.app) (a production platform I run) and my [merged fixes in react-email](https://github.com/resend/react-email/pulls?q=is%3Apr+author%3AMaliik-B+is%3Amerged).
- **Hiring for games?** Start with [Engineer's Gauntlet](https://github.com/Maliik-B/dst-engineers-gauntlet) (netcode, with measurements), [RogueEr](https://github.com/Maliik-B/RogueEr) (a multiplayer rules engine) and [Mythworn](https://github.com/Maliik-B/Mythworn) (combat systems and balance).

## Software

### Nibble: Food & Product Safety Platform

**[trynibble.app](https://trynibble.app)** | Android app in closed testing on Google Play

A production PWA that aggregates food, drug, device, product, and vehicle recalls from government agencies in 11 countries and the EU. Users get personalized safety alerts based on dietary needs, allergies, and location.

- **Frontend:** React + TypeScript, 14 languages, Capacitor for Android
- **Backend:** Express.js API with 40 automated ingestion pipelines sourcing data from 33 government agencies, including FDA, Health Canada, FSANZ, TGA and the EU's Safety Gate and RASFF
- **Data:** PostgreSQL via Supabase, full keyword extraction and classification
- **Monetization:** Stripe + RevenueCat (subscription model)

`40 data pipelines` | `11 countries and the EU` | `14 languages`

*Private repository, available for code walkthrough in interviews.*

---

### [Waypoint IEP Server](https://github.com/Maliik-B/waypoint-mcp): MCP Server for Education

An MCP server that helps teachers differentiate instruction for students with Individualized Education Programs (IEPs). Given a lesson and a student's IEP, the server provides Claude with structured context to produce specific, actionable instructional modifications.

- TypeScript, Model Context Protocol (official TypeScript SDK)
- Accommodation matrices and lesson modifications for one anonymized student's IEP, over resource URIs designed for more
- Structured IEP data parsing, lesson plan analysis, and self-regulation checkpoints
- Built for the [Waypoint Learning Challenge](https://github.com/igoldstein19/waypoint-challenge)

`10 tools` | `12 resources` | `6 prompts`

---

## Open Source

**[resend/react-email](https://github.com/resend/react-email/pulls?q=is%3Apr+author%3AMaliik-B+is%3Amerged)**, contributor. Six merged fixes, each with tests:

- Five in the Tailwind component, which turns classes into CSS that email clients accept. Two make theme values and variable fallbacks resolve correctly ([#3933](https://github.com/resend/react-email/pull/3933), [#3937](https://github.com/resend/react-email/pull/3937)). Two stop Gmail from throwing styles away over a shadow color it can't read ([#3951](https://github.com/resend/react-email/pull/3951), [#3954](https://github.com/resend/react-email/pull/3954)). One stops a shadow color it can't convert from breaking the whole render ([#3988](https://github.com/resend/react-email/pull/3988)).
- One in the preview server: uploading a template updates the existing one instead of creating a duplicate ([#3572](https://github.com/resend/react-email/pull/3572)).

**Supabase**

- **[supabase/postgres-meta #1085](https://github.com/supabase/postgres-meta/pull/1085)**: A fix so NOT NULL json/jsonb columns generate as `NonNullable<Json>`, ported with credit into **[supabase/sdk #125](https://github.com/supabase/sdk/pull/125)** (merged Aug 31 2026) when type generation moved to the shared `@supabase/postgrest-typegen` package.
- **[supabase/postgres-meta #1083](https://github.com/supabase/postgres-meta/pull/1083)** and **[supabase/supabase-js #2461](https://github.com/supabase/supabase-js/pull/2461)**: A `bigint_as` type-generation option for int8/numeric columns, so values past 2^53 stay lossless. Reshaped in review with a Supabase maintainer. #1083 was closed Sep 7 2026 when type generation moved out of postgres-meta; the end-to-end int8 precision test in #2461 is open.

---

## Games

### [Engineer's Gauntlet](https://github.com/Maliik-B/dst-engineers-gauntlet): Don't Starve Together Netcode Mod

**[Live on the Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3753820770)** | Co-op wave defense

A co-op wave-defense mode for Don't Starve Together, built as a netcode portfolio piece. Escalating attacker waves path to a defended Engine, and players hold the line with buildable auto-turrets and a commandable minion.

- Server-authoritative Lua: waves, spawning, AI, damage, and win/lose run on the master sim; clients send validated intent only
- Quantized netvars diffed on real change for persistent state, one batched RPC per wave for transient events
- Measured A/B against a deliberately naive mode, toggled live with one `c_naive` flag on the same ~300-attacker scene: netvar churn 1,500/s to 0/s, off-screen updating entities 326 to 29
- [Netcode writeup](https://github.com/Maliik-B/dst-engineers-gauntlet/blob/main/docs/netcode-decisions.md) with `file:line` evidence for each decision

`Lua` | `DST mod API` | `server-authoritative` | `shipped`

---

### [RogueEr](https://github.com/Maliik-B/RogueEr): Multiplayer Poker Roguelike

A multiplayer poker game where the rules mutate every round. Players vote on rule changes that alter hand rankings, card properties, and win conditions.

- TypeScript monorepo: Phaser 4 (client) + Colyseus (server) + shared game logic
- 30-rule mutation system across 3 categories (hierarchy, card property, composition)
- 4-stage hand evaluation pipeline with immutable state
- Full betting engine; anyone joining a full or in-progress table watches as a spectator

`30 rule mutations` | `14-phase state machine` | `4-stage evaluation pipeline`

---

### [Mythworn](https://github.com/Maliik-B/Mythworn): Narrative Roguelike Deckbuilder

**[mythworn.com](https://mythworn.com)** | In development at Oddseed Games

A roguelike deckbuilder in Godot 4 where your Passion, not your morality, decides who you become. One meter swings a keeper between two selves, and the damage, the card rewards and the deck follow it. A pledge made at Camelot's gate reshapes the map before you walk it.

- GDScript, Godot 4.4: cards and enemy moves built from one set of effect classes
- Seeded runs on five independent random streams, with a same-seed proof to diff between commits
- A headless balance harness that plays the real combat engine with a planning player, and checks its own model against the engine card by card
- A content linter whose every rule is proved against a planted bug

`seeded runs` | `balance harness` | `self-testing linter` | `700+ behaviour checks`

---

### [Turing Tables](https://github.com/Maliik-B/turing-tables): Roguelite Deckbuilder vs a Live LLM

**[Playable](https://maliik-b.github.io/turing-tables/)** | Built for the June Solstice Game Jam

A roguelite deckbuilder where you interrogate AI opponents. With your own free Gemini key, about 70% of the thinking machines' moves are live Google Gemini calls and the rest are deterministic scripts, and you score by catching the fakes, a playable Turing test. Without a key it plays free against the scripted brain.

- React 19 + TypeScript + Vite + Tailwind, fully static (GitHub Pages), no backend
- A ladder of Gemini opponents (2.5 Flash-Lite / 3.6 Flash / 3.6 Flash with thinking on), with backup models paced to Google's free-tier limits and a scripted fallback when all are spent
- All visuals hand-built in CSS/SVG, audio synthesized via Web Audio, CSP locked to Google only

`React 19` | `TypeScript` | `Gemini API` | `shipped`

---

## Tech Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-008CDD?logo=stripe&logoColor=white)
![Godot](https://img.shields.io/badge/Godot-478CBF?logo=godotengine&logoColor=white)
![GDScript](https://img.shields.io/badge/GDScript-478CBF?logo=godotengine&logoColor=white)
![Lua](https://img.shields.io/badge/Lua-2C2D72?logo=lua&logoColor=white)
![Phaser](https://img.shields.io/badge/Phaser-8B0000)
