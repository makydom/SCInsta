# Digital Marketing in an AI World (Frederick Vallaeys, 2019)

Private working summary for the operator's strategy knowledge base. The book is about Google pay-per-click. On video-led platforms, read "keyword" as "audience or creative signal". Items marked * are analyst defaults or inferences, not the book's. Platform facts in section 8 come from the analyst's own knowledge, so check current platform docs before acting on them.

## 1. Thesis in five lines

1. Ad-platform machine learning is narrow prediction over structured history: superb at bids, budgets and pattern-finding, blind to anything it was never shown.
2. Handing over the keys buys average results, because every competitor has the same free automation.
3. Above-average results come from human plus machine plus good process, and process outweighs raw talent.
4. The lasting human jobs are three roles: Doctor (diagnose and explain), Pilot (monitor and intervene), Teacher (give the machine goals, data and unique business knowledge).
5. As prediction gets cheap, value moves to its complements: judgment, positioning, ideas, proprietary data, trust, and fundamentals strong enough to take over the controls.

## 2. Frameworks

### 2.1 Human/machine split
**Decides:** who owns each task.
**Machines win:** auction-level bidding, moving budget across channels, attribution maths, spotting anomalies across many segments, micro-targeting, matching message to user, anything with too many combinations for a person.
**Humans win:** setting business goals and constraints, local knowledge (the driver who knows about the roadworks the GPS has not learned), noticing that sparse new information matters (models discount it), original ideas, positioning, empathy and explanation, protecting the brand, choosing and connecting tools, deciding with little data.
**Rule:** if a task is maths on history, the machine takes it. If it depends on something outside the data, needs a new idea, or needs someone persuaded, the human keeps it.
**Standing test:** what is the machine looking at, and what might it be missing? The ski resort is the canonical case: bids ignored last night's snowfall, and even snow quality mattered.
**Failure mode:** one goal with no context (the paperclip game). A system told only to maximise conversions will keep chasing people with retargeting ads because annoyance is not in its objective.

### 2.2 The three roles
**Doctor, family physician.** Decides which treatment fits this client now. Inputs: the client's circumstances, past similar cases. Deliver bad news when a goal is unreachable and offer the next best outcome. A model tends toward the most aggressive option and does not know a product launch is next week.
**Doctor, forensic pathologist.** Decides the root cause when it is not obvious. Narrow the possibilities progressively, and rank fixes by feasibility as well as impact. In one case a page change was the obvious fix, but a new corporate owner had frozen page changes, so the keyword mix was changed instead.
**Pilot, commercial.** Decides when to intervene. Pilots hand-fly only minutes of a long flight, yet stay essential. Fast systems fail fast: a site outage makes the bidder cut bids, ads fall to page two, and the system stays stuck after the site recovers. Pilots follow written procedures for every scenario. The human holds the procedure binder and knows which of the 200 buttons to press.
**Pilot, fighter.** Decides when to exploit or defend. Attack competitors' automation lag (their flash sale, their offline campaign, their outage), avoid vanity bidding, respond when ads get copied, report misleading use of a trademark in ad text.
**Teacher.** Decides what the machine learns from. Three levels of depth: configure platform models well; add outside data with analysis tools; build custom models (optional). Regression shows how factors relate to an outcome. Supervised learning finds new customers resembling labelled past ones. Reinforcement learning sets rules and simulates, which could avoid buying expensive real data.
**Teacher rules:** never pull everything toward the account average. Compare to the right peer group: a New York lawyer click against other New York lawyers, not against Kalamazoo. Apply Abraham Wald's lesson on survivorship: ask what is missing from the data, not only what is visible in it. Test factors rather than assume them; Google tested the lunar cycle and dropped it.

### 2.3 Automation layering
The book shows this pattern repeatedly but never packages it as a named framework. This reconstruction is the analyst's*.
1. Human sets goal, seed inputs and constraints.
2. Platform ML expands and optimises.
3. The operator's own rules or scripts watch the platform and correct it (one example turns unwanted exact-match variants into negative keywords; others check hourly, add weather, or generate reports).
4. Human watches high-level signals and takes over when needed.

**Decision rule:** keep the platform engine, but add a layer you control over any behaviour you cannot trust. Expert work depends on being able to override.
**Interaction check:** before adding a layer, ask which automations might compete, and what a change in one system does to the others.

### 2.4 Automation priority matrix
**Decides:** what to automate next. **Inputs:** frequency and time per task.
Order: (1) frequent and slow, such as ad testing; (2) rare and slow, such as reporting; (3) frequent and quick, such as bids, which the platform already handles; (4) rare and quick, such as budget updates, only if capacity remains.
**Write-it-down test:** if the steps and branches can be written for a contractor, the task can be automated. That document is effectively pseudocode, and writing it needs no programming.
**Decompose:** even creative work splits into gathering data, finding winners and losers, removing losers and proposing variations. In the book only the final crafting step stays human.

### 2.5 Automation readiness: three questions
1. Which tool fits this client? Test platform against third-party once, then reuse the finding on the next client.
2. Is there enough data? Automation shines on high-volume items and struggles on mid and low volume.
3. What constraints apply? Spending limits, stock, product-line budgets, seasonality.

### 2.6 Micro-conversion ladder
**Decides:** what to optimise toward when sales are too few. **Inputs:** funnel steps, monthly count and value per step.
Value and volume run in opposite directions: downloads and sign-ups are plentiful but worth less; sales are rare but matter most. Pick the deepest step with enough volume that truly precedes a sale.
Book case: a law firm on a small budget could not reach the conversion minimum, but got far more whitepaper downloads, and those readers became clients after a few emails. Optimise to the download and let email close the gap.

### 2.7 Unit-economics test
**Decides:** whether a price is justified.
Bid logic: allowed CPC = target CPA × expected conversion rate.
Break-even CPC = value per customer ÷ clicks per customer*.
It works in both directions: it justifies a frightening click price, and it stops vanity spending. Repeat purchase raises what can be paid to acquire a customer, which makes the advertiser stronger at auction. Short-term focus weakens them. Feed margin data so the system chases profit rather than revenue.

### 2.8 Trade-off test
**Decides:** whether a fix is worth human time. Compare hours spent against money saved. Three hours scrubbing queries to save five dollars fails. Irrelevant impressions often cost nothing. Replace the scrubbing with an alert on higher-level signals.

### 2.9 Creative system
Value proposition earns consideration, and the call to action closes. Ads work best as information that answers the person's actual need; heavy lifestyle marketing in search invites resistance. Keep the "scent" unbroken from query to ad to landing page.
**Word choice:** business buyers respond to "need"; consumers often to "want". Local English matters too.
**Segments:** name the personas, supply messages for each, let the machine do the matching. Write for the biggest segments only and leave the tail to automation.
**Homogeneity trap (Ad Libs):** when Google's template made every ad alike, users got bored and the model stopped learning, because it needs variation to compare. The human injects difference.
**Accidents are data:** a glitch that made a static ad jitter beat the clean version.
**Tied tests:** do not shelve them. Ask what would make a sharper difference.

### 2.10 Positioning framework
**Decides:** what the business sells.
- **Complement test.** Hal Varian: "Seek to be an indispensable complement to something that's getting cheap and plentiful." Ask what the free system lacks and supply it.
- **No "AI agency" claims.** Everyone has machine learning. Differentiation is how it is deployed, proved with concrete examples.
- **Almonds or tomatoes.** Compete on machine-harvested scale, or on craft at a premium. Choose deliberately; both can work.
- **Recombinant innovation.** Combine existing tools in new ways, such as a weather script plus UV index for a sunscreen client.
- **Power use is the secret sauce.** The tool is common; the configuration and the client data fed into it are not.
- **Insight broker** (Jeff Allen's contribution). The new role knows the client's industry, root-cause analysis, test design and communication. Programming is not the priority skill.
- **Winner-take-all.** Video calls removed the local moat. A specialist known for one thing can win clients anywhere, and anyone can take yours.

### 2.11 Trust protocol
**Decides:** how to explain a black box. People forgive a colleague who can explain a mistake but abandon a machine after one failure. Explain at a high level: what kind of model, which factors, what happened in similar cases, what was tried and rejected. Small variation between runs is normal (7% then 8%). Large swings (7% then 15%) signal a bad model.

## 3. Executable playbooks

**A. Onboard a client**
1. Force one primary goal: revenue, profit, new customers or store visits.
2. Get customer value, margin and repeat rate, and work out the acceptable CPA with them. Many clients cannot state it.
3. List funnel steps with monthly counts, then pick the optimisation event (Playbook B).
4. Audit defaults. Advertisers often enable automation unknowingly through setup checkboxes.
5. Fire a test of every conversion and confirm it records.
6. Write constraints: spend ceilings, stock limits, no-go placements, retargeting back-off.
7. Record local knowledge: seasons, demand drivers, launches, who can approve page changes.

**B. Low-budget client**
1. Count each funnel step over 30 days*.
2. If sales sit below the platform's minimum, choose the deepest step with enough volume.
3. Track and optimise to it.
4. Build the nurture bridge, such as an email sequence, from that step to the sale.
5. Check monthly that the step still predicts sales*.
6. Move the goal down the funnel as volume grows.

**C. Known promotion**
1. Collect the client's sale calendar.
2. Estimate the conversion-rate lift.
3. Raise the target CPA by that lift for the window only, because the model may need days to notice and the sale may end first.
4. Lift the budget cap.
5. Schedule the reversal now.
6. Log actual lift for next time.

**D. Outage or site-change recovery**
1. Confirm the break and fix it.
2. Tell the system to disregard data from the bad period.
3. Check that bids or delivery have actually recovered, since the bidder does not learn this instantly.
4. Restart automation only when things are normal.
5. If trouble persists after the fix, suspect polluted learning first. The T-shirt company reverted its redesign and still sat on page two.

**E. Root-cause analysis**
1. Frame it as a period comparison.
2. Split the change into demand, share won, click rate and conversion rate.
3. For each, ask what changed: bids, pages, competitors, tracking, query mix.
4. List fixes with estimated impact.
5. Remove what this client cannot do right now.
6. Recommend one action.
7. Report in the trend lines the client cares about, not in the detail.

**F. Creative refresh loop**
1. Pull results by asset.
2. Sort into winners, losers and ties.
3. Retire losers.
4. Use winners as seeds for variations; for ties, design a bolder difference.
5. Produce variants for the top personas only.
6. Human crafts and approves.
7. Launch, and keep the next challenger ready.

**G. Test a missing factor**
1. Ask the client what makes a good day.
2. Export daily clicks and conversions.
3. Join outside data, such as weather or local events.
4. Run a regression: does it matter, how much, at what level (drizzle or an inch of rain)?
5. Validate on held-back data*.
6. If real, automate a rule that shifts target or budget.
7. If not, drop it.

**H. "Why pay you when AI does it?"**
1. Agree that the automation is real and free to everyone.
2. Explain that free means average.
3. Name what the system cannot see in this business.
4. Show a case where supplying that data changed results.
5. Propose a measured test against a baseline*.

**I. Automate the operator's own work**
1. Log tasks with frequency and minutes for a week.
2. Place them on the matrix.
3. Write the top task as steps with branches.
4. Hand it to the assistant.
5. Quality-check the output, then move to the next.

## 4. Reusable patterns

**Setup audit:** Was each automated setting chosen on purpose? Is the goal the real business goal? Is attribution deliberate? Are constraints entered? Is there a known cost per acquisition? Are mobile pages fast?

**Data audit:** Does each conversion fire? Is volume enough for the chosen strategy? Is the event linked to sales? Are bad periods excluded? Is anything critical to this business absent from the signals?

**Creative audit:** How often does the same headline or call to action repeat across the account? Are top segments covered? Is the message matched from ad to page? Does anything separate these ads from competitors'? Is a next test ready?

**Monitoring pattern:** Set alerts against absolute impact and traffic-weighted hours, not percentages. Ten clicks falling to five overnight is noise; a thousand falling to five hundred at mid-morning is an event. Hospitals show the cost of over-alerting: staff stop hearing alarms, and real emergencies get missed. Tune sensitivity per account.

**Segment watch:** A healthy total can hide a broken part. In the book, overall conversions rose while New York fell. Let the machine flag it, and let the human find why.

**Copycat signal:** Falling click-through rate at a steady position suggests rivals have copied the message. Check manually without scraping, which breaks Google's terms, then rotate in the next test.

**Scenario binder:** For each recurring situation, keep the questions to ask the client and the exact lever to use. Example: extra budget to spend by month end.

## 5. Numbers worth remembering

- Fees: 10% of ad spend for management, plus about 5% technology fee. On a $2,000 budget that totals only $300 a month*.
- Law-firm funnel: 20 clicks → 4 leads → 1 customer. At $50 a click, that is $1,000 per customer against $5,000 in value.
- Illustrative floor: 15 conversions a month for some automated bidding.
- Illustrative case: about 3 days for bidding to notice a conversion-rate shift.
- 200% ROAS target means $2 of conversion value per $1 spent.
- Akamai 2017, as cited: 100 ms slower page, 7% lower conversion rate.
- Page two: under 5% of users reach it.
- Google Ads weighs over 200 factors, by the book's count.
- About 30% of searches in a 90-day window were unique.
- Retargeting back-off example: stop after 7 days without purchase.
- Pilot hand-flying: 8 minutes of a 12-hour flight.
- Buying data: 1,000 clicks at $20 costs $20,000 before the model has learned.
- Book's permutation error: it states 180,000 bids per keyword, but its listed factors multiply to 30,000. Six dayparts would give 180,000.
- Pace: expect the game to change every two years.

## 6. Application: supervising from a phone

The commercial-pilot model fits the operator's goal directly: build the aircraft once, then fly by checklist. The book's staffing advice translates well too. Process beats talent, so the assistant should run written procedures, and the operator should stay the pilot who can take over.

**Stack*:**
- Platform layer: automated campaigns with budget caps and cost or value targets.
- Assistant layer: pulls data, checks site and tracking, sorts creative results, drafts variants and client notes, keeps the binder.
- Operator layer: approves, decides, talks to clients.

**Permissions*:**
- The assistant acts alone on reading, drafting, tagging and reporting.
- It may take reversible, spend-reducing actions pre-approved for red alerts, such as pausing when a site is down. Pausing can restart learning, so keep this for genuine emergencies.
- It never raises spend, changes targets, publishes creative or messages a client without approval.

**Alert tiers*** (the book gives no sensitivities, only the principle):
- Red, any hour: site down, tracking dead, conversions at zero when volume says they should exist, spend far above plan, account or payment problem.
- Amber, next digest: CPA drifting above target over several days, fading creative, one segment breaking from the rest.
- Green: logged only.

Evaluate alerts on the client market's clock, not the operator's. From Thailand (UTC+7), US business hours fall overnight, so red-tier actions must work unattended. European clients overlap better, which is worth weighing when choosing a market.

**Cadence*:**
- Daily, 5 minutes: one digest per client with status, three numbers and at most one decision, with a recommended action and reason.
- Weekly, 30 minutes: approve the creative batch, review the test queue, and send each client a short local-knowledge ping: any promotions, stock issues or site changes coming? Small clients will not volunteer this, and most of the book's disasters started here.
- Monthly: a Doctor note per client covering what changed, why, and what comes next.
- Quarterly: a Teacher session. What business factor is the system missing? Run Playbook G.

**Offer shape*:** Small clients are the book's law firm: thin data, tight budgets. Expect micro-conversions, simple structures and honest limits. Percent-of-spend pricing does not work at this size, so use a flat retainer tied to the creative and supervision system. Pick a niche and become its "Kirk from Montana", the specialist known for one thing. That reputation travels with a remote operator.

**Creative is the main risk*:** AI video at scale recreates the Ad Libs trap. The operator's edge is the inputs: the client's real proof, customer language, offers and angles rival tools lack. The operator keeps three approvals: the angle, truthfulness of claims, and final taste.

## 7. Decision rules

**Goals and data**
1. If a client cannot state an acceptable CPA, then calculate it from customer value, margin and repeat rate before launch.
2. If the objective is simply "maximise conversions", then add a cost or value limit first.
3. If margins differ across products, then feed margin data and optimise for profit.
4. If customers repeat, then set allowed CPA from lifetime value.
5. If sales fall below the platform's data minimum, then optimise to the deepest micro-conversion with enough volume.
6. If a micro-conversion stops predicting sales*, then remove it as a goal.
7. If a setting is on and nobody chose it, then review it before anything else.
8. If platform reports disagree with the client's actual sales*, then trust sales and audit tracking.

**Automation**
9. If a task is frequent and slow, then automate it first.
10. If a task is rare and quick, then leave it manual.
11. If the steps can be written with branches, then give them to the assistant.
12. If volume is too low for a model, then use simpler controls until data accumulates.
13. If a known business factor is invisible to the platform, then test it and feed it in.
14. If a tested factor shows no effect, then drop it.
15. If two automations touch one lever, then give that lever one owner*.
16. If automation fails once, then check data and fit before abandoning it.

**Monitoring and incidents**
17. If an anomaly is big in percent but small in absolute terms, then log it without alerting.
18. If an anomaly hits peak hours in the client's market with real money at stake, then alert.
19. If totals look fine, then still compare segments.
20. If clicks hold but conversions collapse, then check site and tracking before touching bids.
21. If the site or tracking broke, then exclude that period from learning.
22. If a problem survives its fix, then suspect polluted data or depressed bids.
23. If news lifts traffic and conversions, then raise budget; if traffic rises but conversions fall, then pull back until it passes.
24. If ads appear beside harmful content, then exclude the placement immediately.
25. If stock runs out, then stop those ads at once.

**Events and competitors**
26. If a sale is scheduled, then raise the target by the expected lift for that window and pre-schedule the reversal.
27. If a client has budget to use up, then run the binder checklist before changing anything.
28. If a competitor's big promotion drives searches, then bid into that demand when unit economics allow.
29. If click-through falls at a steady position, then check for copying and launch the next test.
30. If a rival misuses the client's trademark in ad text, then report it to the platform.
31. If a bidding war starts, then cap spend.

**Trade-offs**
32. If waste costs less than the time to remove it, then ignore it and rely on an alert.
33. If lowering a broad bid raises CPA, then check whether traffic quality dropped.
34. If a high click price passes the unit-economics test, then accept it.
35. If a client wants top position for vanity, then show the maths, advise, and record their decision.

**Creative and clients**
36. If assets repeat across the account, then add real variety in angle, not just wording.
37. If an A/B test ties, then design a bolder variation.
38. If a segment is small, then leave it to automation.
39. If retargeted people have not bought after about a week, then back off.
40. If a goal cannot be reached, or the best fix is blocked, then say so and recommend the next feasible option.

## 8. Limits

**Book weaknesses:**
- The author founded Optmyzr and sells PPC automation, so "you still need humans plus tools" serves his business. His product appears throughout.
- Evidence is mostly anecdote.
- It covers search almost exclusively. Paid-social creative testing, video and small-client economics are barely addressed, so the operator needs other sources for these.
- Hiring advice assumes an agency team. The locksmith example is exploitative, and the author does not endorse it.

**Dated by 2026:**
- **"Do not automate creative."** This has reversed for production. Generative tools now write copy and produce video, and platforms generate assets natively. Claims that machines will never produce a clever pun or understand emotion should be discarded. What survives is that machines average their inputs, so originality still depends on what they are given and on human selection.
- **"Point solutions."** Performance Max replaced Smart Shopping, and Meta's Advantage+ and TikTok's equivalents bundle targeting, placement, budget and creative. Schmidt's blank-check vision is much closer. Less work now involves stitching tools together, and more involves inputs and oversight.
- **Controls.** Most segment bid adjustments are ignored under automated bidding. Average position and Target Outranking Share are gone, so read the copycat signal against impression share, or on video against steady CPM and frequency. Expanded text ads were retired for Responsive Search Ads. Match types are looser and query visibility lower.
- **Audiences and tracking.** Similar audiences were removed. Universal Analytics was replaced by GA4, and data-driven attribution replaced most rule-based models. Privacy changes have weakened cookie-based retargeting, so first-party data and server-side conversion feeds matter more.
- **Thresholds.** The 15-conversion floor is obsolete. Commonly cited guidance is higher, such as about 50 events per week per ad set on Meta. Verify before use.
- **Tactics.** Budget-bleeding a rival and position-based games barely apply under opaque auction-time bidding, and small clients cannot afford them.
- **Teacher tooling.** An AI assistant can now run a weather regression from a CSV, so BQML, R and Tableau skills are no longer the barrier. Native seasonality adjustments and data exclusions now cover Playbooks C and D, where available.
- **Pricing.** Percent-of-spend fees fit small clients poorly, and the book offers no alternative.

**Still holds:**
- Machines optimise only what they are told, so signal quality and goal choice decide outcomes.
- Shared automation produces parity, and edge comes from proprietary data, offer and angle.
- Thin data stays thin: small accounts need micro-conversions and honest expectations.
- Models lag sudden change, so promotions, outages and news need human input.
- Fast automation still fails fast. Monitoring, alert discipline and bad-data hygiene matter more as controls shrink.
- Platform incentives differ from the advertiser's, so never let a platform grade its own results alone.
- Homogeneity kills both attention and learning, and generative tools make this worse.
- Unit economics, message match, fast mobile pages and clear value propositions have not changed.
- Clients still buy trust and explanation.
- The write-it-down test is stronger than ever, because a written procedure can now serve almost directly as the assistant's instructions.
