---
title: "D3 - Bottleneck & Enabler Taxonomy"
sidebar_label: "Milestone 2 - D3"
---

# D3 - Bottleneck & Enabler Taxonomy

### A Vertical Approach for Cardano · Vertical-to-KPI Impact Framework

## What it is

A five-category diagnostic for the structural factors that accelerate or constrain a vertical's adoption on Cardano.

When a vertical has struggled, ecosystem post-mortems have tended to produce diagnoses too vague to act on, market conditions were unfavourable, tooling was immature. The taxonomy replaces that with an objective rubric, so the Product Committee and DReps can tell whether a shortfall came from flawed business development, missing horizontal infrastructure, regulatory friction or unviable economics.

It also determines, in practice, which end of the D2 range is realistic. A vertical scoring poorly on liquidity and tooling will land near the Conservative case however strong its Impact Chain.

| Dimension | Primary bottlenecks | Key enablers | Who can resolve it |
| --- | --- | --- | --- |
| **1. UX & tooling** | Seed phrase and wallet management too complex for non-crypto field operators; no mobile-first light clients for emerging markets; no plug-and-play contract templates; immature indexing and oracle infrastructure | Account abstraction and social login; enterprise SDKs that abstract UTxO complexity; mobile-optimised light SDKs; battle-tested reference contract architectures | Ecosystem. Tooling, SDK and light-client investment are decisions Cardano controls. |
| **2. Liquidity & economics** | ADA volatility making operational budgeting hard; no local-currency stablecoins or fiat on and off ramps in key jurisdictions; min-UTxO deposit cost relative to micro-transaction value; thin secondary liquidity | Fiat-backed stablecoins; institutional trade finance liquidity vaults; subsidised fee pools or Hydra channels for micro-transactions; batch aggregation reducing per-event cost | Mixed. The ecosystem can fund stablecoin rails, fee pools and batching; ADA volatility and fiat ramp availability are external. |
| **3. Regulatory & compliance** | Unclear legal recognition of smart contracts and on-chain title registries; data residency and privacy mandates against an immutable ledger; licensing requirements for financial intermediary dApps | Imminent compliance mandates such as EUDR and CSDDD creating demand for auditability; zero-knowledge compliance and verifiable credential proofs; regulatory sandboxes and formal government MOUs | Largely external. The ecosystem can prepare for mandates and build compliance primitives; it cannot set the law. |
| **4. BD capacity & market access** | No dedicated funded vertical lead with enterprise relationships; uncoordinated outreach by multiple Cardano entities confusing buyers; no packaged enterprise collateral or ROI models | A funded lead with deep sector experience and an existing network; distribution partnerships with tier-1 associations, NGOs or multinational aggregators; one unified enterprise pipeline across Cardano entities | Ecosystem. A funded lead and one coordinated pipeline are organisational choices. |
| **5. Ecosystem infrastructure & coordination** | Fragmented metadata schemas preventing cross-dApp interoperability; uncoordinated identity standards; proposal-by-proposal grant cycles preventing multi-year commercial commitments | Formalised CIPs establishing open vertical data standards; multi-year milestone-governed treasury allocations; active working groups convened under Intersect committees | Ecosystem. CIPs, treasury structure and working groups are entirely within Cardano's control. |

The last column separates constraints the ecosystem can resolve through coordination or investment from those outside its control. A funding decision can only act on the first kind, so a low score for an external reason calls for a different response than a low score for an ecosystem reason.

## The assessment

| Dimension | Score (1–5) | Key bottleneck present | Key enabler present | Corrective action | Who resolves it |
| --- | --- | --- | --- | --- | --- |
| UX & tooling |  |  |  |  |  |
| Liquidity & economics |  |  |  |  |  |
| Regulatory & compliance |  |  |  |  |  |
| BD capacity & market access |  |  |  |  |  |
| Ecosystem infrastructure & coordination |  |  |  |  |  |
| **Overall readiness score** | *average / 5.0* | — | — | — | — |

The final column matters as much as the score. A blocker the vertical cannot resolve on its own is a dependency on the ecosystem, and belongs in the submission as an explicit request.

### What each dimension score means

The same anchors apply to all five dimensions, so scores can be compared between verticals and between years.

| Score | What it means |
| --- | --- |
| 1 | Blocking. The vertical cannot operate on this dimension today, and no credible fix exists inside the funding period. |
| 2 | Severe constraint. Work is possible but slow, costly, or limited to a narrow set of participants. |
| 3 | Developing. Something exists, but it is immature, partial, or unproven in this industry. |
| 4 | Working. Proven elsewhere in the ecosystem; some adaptation needed for this vertical. |
| 5 | Strong enabler. Mature, proven in this industry, and actively speeding adoption up. |

A 1 or a 2 on any dimension has to be named as a dependency in the scorecard, with who owns it. A dimension scoring 3 or below is what the funding treatment below is designed to move.

## What the composite score means

The composite dictates the funding treatment. This is a rule rather than a judgment call, which is the point of scoring it.

| Score | Stage | Funding treatment |
| --- | --- | --- |
| 1.0 – 2.0 | **Incubating** | Severe unaddressed structural blockers. Do not fund large-scale commercial BD. Direct modest R&D grants strictly at resolving the named technical blockers |
| 2.1 – 3.5 | **Developing** | Foundational capabilities exist but critical operational gaps remain. Fund targeted milestone sprints to eliminate the identified bottlenecks, alongside preliminary customer discovery |
| 3.6 – 4.5 | **Activation-ready** | Tooling, regulatory posture and economics are viable; the binding constraint is commercial execution capacity. Authorise multi-year funding, establish a dedicated BD desk, pursue enterprise pipeline conversion |
| 4.6 – 5.0 | **Scaling** | Strong market pull, mature horizontal infrastructure, proven enterprise conversion. Scale geographic expansion, deepen institutional integrations, optimise protocol throughput |

A low score is not a rejection. It tells the committee what to fund first, and it tells the vertical lead what to fix before asking for commercial funding.

## Where the score goes next

- The UX & tooling score becomes input variable 13 in the scenario model (D2), where it modifies the adoption ramp.
- Section C of the quarterly scorecard (D4), re-scored each quarter so movement is visible.
- The capability and infrastructure gaps chapter of a vertical's investment case, as the assessment behind it.
