---
title: "D5 - Framework Research Report"
sidebar_label: "Milestone 2 - D5"
---

# D5 - Framework Research Report

### A Vertical Approach for Cardano · Vertical-to-KPI Impact Framework

## Summary

The Cardano ecosystem cannot currently answer whether any given initiative is moving it toward its 2030 goals. Business development is distributed across at least five well-resourced actors with different mandates, geographies and funding models, pursuing overlapping objectives with no connective framework and no single point of reconciliation. Funding requests are not required to trace back to ratified targets, so allocation and strategy drift apart.

The Vertical-to-KPI Impact Framework closes that gap with four tools. The **Impact Vertical Chain** (D1) establishes the causal mechanism connecting real industry activity to on-chain events and the 2030 KPIs. The **Scenario Modeling Engine** (D2) quantifies it across three standardised cases on a uniform variable schema. The **Bottleneck & Enabler Taxonomy** (D3) diagnoses which end of that range is realistic, and converts the diagnosis into a funding treatment. The **Vertical Impact Scorecard** (D4) carries commitments into quarterly accountability.

What the framework produces that did not exist before is comparability. With one causal structure, one variable set and one reporting format across every vertical, the Product Committee and DReps can for the first time ask whether a given treasury allocation buys a better risk-adjusted KPI contribution in agriculture than the same allocation in Bitcoin DeFi or Government and Public Services.

This report covers the research foundations, the design rationale connecting each component to a documented failure, the validation work completed and outstanding, the framework's known limitations, and how a vertical lead and a reviewer are each meant to use it.

## The problem

Cardano's difficulty is uncoordinated business development. Effort is distributed across the Cardano Foundation, Intersect, IOG, Project Catalyst, EMURGO and a long tail of independent projects, each with its own mandate and funding model.

Four structural frictions follow. **No single owner of the commercial pipeline**: no funded entity owns end-to-end intake, assessment, routing and follow-through, so opportunities fall between the cracks. **Parallel, overlapping mandates** produce duplicated effort and mixed signals to external partners. **Capabilities are conflated with industries**, the current vertical list mixes cross-cutting capabilities such as DeFi and payments with genuine industry domains, which makes the set incomparable. And **strategy and spending are not connected**, because funding requests need not trace to ratified 2030 goals.

The cost is not abstract. Documented examples include SBI Holdings selecting another chain for on-chain markets, and Cardano's absence from the 140-plus member OpenUSD stablecoin consortium, outcomes consistent with an ecosystem that has no coordinated, industry-facing commercial front door.

### The four reporting failures

Audited against how vertical progress is actually measured today, four compounding failures emerge:

1. **No unified definition.** No shared, ecosystem-wide definition of what a vertical is, so reports describe different things under the same word.
2. **No published selection methodology.** No criteria explaining how or why specific verticals are chosen, so a report cannot justify its own scope.
3. **Missing KPI linkage.** Almost no verified work connects an individual vertical to KPI movement. This is the central failure: without it, impact is unmeasurable and therefore unaccountable.
4. **Data scarcity.** No reliable or complete source identified for consolidated KPI data (partial sources such as Dune and Bending.ai exist; see Limitations), no named data owners, and no established sources for several referenced metrics — so even where intent exists, the underlying data does not.

Current reporting is not merely inconsistent. It is structurally incapable of answering whether a vertical is contributing to the 2030 goals.

### The measurement backbone

The framework maps exclusively to the ratified Cardano 2030 KPI set. The three North Star adoption KPIs, with their status as recorded in the Milestone 1 synthesis:

| KPI | Status at synthesis | 2030 target |
| --- | --- | --- |
| Total value locked | \~$200M | $3B |
| Monthly transactions | \~800k/month | ≥27M/month |
| Monthly active users | \~100k–300k/month | 1M |

Supporting primary KPIs include annual protocol revenue at ≥16M ADA/year, DRep participation above 70% of active stake, throughput at three times current capacity, and monthly uptime at 99.98%.

The gap between current status and target is large enough that it changes how a vertical should be assessed. A single vertical contributing well under 1% of a network-wide target is the normal case, not a weak one, and the framework is built to report that honestly rather than to encourage inflation.

## What other ecosystems show

Seven ecosystems were benchmarked across three consistent lenses: strategic focus, coordinated business development, and whether a genuine filter governs what gets funded. Two of them matter more than the rest, because they share Cardano's defining trait: direction and funding flow through decentralised, on-chain, token-holder governance rather than through a single controlling company.

**Polkadot** runs OpenGov: any token holder can submit a treasury proposal, any token holder can vote, sorted across tracks by size and privilege. It is the clearest real-world evidence of the risk this project addresses. Open voting distributed decision-making widely but historically lacked a shared strategic test for what deserved funding, and the treasury ran a deficit for most of OpenGov's history. A flagship esports proposal of roughly 1.5M DOT was eventually rejected with near-total disapproval as holders questioned measurable return; a liquidity-incentive request of around 5M DOT drew criticism that incentive-driven growth had no convincing long-term model.

The remedy was structural. Rather than funding every line item by mass vote, Polkadot delegated budgets to accountable curators and departments with scoped mandates and forfeitable deposits. By Q4 2025 a record 68% of spending flowed through these delegated structures rather than one-off votes, and that quarter was the treasury's first net surplus under OpenGov.

**Cosmos** is the counter-case. Its founding philosophy of sovereignty meant value flowed to individual chains rather than to the Hub, governance fragmented, and a technically excellent ecosystem underdelivered relative to its capability. Its own 2025–26 turnaround was a deliberate move away from pure decentralised stewardship: a central engineering and product team was formed to give the Hub structured execution.

### What this implies

Five findings from the benchmark bear directly on the framework's design.

1. **The ecosystems closest to Cardano converge on one lesson.** Token-holder voting delivers legitimacy but not strategy. Both Polkadot and Cosmos bolted on a coordinating layer; neither relied on voters spontaneously becoming strategic.
2. **Coordination is produced structurally**, by a company, an actively convening foundation, or delegated bodies with scoped mandates, not by shared goodwill.
3. **A clear focus need not be singular.** Several successful ecosystems run multiple coherent focuses held together by a strong convener, which is evidence that multi-vertical breadth and strategic legibility can coexist where coordination exists.
4. **A genuine filter on funding is uncommon.** Governance-led treasuries historically fund broadly but lack a shared test for what deserves backing; the recurring weakness is funding activity without linkage to defined outcomes.
5. **External partners gravitate to legible ecosystems.** Institutional entrants cluster around the chains where strategy and points of contact are clear.

The conclusion the benchmark supports is narrow and worth stating precisely: a vertical lead holding a scoped mandate, a thesis linking activity to the 2030 KPIs, and accountable reporting is structurally equivalent to Polkadot's curator model, a strategic filter sitting between DRep voting and vertical execution, without removing decentralised control of the decision.

One element of that model is not yet replicated here. Polkadot's curators post forfeitable deposits. The framework as it stands specifies mandate and reporting obligations but not an equivalent consequence mechanism, and that gap is noted among the open questions below.

## What the ecosystem said

We have had discussions with relevant people in the ecosystem: DReps, members the founding entities, community members and ecosystem builders, alongside a few sessions with the Intersect Product Committee and the Intersect Marketing Committee. Conversations centred on one question: how a vertical approach would actually work.

| Participant | Affiliation | Date |
| --- | --- | --- |
| Yuta | DRep | Oct. 14 |
| SIPO | DRep | Nov. 4 |
| James Meidinger | DRep | Aug. 26 |
| Mauro Andreoli | Input Output Global, and DRep | Oct. 20 |
| Alexandre Maaza | Cardano Foundation | Aug. 6 - Aug. 20 - Oct. 23 |
| Laura Mattiucci | Cardano Foundation | Oct. 21 |
| Samuel Wiedmer | Cardano Foundation | Oct. 21 |
| James Dunseith | Andamio | Jul. 31 - Oct. 26 |
| Marco Moshi | Intersect Marketing Committee | Oct. 28 |

Five of the nine hold a role at a founding entity or at Intersect, and four do not. Prior employment history was not collected, so the split reflects current roles only. It is stated so a reader can weigh the findings accordingly.

The findings below are aggregated rather than attributed to individuals. Taking part does not imply that any participant endorses the framework or the conclusions drawn here.

Five themes came back.

**Who should run the verticals.** Most favoured a coordinating entity holding the portfolio, with vertical leads reporting into it so progress is visible in one place. The funding vote should stay with DReps, who decide which verticals are backed while the entity coordinates what has been approved. Making that vote easier to cast is one of this project's purposes, so moving the decision away from DReps would defeat it. Where a vertical stops working, its funding is redirected rather than lost.

**How many to start with.** Five or six, with an explicit ability to cut the ones that do not work. Choosing six reflects which markets look mature and realisable now, it is not a permanent list, and the set is expected to change and grow. And funding six verticals is not a declaration that Cardano will do nothing else; it is a way of finding out what is already working and where the commercial opportunities are.

**When a vertical is self-sustaining.** Four signals came back consistently:

- The share of its budget from non-Treasury sources (customers, partners, fees) keeps rising
- Users or partners pay for what they use
- The second funding request is smaller than the first, or the team names a date for independence
- Growth continues when Treasury payments pause, and partners onboard users themselves

**Who can lead a vertical.** The clearest agreement of the whole exercise. A lead needs to know both the Cardano ecosystem and the industry they would represent, and to understand how that industry works inside and outside the ecosystem. Conversations with companies in that industry should already have happened before an application is made, not after funding is granted.

**Independent review from outside the ecosystem.** Opinion divided. Some saw an outside expert as a useful check on bias; others did not think it added much. It is therefore treated as optional rather than required.

## Design rationale

The framework was not designed as a general-purpose methodology and then applied to Cardano. Each component answers a specific failure documented in the Milestone 1 audit, which is why there are four of them rather than one integrated model.

&#91;embedded content: audit findings mapped to components\]

**D1 answers the definition and linkage failures.** A single shared structure gives the ecosystem one meaning for the word vertical and one way to express how a vertical touches the chain. Because the chain must be completed before funding is considered, it also closes off the selection problem: the framework's qualification tests, set out separately from this method, decide whether something is a vertical at all, and the chain's credibility decides whether it is ready for coordinated activation.

**D2 answers the comparability failure.** Unanchored single-point forecasts could be neither verified nor set against each other. A fixed fifteen-variable schema with three defined cases means a proposal in agriculture and a proposal in Bitcoin DeFi arrive on an identical mathematical basis, and that a reviewer's scrutiny can fall on the inputs rather than on the format.

**D3 answers the vague-diagnosis failure.** Post-mortems that concluded tooling was immature or market conditions unfavourable gave a committee nothing to act on. Five scored dimensions turn that into a specific statement about where the constraint sits, and the score bands convert it directly into a funding treatment rather than leaving the inference to the reader.

**D4 answers the accountability failure.** A framework that ends at the funding decision recreates the original problem one cycle later. The scorecard makes the baseline explicit at application, requires actuals against it every 90 days, and names the input variable being recalibrated when reality diverges from the model.

The sequence matters as much as the components. The chain decides what counts; the model decides how much; the taxonomy decides how realistic that is; the scorecard holds the vertical to it. Each supplies the next with its inputs — the anchoring design in D1 fixes the wallet-to-transaction ratio in D2, and the readiness score in D3 becomes an input variable in D2 and Section C of D4. A step skipped leaves the next one without its numbers.

## Four design decisions worth stating

### The chain is a filter before it is a report

The most consequential choice in the framework is that the Impact Chain is completed *before* a vertical receives coordinated support, not after. A vertical that cannot produce a credible chain is not ready for activation, however strong the intuitive case.

This gives the ecosystem the published selection methodology the audit found missing, and it does so without requiring anyone to pre-judge which industries matter. The test is whether the mechanism can be articulated, not whether the reviewer finds the sector appealing.

The same discipline forces an answer to *why Cardano specifically* for each activity, against a named alternative: a conventional database, the incumbent enterprise system, a trusted intermediary, or a competing chain. Where no credible advantage exists, the activity leaves the chain. This is what prevents blockchain-for-its-own-sake reasoning from surviving into a funding submission.

### Events and transactions are counted separately

Batching sits between a real-world event and an on-chain transaction, and the choice of anchoring design moves the transaction count by up to two orders of magnitude independently of how much work is actually being done. For a programme generating roughly 240,000 trace events a year, anchoring per event yields 240,000 transactions; anchoring per 200 events yields 1,200. A programme doing twice the work can therefore report fewer transactions than one doing half.

Two consequences are built into the framework. Events anchored and on-chain transactions are reported side by side, always. And anchoring per organisation per day is the recommended default, because it is the only common design where the transaction count rises with the number of real participants rather than with a reporting decision.

This matters beyond any single vertical. If the ecosystem begins reporting vertical contributions to a transaction-count KPI without this distinction, the KPI becomes trivially gameable in one direction and systematically misleading in the other.

### Contributions are marginal, and usually small

Projections are stated as additions to Cardano's totals, never as claims about overall network health. Against targets of 27 million monthly transactions and 1 million monthly active users, a single vertical's contribution in its first years will often sit well under 1 per cent.

The method treats that as the expected result rather than a weak one. A vertical's strategic value frequently rests on real-world proof, institutional credibility and reusable infrastructure rather than on moving a network-wide number, and those are reported as themselves rather than forced into a transaction count.

### The vertical lead

The vertical lead should have first-hand knowledge of the industry's value chain and purchasing dynamics, sufficient understanding of Cardano's primitives to map them accurately, and existing relationships inside the sector. The lead is accountable for the chain's accuracy and for external validation before submission.

## Validation

The framework has been developed against ecosystem input throughout rather than designed in isolation and presented for approval. This section records what that input has been, and is deliberately precise about the difference between a discussion held and a validation performed. Participation by an organisation does not constitute endorsement of these findings.

### Completed

| Activity | Form | Date |
| --- | --- | --- |
| Public ecosystem input call | Cardano Forum post setting out the project, the Milestone 1 outputs and specific questions for participants | 16 Sep 2026 |
| Intersect Product Committee | Working discussions on the framework and its relevance to Cardano's priorities | Aug. 19 |
| Intersect Growth & Marketing Committee | Committee session on cross-ecosystem coordination, including the committee's own agricultural research. A separate conversation with a committee member on 28 October is listed under What the ecosystem said | Aug. 11 |
| Cardano Foundation | Discussion of ecosystem coordination, existing vertical-adjacent work and mandate boundaries | Aug. 6 – Oct. 23 |
| DRep practitioner input | Discussion on governance participation, incentives and ecosystem activity | Aug. 26 – Nov. 4 |
| Ecosystem builders | Discussions informing the framework and its application | Jul. 31 – Oct. 26 |
| Structured interviews | Twelve conversations with DReps, people at the founding entities, community members and builders on how a vertical approach would work in practice. The rows above are subsets of these; participants and individual dates are listed under What the ecosystem said | Jul. 31 – Nov. 4 |

The agricultural application is the most substantive validation completed to date. Applying the framework end to end surfaced the batching and anchoring problem, which was not visible from the framework design alone and has since been written back into D1 and D2. That is the pattern the validation process is intended to produce.

### Outstanding

This should be read as a well-grounded version 1.0, tested thoroughly against one vertical and consulted on broadly, rather than a method validated across the full set of domains it is designed to serve.

One naming note. The vertical described in the Milestone 1 plan as Governance is called Government and Public Services throughout this framework. The scope is unchanged; the name was broadened because the work covers public-service delivery and not only on-chain governance.

### Method note

Interview and company inputs are treated as qualitative and self-reported unless independently corroborated. On-chain transaction data indicates observable network activity but does not on its own establish unique users, real-world adoption, economic value or causal contribution to a KPI; where such analysis is used, the attribution method, coverage period and limitations are stated with it. Funding received by a project, or outcomes a project reports about itself, are not treated as independent validation.

AI-assisted research was used to discover and organise public material and cross-ecosystem themes. It is a supporting method, not an evidence source: material claims are verified against identifiable sources, those sources are cited, and responsibility for accuracy rests with ELK GmbH.

## Limitations and open questions

Stating these is part of the deliverable. A method whose weak points are hidden produces worse decisions than one whose weak points are known.

**Verifying actuals depends on data infrastructure that does not yet exist in one place.** Public explorers and analytics platforms cover parts of the picture, but there is no consolidated KPI view and no named data owner for several of the measures the scorecard asks verticals to report. A vertical can produce a rigorous projection and still struggle to verify its actuals. Closing that properly sits outside this project's scope.

**There is no consequence mechanism.** Polkadot's curators post forfeitable deposits. The framework specifies mandate, reporting cadence and a hold on disbursement for non-submission, but nothing equivalent for sustained underperformance. What happens when a vertical consistently misses its committed baseline is a governance design question this work raises.

**Ownership of the vertical portfolio is converging but not settled.** Interviews pointed consistently towards a coordinating entity holding the portfolio while DReps retain the funding vote, and towards clear criteria for who can lead. Neither is ratified, and one narrower question stay open: whether a lead should be an individual, a company or a consortium. Through this work we think the choice should be open to the person(s) applying as vertical lead(s).

**Reviewer consistency is untested.** Two assessors working from the same evidence should reach materially similar scores and projections. That has not been checked. The scoring anchors in D3 and the fixed variable schema in D2 exist to narrow the spread, but until two independent assessments of the same vertical are compared, the claim that this method reduces individual judgement remains an argument rather than a result.

## How to use it

### If you are proposing a vertical

Work through the components in order; each supplies the next with its inputs.

1. **Qualify it.** Whether a market is a vertical at all is settled by the framework's qualification tests.&#32;
2. **Build the chain** (D1). One row per actor and activity pairing. Declare the anchoring design. Tag every estimate.
3. **Model it** (D2). Fifteen variables, three cases, Years 1 to 3, with a source or an explicit assumption against every value. Sweep the two most sensitive drivers.
4. **Assess readiness** (D3). Five dimensions scored 1 to 5. The composite tells you, and the committee, what kind of funding is appropriate.
5. **Baseline the scorecard** (D4). Completed at application against the Moderate case, then submitted every 90 days.
6. **Feed the actuals back** (D2). Each quarter's variance note updates the input values in the model, so the next projection rests on measured figures rather than on the original assumptions.

### If you are reviewing one

The framework is designed so that scrutiny can land on substance rather than format. Four questions do most of the work:

- **Is the chain credible?** Are the actors specific and sized, are the on-chain events named precisely rather than described as "using Cardano", and is a Cardano advantage articulated against a named alternative for each activity?
- **Are the inputs anchored?** Every one of the fifteen variables should carry real data, a named benchmark, or an honest assumption tag. Untagged numbers are the signal to look harder.
- **Does the readiness score match the ask?** A vertical scoring in the Incubating band requesting commercial BD funding is asking for the wrong instrument, whatever the quality of its projections.
- **Is the Optimistic case earned?** It may only be claimed with signed letters of intent, active government pilots or tier-1 integrations in hand. Without one of those, read it as a Moderate case with optimistic inputs.

---

### Sources

Milestone 1 research outputs, published in full in the evidence-milestone-1 folder of the ELK Consortium research directory, in the Intersect product-website repository:

- Cardano 2030 KPI Synthesis and Ecosystem Reporting Audit
- Adjacent Ecosystem Benchmark
- Impact Vertical Chain Template and Scenario Modelling
- Data Source and External Stakeholder Map
- Decision Gate Structure

The public ecosystem input call was posted on the Cardano Forum on 16 September 2026, under the title Public ecosystem input call: Vertical-to-KPI Impact Framework for Cardano.

Ecosystem figures cited from the benchmark are time-stamped snapshots as at the dates given in that document, not fixed facts.

On the OpenUSD reference in *The problem*: Open Standard announced the OpenUSD (OUSD) consortium stablecoin on 30 June 2026 with more than 140 member institutions, among them Visa, Mastercard, Stripe, BlackRock, Coinbase and Google. It launched on Solana. Cardano is not a member. Source: Open Standard, Introducing Open USD, published on the Open Standard company blog, 30 June 2026.

*AI assistance was used in drafting and structuring this document, as disclosed in the method note above. All material claims are the responsibility of ELK GmbH.*
