# IMD PICKS research — Stage 2/3 (markets specialist)

Retrieved 24 Dec 2026, about 14:44–15:00 UTC. Every event starts after that time, so nothing here is post-start evidence.
No picks, forecasts, grades or calibration are made here. Labels: **[FACT]** read directly from a named source at the time shown ·
**[COPIED]** odds quoted by a third-party article (an unverified claim) · **[INFER]** my inference · **[GAP]** not found or not verifiable.

## 0. Inputs and gaps in the inputs
- **[GAP] Stage 1 `artifacts/specialist-stats.md` is not in this working tree.** Only its README was committed; `artifacts/` is not delivered. So this report could not cross-read the Stage 1 statistics. The Stage 1 README mentions date or label conflicts for events 1, 4 and 5. Section 1 checks those against ESPN.
- Books I tried: **DraftKings** (through ESPN's public core odds API: a full snapshot of all 8 team games, including prices). **FanDuel** (its research page: lines and moneylines, no spread or total prices, no timestamp). **BetMGM** (through a Covers article: boxing only). **Oddschecker** and **Oddspedia**: HTTP 403, nothing read. DraftKings' own API: Access Denied. ESPN site summary API: Access Denied. ESPN core odds providers 25/31/36/38/40/41/43/45/58/59/200/1002/1004/2000: "no instance found". No login, paywall or geo bypass was attempted.
- **No-vig rule applied:** I compute no-vig only inside one DraftKings snapshot (same book, same time, same rules). I compute none across books. FanDuel prices are partial, so I don't compute no-vig for them.

## 1. Event verification (ESPN core API `sports.core.api.espn.com/v2/sports/<sport>/leagues/<league>/events/<id>`)
| # | event.id | ESPN name | ESPN date (UTC) | status | matches brief |
|---|---|---|---|---|---|
| 1 | hockey/nhl:espn:401892997 | Toronto Maple Leafs at Montreal Canadiens | 2026-12-27T00:00Z | STATUS_SCHEDULED | yes |
| 2 | football/nfl:espn:401873141 | Green Bay Packers at Chicago Bears | 2026-12-25T18:00Z | STATUS_SCHEDULED | yes |
| 3 | football/nfl:espn:401873142 | Buffalo Bills at Denver Broncos | 2026-12-25T21:30Z | STATUS_SCHEDULED | yes |
| 4 | football/nfl:espn:401873143 | Los Angeles Rams at Seattle Seahawks | 2026-12-26T01:15Z | STATUS_SCHEDULED | yes (Dec 25, 8:15 p.m. ET) |
| 5 | football/nfl:espn:401873145 | Cincinnati Bengals at Indianapolis Colts | 2026-12-26T21:30Z | STATUS_SCHEDULED | yes |
| 6 | football/nfl:espn:401873153 | San Francisco 49ers at Kansas City Chiefs | 2026-12-27T21:25Z | STATUS_SCHEDULED | yes |
| 7 | basketball/nba:espn:401909097 | San Antonio Spurs at New York Knicks | 2026-12-25T17:00Z | STATUS_SCHEDULED | yes |
| 8 | basketball/nba:espn:401909099 | Philadelphia 76ers at Los Angeles Lakers | 2026-12-25T22:00Z | STATUS_SCHEDULED | yes |
| 9 | boxing:research:r-d93780b2…304203bec88db1c187e82b1c303c | Jake Paul vs Cédric Doumbé | 2026-12-24T19:00Z | not started at retrieval | yes, see §3 |

**[FACT]** For events 1, 4 and 5, the ESPN feed agrees with the brief's names and UTC times. Any conflict Stage 1 found is not in the ESPN feed.
FOX Sports (DraftKings, updated Dec 23 2026 11:23 a.m. ET) lists Rams @ Seahawks as a Dec 25 game. That matches 01:15Z on Dec 26.

## 2. Team games — DraftKings snapshot via ESPN (`…/competitions/<id>/odds`, provider id 100 "DraftKings", read ~14:44 UTC 24 Dec)
Three markets per game: moneyline (winner), point/puck spread (a non-winner market), and game total (a non-winner market). Away / home order. Hold is the overround. No-vig is proportional, same snapshot.

| Market | DK price (away / home, or over / under) | hold | no-vig |
|---|---|---|---|
| 1 NHL TOR@MTL moneyline | +160 / −192 | 4.2% | 36.9% / 63.1% |
| 1 puck line TOR +1.5 / MTL −1.5 | −162 / +136 | 4.2% | 59.3% / 40.7% |
| 1 total 6.5 goals O/U | +110 / −130 | 4.1% | 45.7% / 54.3% |
| 2 GB@CHI moneyline | +145 / −172 | 4.1% | 39.2% / 60.8% |
| 2 spread GB +3.5 / CHI −3.5 | −119 / −101 | 4.6% | 52.0% / 48.0% |
| 2 total 48.5 points O/U | −104 / −115 | 4.5% | 48.8% / 51.2% |
| 3 BUF@DEN moneyline | −180 / +151 | 4.1% | 61.7% / 38.3% |
| 3 spread BUF −3 / DEN +3 | −117 / −102 | 4.4% | 51.6% / 48.4% |
| 3 total 52.5 O/U | −108 / −111 | 4.5% | 49.7% / 50.3% |
| 4 LAR@SEA moneyline | +175 / −210 | 4.1% | 34.9% / 65.1% |
| 4 spread LAR +3.5 / SEA −3.5 | −109 / −110 | 4.5% | 49.9% / 50.1% |
| 4 total 40.5 O/U | −103 / −116 | 4.4% | 48.6% / 51.4% |
| 5 CIN@IND moneyline | −372 / +296 | 4.1% | 75.7% / 24.3% |
| 5 spread CIN −7.5 / IND +7.5 | −106 / −113 | 4.5% | 49.2% / 50.8% |
| 5 total 53.5 O/U | −119 / −101 | 4.6% | 52.0% / 48.0% |
| 6 SF@KC moneyline | −177 / +148 | 4.2% | 61.3% / 38.7% |
| 6 spread SF −3 / KC +3 | −114 / −105 | 4.5% | 51.0% / 49.0% |
| 6 total 47.5 O/U | −101 / −119 | 4.6% | 48.0% / 52.0% |
| 7 SA@NYK moneyline | −177 / +148 | 4.2% | 61.3% / 38.7% |
| 7 spread SA −4.5 / NYK +4.5 | −107 / −113 | 4.7% | 49.4% / 50.6% |
| 7 total 214.5 O/U | −110 / −110 | 4.8% | 50.0% / 50.0% |
| 8 PHI@LAL moneyline | +125 / −149 | 4.3% | 42.6% / 57.4% |
| 8 spread PHI +3.5 / LAL −3.5 | −107 / −113 | 4.7% | 49.4% / 50.6% |
| 8 total 223.5 O/U | −109 / −111 | 4.8% | 49.8% / 50.2% |

### Second book, cross-check of lines only (no cross-book no-vig)
- **[COPIED] FanDuel** research page "NBA predictions odds 12-25-2026" (fanduel.com/research/nba-predictions-odds-12-25-2026). It has no timestamp; the page says "2mo". Spurs −4.5, total 214.5, ML Spurs −188 / Knicks +158. Lakers −3.5, total 223.5, ML Lakers −154 / 76ers +132. The spread and total numbers match DK. The MLs differ by about 5–11 cents. **[INFER]** The page's age is unclear and its lines equal DK's to the half point, so its independence and timing are unverified.
- **[COPIED] DraftKings via FOX Sports** (updated 2026-12-23 11:23 ET): CHI −3.5 / 48.5 / CHI −175 GB +147; BUF −3 / 52.5 / BUF −175 DEN +147; SEA −3.5 / 40.5 / SEA −191 LAR +160. The lines match the ESPN-DK snapshot. The MLs moved slightly by 24 Dec.
- **[COPIED]** SI (DraftKings, undated) has GB +4.5 / CHI −4.5 at 48.5, and an earlier +3.5 / 49.5. FanDuel and Fox (Aug 2026) have a stale SA −1.5 / 227.5 and NYK −1.5. These conflict with the live feed and are treated as stale.
- **[GAP]** I found no second-book line for NHL event 1 or NFL events 5 and 6.
- **[GAP]** The ESPN "open" fields are suspect. Every NFL and NBA game shows an open spread of ±1.5. NBA open totals are 229.5 and 234.5 against 214.5 and 223.5 now. I don't use line movement as evidence.

### Settlement, period and OT (team games)
- **[FACT]** The ESPN feed gives full-game markets only. It labels no period. The units are points (NFL, NBA), goals (NHL) and American odds.
- **[INFER, unverified]** I could not retrieve DraftKings' house rules page in this run. The usual US-book conventions are these, and Stage 3 must confirm them before relying on them:
  - NFL and NBA moneyline, spread and total include overtime.
  - An NFL regular-season tie voids a 2-way moneyline.
  - NFL −3 / +3 can push on an exact 3-point margin. The .5 lines cannot push.
  - The NHL moneyline includes OT and the shootout. A shootout win counts as one goal for the puck line and the total.
  - NHL regulation-only (3-way) markets are separate, and this snapshot did not cover them.
- **[INFER]** In every team game here, spread and total no-vig prices sit near 50/50 after the hold. That fits efficient key-number lines. Nothing in this one-book snapshot shows a mispriced market.

## 3. Event 9 — Jake Paul vs Cédric Doumbé (boxing)
**Customer fields, kept exactly:** market = "Swarm chooses the best supported market"; period = "To be verified by the Swarm"; selection = "" (blank, so the Swarm chooses).

**[FACT] Event check, primary source:** MVP page (mostvaluablepromotions.com/jake-paul-vs-cedric-doumbe-prime-video-dazn-pay-per-view/, dated Dec 4 2026):
- Thursday Dec 24 2026, Coca-Cola Arena, Dubai.
- **Main card 2 p.m. ET / 11 a.m. PT = 19:00 UTC.** This matches the brief's 2026-12-24T19:00:00.000Z, and it is the main card opening, not the ring walk.
- Professional boxing, eight rounds, cruiserweight (200 lb), 10 oz gloves. Prime Video and DAZN PPV.

**[FACT] Rules:** this is boxing under boxing rules. It is not kickboxing, MMA or hybrid. A boxing preview cited in search says Doumbé's kicks, knees and clinch work are off the table. Bet365 news also lists 8 × 3-minute rounds and 10 oz gloves. **[GAP]** The MVP page says nothing about draws, scoring or the commission.

**[COPIED] Odds, BetMGM via Covers** (covers.com/boxing/jake-paul-vs-cedric-doumbe-predictions-picks-odds-dec-24-2026, "odds as of Dec 21", page updated Dec 24 07:14 ET):
| Market | Prices | hold | no-vig (same book/time) |
|---|---|---|---|
| Winner, 2-way (draw not priced) | Paul −227 / Doumbé +165 | 7.2% | 64.8% / 35.2% |
| Method: Paul KO/TKO, Doumbé KO/TKO, Paul decision, Doumbé decision | +225 / +300 / +150 / +700 | 8.3% | 28.4% / 23.1% / 36.9% / 11.5% (draw left out) |
| Goes the distance Yes / No | −125 / −110 | 7.9% | 51.5% / 48.5% |

Other **[COPIED]** claims I didn't verify: Covers November, Paul −700. Oddspedia, Paul −250 / Doumbé +175. Oddschecker Dec 14, 8/15 vs 23/10. Oddschecker Dec 22, "KO 21/5 vs 9/1 on the scorecards" (the side isn't clear). Bet365, Paul R5 at 14/1. The prices range widely, from −700 to −227, so the market is not stable.

**Draw, method and distance settlement — comparison [INFER, unverified]:**
- A 2-way winner market at US books usually voids on a draw.
- A 3-way market prices the draw separately.
- In "goes the distance", a draw at the final bell usually settles Yes.
- "Decision" in a method market usually covers unanimous, split and majority decisions. Technical decisions often settle as decision too, but books differ.
- Total-rounds markets settle at 1:30 of the round for a .5 line.
- I read none of BetMGM's or other books' boxing rules in this run.

**Stage 2 status for event 9:** the event, start and rules are verified, but the odds are not. Only one book (BetMGM) was readable, and only as a copied third-party quote two to three days old. The draw and settlement rules are also unverified. So the brief's fallback applies until Stage 3 verifies a book directly:
`primary = {decision: 'insufficient-evidence', why: 'only copied BetMGM odds (Dec 21) via Covers; no second book readable (Oddschecker/Oddspedia 403); draw/method/distance settlement rules not verified'}, markets = [], alternatives = [], no forecasts.`

## 4. Summary per event (for Stage 3)
| # | verified | books with prices | markets compared | status |
|---|---|---|---|---|
| 1 | yes | DK only | ML, puck line, total | one book; OT and shootout rules unverified |
| 2–4 | yes | DK and DK-via-FOX (same book) | ML, spread, total | one independent book; lines agree on Dec 23 |
| 5–6 | yes | DK only | ML, spread, total | one book |
| 7–8 | yes | DK and FanDuel (lines only, undated) | ML, spread, total | two books with matching lines; FD timing unverified |
| 9 | event yes, odds no | BetMGM (copied) | winner, method, distance | insufficient-evidence (see §3) |

## 5. Unanswered questions
1. What are DraftKings' and BetMGM's written house rules for OT, ties, NHL shootout, and boxing draw or technical decision?
2. Do FanDuel prices with a timestamp exist for events 1–6, or BetMGM or Caesars prices for any team game?
3. Where are the Stage 1 statistics (`specialist-stats.md`)? I couldn't cross-read them.
4. What are the commission, the judges, and whether a draw is possible under the Dubai sanctioning body (Paul vs Doumbé)?

## Sources
- ESPN core API, events and odds: `https://sports.core.api.espn.com/v2/sports/{hockey/leagues/nhl|football/leagues/nfl|basketball/leagues/nba}/events/<id>/competitions/<id>/odds`
- MVP: https://www.mostvaluablepromotions.com/jake-paul-vs-cedric-doumbe-prime-video-dazn-pay-per-view/
- Covers (BetMGM): https://www.covers.com/boxing/jake-paul-vs-cedric-doumbe-predictions-picks-odds-dec-24-2026
- FOX Sports (DraftKings): https://www.foxsports.com/stories/nfl/2026-nfl-christmas-odds-lines-spreads-what-know-all-4-games
- FanDuel Research: https://www.fanduel.com/research/nba-predictions-odds-12-25-2026
- SI: https://www.si.com/betting/packers-vs-bears-prediction-odds-spread-injuries-trends-for-christmas-day-in-nfl-week-16-2026
- Search-listed only, not fetched: oddschecker.com (403), oddspedia.com (403), news.bet365.com, thescore.com
