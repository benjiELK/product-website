---
title: "D2 - Scenario Modeling Engine"
sidebar_label: "Milestone 2 - D2"
---

# D2 - Scenario Modeling Engine

### A Vertical Approach for Cardano · Vertical-to-KPI Impact Framework

## What it is

The engine converts the pathways established in the Impact Chain (D1) into quantified multi-year KPI projections, across three standardised cases.

Its purpose is comparability. Verticals have historically presented single-point forecasts that could be neither verified nor set against each other. A uniform variable schema means proposals from sectors as different as agriculture, Bitcoin DeFi and civic governance can be evaluated side by side on an identical mathematical basis.

**Projections are anchored to the lifecycle.** Verticals do not reach scale in Year 1, and a model that assumes otherwise will not survive scrutiny. The pace differs, a vertical with live deployments and institutional partners may begin at Stage 2 or 3, but the sequence does not change.

## The vertical's timeline:

| **Stage** | **Primary Objective** | **Typical Activities** | **Scenario Alignment** | **KPI Milestone (end of stage)** |
| --- | --- | --- | --- | --- |
| **Year 1 - Define & Research** | Establish the vertical’s evidence base and activate initial market presence | Appoint Vertical Lead; complete Impact Vertical Chain; identify top 20 target accounts; begin pilot partner outreach; gather existing solutions and applications | Conservative scenario inputs; Stage 1 adoption assumptions | Initial pipeline established; first pilot contract signed; Scorecard baselined |
| **Year 2 - Pilots & Building** | Convert pipeline into live deployments and validate the GTM proposition | Execute 2–3 paid pilots; refine value proposition from real-world feedback; identify and formalise strategic distribution partners; begin building shared ecosystem infrastructure | Conservative–Moderate transition; first on-chain KPI contributions visible | 2–3 live commercial deployments; first verified KPI contributions reported; GTM plan validated |
| **Year 3 - Traction & Partnerships** | Achieve repeatable commercial traction and institutional partnerships | Close strategic institutional partnerships; scale BD capacity; demonstrate repeatable deal flow; publish KPI progress to DReps and Product Committee; validate Scenario Modeling projections against actuals | Moderate scenario; validated KPI linkages replace modeled assumptions | Measurable contribution to North Star KPIs; 1–2 institutional partnerships signed; Scorecard moving from Amber to Green |
| **Year 4+ - Scale & Growth** | Institutionalise the vertical and achieve sustained ecosystem-level KPI impact | Expand geographies and adjacent market segments; grow ecosystem revenue; deepen institutional distribution channels; increase on-chain activity toward Optimistic scenario targets | Optimistic scenario; sustained multi-year KPI contribution | Sustained, compounding contribution to TVL, Monthly Transactions, and MAU; vertical self-sustaining via DRep-approved recurring funding |

Scenarios are expressed against this timeline rather than as alternative single-point forecasts. That is what allows a committee to tell, mid-year, whether actuals are tracking Conservative, Moderate or Optimistic, and to adjust resourcing before the year ends rather than after it.

## The three scenarios

**Conservative - the lower bound.** Assumes heavy adoption friction, slow enterprise sales cycles, regulatory headwinds and immature ecosystem tooling. Pipeline conversion sits at the bottom decile of historical enterprise-software benchmarks, and onboarding reflects organic, unassisted adoption. Applies to early-stage verticals, sectors facing cross-border regulatory uncertainty, and applications that depend on infrastructure not yet built.

**Moderate - the planning baseline.** Assumes standard commercial execution in line with adoption curves in comparable emerging-technology sectors, with horizontal enablers such as wallets, indexing and custody delivered on schedule, and enterprise pipeline conversion at mid-range industry averages of 10–15%. Applies to verticals at activation-ready maturity.

**Optimistic - the upside ceiling.** Assumes strong structural tailwinds: accelerated regulatory mandates such as firm EUDR enforcement dates, major multinational partnerships, institutional distribution integration and network effects. Pipeline conversion reaches the top quartile. It may only be claimed by verticals holding signed institutional letters of intent, active government pilot mandates, or tier-1 ecosystem integrations.

An Optimistic case presented without one of those three in hand is treated as a Moderate case with optimistic inputs, and assessed accordingly.

## The fifteen inputs

Four tiers. Values vary by scenario; the structure never does. Tier 1 sets the addressable universe, Tier 2 the ramp dynamic, Tier 3 the per-actor contribution, Tier 4 the ecosystem modifiers.

Every row needs a source or a stated methodological anchor. Real data, a named comparable benchmark, or an explicit assumption.

| # | Input Variable | Conservative | Moderate | Optimistic | Source / Empirical Anchor |
| --- | --- | --- | --- | --- | --- |
| 1 | TAM, total actors |  |  |  | Industry census or market report |
| 2 | TAM, financial volume |  |  |  | Sector trade volume data |
| 3 | Serviceable Addressable Market (SAM) |  |  |  | Geographic and regulatory filter |
| 4 | Target penetration rate (%) |  |  |  | Comparable tech adoption benchmark |
| 5 | Monthly onboarding rate |  |  |  | BD capacity and partner ramp |
| 6 | Time to first on-chain event (months) |  |  |  | Integration cycle estimate |
| 7 | 12-month retention rate (%) |  |  |  | SaaS or enterprise benchmark |
| 8 | Monthly churn rate (%) |  |  |  | Historical cohort data |
| 9 | Transactions per active actor per month |  |  |  | Derived from D1, Event Frequency column |
| 10 | Average transaction value (ADA) |  |  |  | Commercial transaction value |
| 11 | Wallet-to-transaction ratio |  |  |  | Anchoring design, declared in D1 |
| 12 | TVL contribution per actor ($) |  |  |  | Collateral or escrow vault size |
| 13 | Tooling readiness (1–5) |  |  |  | D3 assessment score |
| 14 | BD pipeline conversion rate (%) |  |  |  | Historical pipeline conversion |
| 15 | Ecosystem partner multiplier |  |  |  | Institutional distribution reach |

## How the inputs produce the outputs

Six steps, using only the variables above. Stating them means two verticals calculate the same way and can be compared.

1. **Serviceable market.** Narrow the total population of actors (1) and the sector's financial volume (2) by geography and regulation to reach the serviceable market (3).
2. **Participants won.** SAM (3) × target penetration (4) gives the population to be won over the period. Pipeline conversion (14) sets what share of pipeline closes, the monthly onboarding rate (5) sets the pace, and tooling readiness (13) and the partner multiplier (15) raise or lower that pace. Time to first on-chain event (6) delays when a signed participant starts producing events.
3. **Active participants.** Participants onboarded, less monthly churn (8), sense-checked against the 12-month retention rate (7).
4. **Events and transactions.** Active participants × transactions per actor per month (9) gives real-world events. On-chain transactions follow from the anchoring rule the vertical declares in D1, not from the event count — see Anchoring design below.
5. **Monthly active users.** The distinct parties that sign, derived from transactions and the wallet-to-transaction ratio (11). Participants who never sign from their own address do not count.
6. **Value and revenue.** TVL = active participants × TVL contribution per actor (12). Transaction value = transactions × average transaction value (10). Protocol revenue = transactions × Cardano's deterministic fee for each transaction type, of which the treasury takes its protocol share.

DRep participation is the one output these steps do not produce. It is a governance KPI, so only a vertical whose activities include governance participation should carry it; every other vertical leaves it blank rather than modelling it.

## The output

The standardised presentation required in every vertical funding submission. Model Year 1, Year 2 and Year 3 so the shape of the growth curve can be judged, not only its endpoint.

| Cardano 2030 North Star KPI | Conservative | Moderate (baseline) | Optimistic |
| --- | --- | --- | --- |
| Monthly active users - target 1,000,000 unique wallets |  |  |  |
| Monthly transactions - target ≥27,000,000 a month |  |  |  |
| Events anchored - context, not a KPI |  |  |  |
| Total value locked - target $3,000,000,000 |  |  |  |
| Annual protocol revenue - target ≥16,000,000 ADA a year |  |  |  |
| DRep participation rate - target >70% active stake |  |  |  |
| Vertical-specific KPI - for example certified hectares, RWA volume |  |  |  |

Alongside each figure, give it as a percentage of the 2030 target. A contribution well under 1% is normal for a single vertical and stating it plainly is more persuasive than inflating it; the strategic case for a vertical usually rests on real-world proof and credibility rather than on moving a network-wide number.

## Anchoring design drives two of the outputs

Variable 11 is not a free choice. It follows from the anchoring design declared in D1, and that design moves the transaction and active-user figures more than adoption does.

A real-world event and a Cardano transaction are not the same thing. One transaction can be written for every event, or many events can be bundled into a single transaction. Bundling is ordinary engineering rather than a shortcut: the chain carries one short fingerprint covering everything in the bundle, and any individual event can still be proved later to have been part of it.

So two verticals doing identical amounts of real work can project very different transaction counts purely because they bundle differently. A vertical that simply stops bundling projects far more transactions while changing nothing in the real world.

| Rule | Effect on the projection |
| --- | --- |
| One transaction per event | Transactions equal events. Highest count, highest cost, no extra information |
| One anchor per organisation per day | Transactions rise with the number of participating organisations, not with filing habits |
| One anchor per fixed number of events | Transactions equal events divided by the bundle size. Lowest count, and usually one platform signs for everyone |

**Whoever signs is the active wallet.** If a single platform signs on behalf of every participant, the model should project one active user, not thousands. If each organisation signs for itself, one per organisation. The same choice therefore sets variable 11 and the monthly-active-user output together.

Anchoring per organisation per day is the recommended default, because it is the only common rule where the projected count tracks real participation rather than a reporting decision. Report events anchored alongside on-chain transactions in the output table, and never present one as the other. A design chosen to maximise the projected transaction count will be read as a reporting failure, not a result.

## Guidance

1. **Model the annual ramp.** Document Year 1, 2 and 3 explicitly, and tie funding tranches to near-term ramp achievements rather than to distant 2030 targets.
2. **Stress-test the sensitive variables.** Isolate the two with the greatest effect on the output, typically monthly onboarding rate and churn, and sweep each 25% either side to show where the model is fragile.
3. **Express contributions as marginal additions.** "This vertical adds 45,000 monthly active users." Never a claim about Cardano's overall network health.
4. **Be strict on fees.** Use Cardano's deterministic fee formula and actual script execution units, read from current protocol parameters.

One caution on units. Total value locked and payment values are usually denominated in USD while protocol revenue is denominated in ADA, and the 16 million ADA target itself assumes a particular ADA price. State the ADA price the model assumes, and treat it as a placeholder to be re-run rather than a forecast.
