# IMD PICKS research — Stage 1/3 (statistics)

**Question:** For the nine Tier 2 events in the IMD PICKS research request (NHL, NFL, NBA, and one boxing bout, Jake Paul vs Cédric Doumbé), what dated, attributable statistical facts exist before odds are considered: form, roster, injuries and rest, sport context, base and adverse scenarios, and counter-evidence?

**Deliverable:** `artifacts/specialist-stats.md`

**Limits:**
- Retrieved about 14:42 UTC on 24 Dec 2026. All nine events start after that time; no results exist yet.
- Web search and a few page fetches only. No official 2026 injury reports for any event were retrievable; sources conflict on several records and injury lists, and both sides are reported.
- No opponent-adjusted form metrics were found for any event. Events 4 (Rams @ Seahawks) and 7 (Spurs @ Knicks) have no usable 2026 statistical evidence.
- Start times were checked against the source-stated local times and converted to UTC. Three events have date or label conflicts (events 1, 4, 5), listed in §0 of the report.
- Copied odds are unverified third-party claims and are not used as evidence. No forecasts, picks, or grades are made in this stage.
- No login, paywall, or geographic bypass was used. No RPC endpoint was used.

# Stage 2/3 (markets)

**Deliverable:** `reports/specialist-markets.md`. A local copy is at `artifacts/specialist-markets.md`, which is not delivered.

**Question:** Which markets are supported for the nine events? The report compares 3 markets per event (winner, plus non-winner spread or total, or method and distance for boxing) across the books it could reach. It also covers lines, units, periods, settlement and OT.

**Limits:**
- Retrieved about 14:44–15:00 UTC on 24 Dec 2026.
- Only DraftKings had a full priced snapshot (through ESPN's API). FanDuel lines exist only for the NBA, without prices or a timestamp. BetMGM boxing odds were copied through Covers.
- No-vig is computed only within one book and snapshot.
- House rules weren't retrieved, so OT and draw rules are marked as inferences.
- Event 9 stays insufficient-evidence. The Stage 1 stats file isn't present in this tree.
