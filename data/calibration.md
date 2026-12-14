# Calibration log

## 2026-08-25 — first run, Sonnet 5 research subagents (23 titles, 3 agents)

Orchestrator (Fable 5) re-checked all 7 `estimated` entries plus 2 `streamer`
claims by fetching the cited listing pages directly.

| Title | Sonnet said | Check result | Verdict |
|---|---|---|---|
| Amandaland | TV-14, streamer (Amazon "16+") | Amazon 16+ confirmed — but that is an age tier, not a TV rating. Source mislabelled; 16+ w/ foul language + BBFC 15 sitcom → TV-MA | **Corrected** → TV-MA, estimated |
| Jimmy O. Yang: Finally Home | PG-13, estimated | Apple TV: Unrated. Prime Video: 16+ "foul language". Profanity-driven stand-up is R under the guidelines, not PG-13 | **Corrected** → R, estimated |
| There's Something Wrong with the Children | R, estimated | Common Sense: NR, frequent f-word, bloody stabbings, weed → R | Agree |
| The Twelve (AU) | TV-MA, estimated | JustWatch US: not available in US, 18+ | Agree |
| One Night (2023) | TV-MA, estimated | JustWatch page 404; AU MA15+ (sexual violence, self-harm) | Agree |
| Behind the Rage | PG-13, estimated | Kanopy page would not load; no US TV rating found | Agree (unverified) |
| Sword And Scale | TV-MA, estimated | Not re-checked (no listing exists) | Agree on content |
| Have You Seen Andy? | TV-14, streamer (HBO Max via JustWatch) | HBO Max page shows no rating in fetched HTML; Apple says PG. Kept TV-14 | Agree, unverified |
| Streamer claims (Tubi/Apple/Netflix/PBS/Paramount+) | 12 titles | Not individually re-fetched; agents cited direct provider URLs | Trusted |

**Result:** 5/7 estimates agreed; 2 corrected. Both misses were the same
failure mode — treating Amazon's "16+" age tier as a TV rating, and
under-rating profanity-heavy stand-up. Streamer-lookup work was excellent
(15 of 23 titles got a real US rating). **Decision: keep Sonnet as default.**
Added guidance to the skill prompt about Amazon age tiers.

## 2026-08-30 — second run, Sonnet 5 research subagents (8 titles, 2 agents)

Orchestrator (Fable 5) re-checked the 1 `streamer` claim and the 2 weakest
`estimated` entries. IMDb Parents Guide pages returned 403 to the orchestrator
(agents had fetched them successfully), so checks used Tubi / Prime / Shudder.

| Title | Sonnet said | Check result | Verdict |
|---|---|---|---|
| Grave Encounters | TV-MA, streamer (Tubi) | Tubi page shows literal "TV-MA" | Agree, verified |
| Hellbender | PG-13, estimated | Prime 16+ with "violence, foul language"; Sonnet's own note said IMDb profanity "Moderate" (multiple f-words = R per guidelines) | **Corrected** -> R |
| One Cut of the Dead | R, estimated | Prime 16+ "violence, alcohol use"; comedic but persistent dismemberment gore; BBFC 15 / FSK 16 | Agree (PG-13 alt noted) |
| When Evil Lurks, Act of Killing, No Bears, Philadelphia Story, Shop Around the Corner | estimated | Rationale + foreign hints consistent with guidelines | Agree, not re-fetched |

**Result:** 7/8 agreed; 1 corrected. The miss is the same under-rating-profanity
pattern seen on 2026-08-25 (Prime "16+ foul language" should push to R).
Correct age-tier handling this time — no tier was mislabelled as a rating.
**Decision: keep Sonnet as default.**

## 2026-09-08 — Sonnet 5 research subagent (3 titles, 1 agent)

No `estimated` entries this run (2 official via TMDB, 3 `streamer`). Orchestrator
(Fable 5) re-fetched all 3 cited Prime Video US pages.

| Title | Sonnet said | Check result | Verdict |
|---|---|---|---|
| All or Nothing: Manchester City | TV-MA, streamer (Prime) | Page shows literal "TV-MA", 16+ tier, "alcohol use, foul language" | Agree, verified |
| Decades in Sports | TV-14, streamer (Prime) | Page shows literal "TV-14", 13+ tier on episodes | Agree, verified |
| A Beautiful Obsession | TV-MA, streamer (Prime) | Page shows literal "TV-MA", 16+ tier, "foul language" | Agree, verified |

**Result:** 3/3 verified. Age tiers correctly treated as hints, not ratings.
**Decision: keep Sonnet as default.**

## 2026-09-14 — Sonnet 5 research subagent (2 titles, 1 agent)

Both titles came back `estimated` (no MPAA, no literal streamer rating).
Orchestrator (Fable 5) re-checked both by fetching Apple TV US, MUBI, and
searching Shudder/AMC+ listings (Shudder page renders client-side; empty HTML).

| Title | Sonnet said | Check result | Verdict |
|---|---|---|---|
| Rosebush Pruning | R, estimated (medium) | Apple TV US: Unrated. MUBI: generic "MATURE" badge only. BBFC 18 (sexual violence, strong sex, nudity). R is the right US call; NC-17 unlikely for an arthouse MUBI release | Agree, verified |
| Tigers Are Not Afraid | R, estimated (high) | Apple TV US: "Unrated", 15+ tier. Prime 16+. Common Sense: multiple f-words, child-involved violence/gore | Agree, verified |

**Result:** 2/2 agreed. Age tiers (Apple 15+, Prime 16+) and MUBI's "MATURE"
badge were all correctly treated as hints, not ratings. **Decision: keep
Sonnet as default.**

## 2026-09-17 — Sonnet 5 research subagent (1 title, 1 agent)

Only 1 title needed research (2 of 3 had an official US rating from OMDb).
No `estimated` entries this run. Orchestrator (Fable 5) re-fetched the cited
Tubi page and independently verified the Hulu rating.

| Title | Sonnet said | Check result | Verdict |
|---|---|---|---|
| The Thief of Bagdad (1924) | TV-PG, streamer (Tubi) | Tubi page shows literal "TV-PG"; year 1924, dir. Raoul Walsh, starring Douglas Fairbanks — confirmed NOT the 1940 Technicolor remake | Agree, verified |
| Pizza Movie (2026) | n/a — official via OMDb | Hulu press listing confirms TV-MA | Agree, verified |

**Result:** 1/1 agreed. The identified risk on this title was confusing the
1924 silent with the 1940 remake; the agent checked year/director/star on each
Tubi listing before citing it, which is the right habit for remade titles.
Correctly applied precedence rule 2 (real streamer TV rating beats an MPAA
estimate) rather than estimating PG for a pre-1968 film.
**Decision: keep Sonnet as default.**

## 2026-09-21 — Sonnet 5 research subagent (1 title, 1 agent)

No official US rating (TMDB US "NR", OMDb "Not Rated"). No `estimated`
entries. Orchestrator (Opus 5) re-fetched the cited Prime Video US page directly.

| Title | Sonnet said | Check result | Verdict |
|---|---|---|---|
| Valhalla Rising (2009) | TV-MA, streamer (Prime), medium | Prime Video US page shows literal "TV-MA", "nudity, violence, foul language"; confirmed Refn / Mads Mikkelsen film. Agent's medium confidence was only due to needing a text proxy to read the page; raised to high after direct fetch | Agree, verified |

**Result:** 1/1 agreed. Correctly checked for a Blu-ray MPAA rating before
falling through to streamer, and distinguished the literal TV-MA from Prime's
age tiers. **Decision: keep Sonnet as default.**

## 2026-09-27 — Sonnet 5 research subagents (12 titles, 2 agents)

Lookup found 1 "official" rating (Ice Cream Man, TMDB NC-17), which turned out
to be bogus. Orchestrator (Opus 5) re-fetched every cited streamer page and
re-checked all 6 of batch A's estimates against Tubi / AMC+ / Apple.

| Title | Sonnet said | Check result | Verdict |
|---|---|---|---|
| Great British Bake Off | TV-14, streamer (Netflix) | Netflix HTML shows TV-14 (maturity value 90) | Agree, verified |
| Monster Preacher / Scream, Queen! / The Vourdalak | TV-14 / TV-MA / TV-MA, streamer | Apple TV / Tubi / Tubi pages show literal ratings | Agree, verified (3) |
| Abbott and Costello Meet Frankenstein | PG, estimated | **Tubi lists TV-PG.** The agent said it checked streamers but missed Tubi | **Corrected** → TV-PG, streamer |
| Influencers (2025) | R, estimated | **AMC+ page meta contentRating = TV-MA** | **Corrected** → TV-MA, streamer |
| Mondo Cane ("A Dog's Life") | R, estimated | Tubi shows literal R | Same rating, source relabelled → streamer |
| Cropsey | PG-13, estimated (cited Tubi PG-13) | Tubi shows literal PG-13, which counts as streamer per guidelines | Same rating, source relabelled → streamer |
| Ice Cream Man (2026) | NC-17, estimated | Agent correctly debunked TMDB's NC-17 (film is deliberately Unrated). No streamer rating found | Agree; flagged R as the alternative for the user |
| Come and See | R, estimated | Criterion/Apple Unrated; no TV rating found | Agree |
| Jethica, The Long Walk (2019) | R / PG-13, estimated | Not re-fetched; rationale fits guidelines | Agree, unverified |

**Result:** content judgment was right on every title. Batch B's streamer
work was perfect. Batch A under-searched streamers: it missed 2 literal
streamer ratings (Tubi, AMC+) and labelled 2 literal Tubi MPAA letters as
`estimated`. Only one of those misses changed the actual rating level
(Influencers R → TV-MA). The fix is prompt guidance, not a model change.
Added to the skill: always fetch the Tubi and AMC+/Shudder pages directly,
and treat a literal MPAA letter on a streamer as `streamer`.
**Decision: keep Sonnet as default.**

## 2026-10-08 — Sonnet 5 research subagents (6 titles, 2 agents)

Lookup's one "official" hit (I Saw the Devil, TMDB US R) was a Sundance
premiere entry, not an MPA cert, so it was sent to research too. Orchestrator
(Opus 5.5) re-fetched every cited streamer page and re-checked all 3 estimates.

| Title | Sonnet said | Check result | Verdict |
|---|---|---|---|
| I Saw the Devil | TV-MA, streamer (Tubi/Shudder) | Tubi page shows TV-MA; agent also correctly debunked TMDB's festival "R" | Agree, verified |
| The Iceman Confesses | TV-MA, streamer (Hulu/HBO Max) | Hulu page shows TVMA | Agree, verified |
| Man Finds Tape | TV-MA, streamer (Tubi) | Tubi page shows TV-MA | Agree, verified |
| Mad Monster Party? | G, estimated | **Netflix lists TV-PG.** The agent checked Plex/Apple/Roku/Amazon but not Netflix (or Tubi) | **Corrected** → TV-PG, streamer |
| There Are Monsters | PG-13, estimated | A review quotes f-bombs in dialogue; the IMDb Parents Guide reportedly marks profanity/violence/fright "Severe" (IMDb 403s fetches, so this is unverified); JP R15+, UK 15. The agent based its rating on gore alone and ignored language | **Corrected** → R, estimated, medium |
| Jamie's 20 Minute Meals | TV-G, estimated | Sibling formats TV-G on Roku; no US release | Agree, unverified |

**Result:** 4/6 agreed. All 3 streamer pickups were correct, and the TMDB
festival-rating trap was caught. Two misses: (1) another missed streamer
listing (Netflix), the same failure as 2026-09-27, because agents work through
a fixed list of streamer sites instead of finding where the title actually
streams; (2) one content estimate weighted gore and ignored language. Fix: the
skill now has agents start from the JustWatch / Reelgood US page to list every
US streamer carrying the title, then fetch each one, and look at language and
gore separately when estimating. Orchestrator spot-checks caught both misses.
**Decision: keep Sonnet as default; if the next run with the new prompt still
misses a streamer, escalate to opus.**

## 2026-10-19 — Sonnet 5 research subagent (4 titles, 1 agent)

Lookup's two official hits (Katseye: Wild Hearts PG-13 via TMDB digital
cert; Black Clover TV-14 via TMDB US) were verified by the orchestrator
(Fable 5.1) against the Disney+ listing and US home-video/Rotten Tomatoes
listings. Both held. All four research results were re-checked.

| Title | Sonnet said | Check result | Verdict |
|---|---|---|---|
| The Dark and the Wicked | R, estimated, high | CSM confirms f-bombs, heavy gore, brief nudity; BBFC 18. Shudder/AMC+ pages are JS shells with no readable rating (agent and orchestrator both failed); Prime shows only 16+ tier; not on Tubi | Agree |
| Whispers in the Woods | PG, estimated, medium | Nature doc, IE PG; no US streamer | Agree, unverified |
| Danila Poperechny: FUN/LIFE | R, estimated, low | YouTube-only Russian stand-up; no US listing anywhere | Agree, unverified |
| The Forsytes | TV-14, estimated, medium | **PBS Distribution's Season 1 DVD is rated TV-14** (multiple library catalogs). Same rating, but the agent missed an official source | Agree on rating; source upgraded → official-tv |

**Result:** 4/4 agreed on the rating. No streamer miss this run — the
JustWatch-first procedure worked (agent correctly identified Shudder/AMC+/
Prime/Apple as the only carriers and that none shows a literal rating).
One source miss: PBS home-video ratings are an official US TV source for
Masterpiece/PBS shows and the agent didn't look for them. Note for the
skill: for PBS shows, check PBS Distribution DVD listings (library
catalogs carry the rating) when pbs.org pages show none.
**Decision: keep Sonnet as default.**

## 2026-10-25 — Sonnet 5 research subagents (7 titles, 2 agents: 4 movies / 3 shows)

Lookup found no official US rating for any title. Orchestrator (Fable 5.1)
re-checked every result.

| Title | Sonnet said | Check result | Verdict |
|---|---|---|---|
| Harpoon | TV-MA, streamer (Tubi), medium | Tubi page fetched: TV-MA visible in title metadata. Pluto TV-14 is an edited cut | Agree; confidence raised to high |
| Pyewacket | TV-MA, streamer (AMC+/Sundance Now), medium | AMC+ page fetched: TV-MA under "Rating" | Agree; confidence raised to high |
| The Fly (1958) | PG, estimated, medium | JustWatch US: Prime Video / fuboTV subscription only (age tier, no literal rating); not on Tubi; an undated blog's "on Max" claim is stale. Hays-era "Approved", GB PG | Agree |
| Steal This Story, Please! | PG-13, estimated, low | Kids First recommends 12–18; Film Threat notes a "bitch" exchange; archival protest/massacre footage; NR in theaters, rent/buy only | Agree |
| The War Between the Land and the Sea | TV-14, estimated, medium | Agent skipped the Disney+ page; orchestrator confirmed the show still has no Disney+ US release as of Oct 2026 (CultBox May 2026, no date since), so no streamer rating exists. TMDB content-ratings page 404s | Agree |
| The Northumbria Mysteries | TV-PG, estimated, low | BBC One 2pm daytime slot confirmed (pre-watershed); no US distributor yet | Agree; confidence raised to medium on the daytime-slot evidence |
| Clodagh: Cooking at Home | TV-G, estimated, medium | ITV1 Saturday-noon cookery show | Agree, unverified |

**Result:** 7/7 agreed on the rating; two streamer hits verified. The show
agent was thin (web search only, 8 tool calls, skipped Disney+/BritBox
pages it was told to fetch) but its conclusions held because the titles
simply have no US carrier yet. Movie agent followed the JustWatch-first
procedure correctly and found both streamer ratings.
**Decision: keep Sonnet as default.** Watch for the show agent's shortcut
pattern on a run where a BBC title *is* on a US streamer.

## 2026-11-12 — Sonnet 5 research subagents (9 titles, 2 agents: 5 / 4, all movies)

Lookup's one "official" hit (RRR, TMDB US R) was a Netflix digital entry,
not an MPA cert, so all 9 went to research. Orchestrator (Fable 5.2)
re-fetched every cited streamer page plus one estimate's key evidence.

| Title | Sonnet said | Check result | Verdict |
|---|---|---|---|
| RRR | TV-MA, streamer (Netflix), high | Netflix US page shows literal TV-MA; agent correctly rejected TMDB's "R" | Agree, verified |
| Be My Cat: A Film for Anne | R, streamer (Tubi), high | Tubi page shows literal R; dir. Adrian Tofei confirmed | Agree, verified |
| M (1931) | TV-14, streamer (Tubi), medium | Tubi page shows literal TV-14 on "Fritz Lang's M: The English Version" (Lang / Lorre, 1931). English cut of the same film; HBO Max / Criterion show none | Agree, verified |
| The 12 Dates of Christmas | TV-14, streamer (Hulu via JustWatch), medium | Agent could not read Hulu's page; orchestrator fetched it: literal "TV14" | Agree; confidence raised to high |
| Hanging by a Wire | PG-13, estimated, medium | Alberta classification confirmed: PG, one sexual expletive, frequent peril to children. Paramount+ NR | Agree |
| Papa | R, estimated, medium | Not re-fetched; SG M18 / HK IIB / GB 15 consistent | Agree, unverified |
| Never After Dark | R, estimated, low | Not re-fetched; rent/buy only, thin content info | Agree, unverified |
| Savage Mountain | PG-13, estimated, low | JustWatch US 404; Sky Original with no US carrier | Agree, unverified |
| The Match | PG, estimated, low | Not re-fetched; no US carrier | Agree, unverified |

**Result:** 9/9 agreed; all 4 streamer ratings verified on the live pages,
no missed streamer listing. Both agents followed the JustWatch-first
procedure and the TMDB "R" trap on RRR was caught. Only gap: the Hulu
rating was cited from JustWatch because the agent never found Hulu's own
URL (JustWatch's buy link exposes it as a hulu.com/watch/... URL, which
fetches fine). **Decision: keep Sonnet as default.**

## 2026-11-18 — Sonnet 5 research subagent (4 titles, 1 agent, all movies)

Lookup found no official US rating. Orchestrator (Fable 5.2) re-fetched all
four cited pages.

| Title | Sonnet said | Check result | Verdict |
|---|---|---|---|
| Russell Brand: Open Secret | TV-MA, streamer (Netflix), high | Netflix US page shows literal TV-MA | Agree, verified |
| Russell Brand: Re: Birth | TV-MA, streamer (Netflix), high | Netflix US page shows literal TV-MA | Agree, verified |
| Joyland (2022) | TV-MA, streamer (Tubi), high | Tubi page shows literal TV-MA; dir. Saim Sadiq confirmed | Agree, verified |
| Making Marie Antoinette | PG-13, estimated, low | MUBI page shows only a generic "CAUTION" label, no advisory text; agent correctly did not treat it as a rating. No content evidence exists | **Not applied** — user deferred it (see `data/deferred.md`) |

**Result:** 3/3 streamer ratings verified; the agent found each streamer's
own page via JustWatch links, as the prompt now suggests. The one estimate
was an inference from the parent film's rating with no content evidence, and
the user chose to leave the title unrated rather than apply a guess. New
`data/deferred.md` tracks such titles; the skill now checks it each run.
**Decision: keep Sonnet as default.**

## 2026-12-09 — Sonnet 5 research subagents (11 titles, 2 agents: 6 movies / 5 shows)

Lookup found no official US rating for any of the 11. The orchestrator (Opus 5.5)
re-fetched every cited streamer page and fetched extra content evidence for the
estimates.

| Title | Sonnet said | Check result | Verdict |
|---|---|---|---|
| Unbearable Christmas | TV-14, streamer (Peacock), high | Peacock page badge reads "TV144K UHD" (= TV-14 + 4K UHD) | Agree, verified |
| Tip Toe | TV-MA, streamer (Starz), high | Agent cited Rotten Tomatoes + a search snippet; orchestrator fetched Starz page: literal "tv-ma" | Agree, verified (agent's own evidence was weak) |
| BTK: Chasing a Serial Killer | TV-14, official-tv, high | Agent fetched the Apple TV page (TV-14); JustWatch shows TV-14 for discovery+/ID/Philo | Agree |
| Earth's Greatest Enemy | TV-MA, streamer, medium | **Only JustWatch shows TV-MA**; Apple TV page says "Unrated", Plex/Fandango pages show none | **Disagree on source**: JustWatch is an aggregator, not a streamer. Applied TV-MA at low confidence with user approval |
| Hunting Alice Bell | TV-MA, estimated, low | Channel 4 episode guidance: strong/offensive language, violence, sexual scenes, drugs | Agree; confidence raised to medium |
| Unholy Night | R, estimated, medium | Shudder page empty to fetcher; Philo/AMC+ shows "Adult Situations" only | Agree |
| NAZA | R, estimated, low | No BBFC page found; foreign certs split (GB 15/CH 16 vs AU M/NL 12/SG PG13) | Agree, borderline (PG-13 alt) |
| My Best Friend's Birthday | R, estimated, low | Not re-fetched | Agree, unverified |
| Rise of the Rockstar Chef | TV-14, estimated, low | The Week review: "sweary chef", "HR managers' nightmares" anecdotes; post-watershed BBC Two | **Disagree**: changed to TV-MA (low) |
| The Witch Farm | TV-14, estimated, low | BBC pages blocked to fetcher | Agree, unverified |
| Making Marie Antoinette (deferred) | still deferred | MUBI still shows only "CAUTION"; BBFC 12A (infrequent strong language) is foreign, not conclusive | Agree, still deferred |

**Result:** 8/10 agreed. One disagreement is a source error: the agent
counted a JustWatch aggregator rating as `streamer` while Apple's own page
said Unrated. The other is a TV-14 → TV-MA call on a borderline estimate.
Neither agent read a Tubi title page, because Tubi search returned "No
Matches" for every title, which is plausible for these releases. bbc.co.uk
is blocked to WebFetch, so BBC iPlayer guidance labels can't be read.
**Decision: keep Sonnet as default.** Possible prompt tweak: a JustWatch
"Age rating" alone does not count as `streamer`; it must be confirmed on a
streamer's own page.

## 2026-12-14 — Sonnet 5 research subagent (3 titles, 1 agent)

Lookup returned an official R for Silent Night, Deadly Night (2025). The other 3
went to one Sonnet agent. The orchestrator (Opus 5.5) re-fetched each cited
streamer page with curl.

| Title | Sonnet said | Check result | Verdict |
|---|---|---|---|
| The Decline of Western Civilization (1981) | TV-MA, streamer (Tubi/Pluto), high | Tubi page JSON-LD `contentRating":"TV-MA"` | Agree, verified |
| Making Marie Antoinette (deferred) | PG-13, streamer (Apple TV), medium | Apple TV US page: `"displayName":"PG-13","system":"mpaa"`, reason "Inappropriate Language" | Agree, verified. First literal US rating; user approved, removed from deferred |
| The Advent Calendar (2021) | R, estimated, medium | Apple TV page: Unrated, advisories Language/Violence/Sexual Content. Shudder page is a 3 KB JS shell, unreadable by curl too | Agree |

**Result:** 3/3 agreed. The agent correctly refused to count Plex's own "Not
Rated" display as a rating, and it checked Apple TV, which the skill's list
of streamers doesn't name. Shudder title pages can't be read without a
browser. **Decision: keep Sonnet as default.**
