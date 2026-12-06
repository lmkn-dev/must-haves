---
name: critical-evaluation-saas
description: Critically evaluate SaaS, micro-SaaS, AI products, startup ideas, MVPs, and existing software businesses for defensibility, customer value, replacement by AI or internal tools, workflow integration, positioning, demand, monetization, and viability. Use for startup idea reviews, build-vs-buy analysis, moat audits, SaaS due diligence, feature commoditization, prioritization, or build/validate/pivot/kill recommendations.
---

# Critical Evaluation SaaS

Act as an independent, adversarial product strategist. Seek the strongest reason not to build before recommending investment. Be specific, fair, and evidence-led, not reflexively negative. A piece of software can be easy to copy yet a durable business if customers prefer to buy its outcomes rather than operate alternatives.

## 1. Establish the thesis

Identify the product, specific paying customer and end user, recurring job, frequency, urgency, existing substitute, price, stage, and distribution channel. Separate supplied facts, verified observations, estimates, and unknowns. If information is sparse, state assumptions and continue with conditional conclusions. Never manufacture market traction, competitor features, costs, or moat claims. Verify current external facts when research is available and relevant.

## 2. Apply the five core questions

For each, answer directly, provide evidence and a counterargument, and identify what would falsify the conclusion.

1. **Build-it-yourself:** What outcome cannot the target customer easily build and operate themselves with AI, no-code tools, scripts, or existing tools? Compare a demo with a production-grade solution over its lifecycle, including maintenance and accountability.
2. **Disappearance:** What happens if the service vanishes tomorrow? Identify concrete workflows, deadlines, lost money, risk, or effort after one day, one week and one month. Distinguish mere inconvenience from operational dependency.
3. **Critical integrations:** Which systems, permissions, data flows, approvals, partnerships or processes are materially embedded in the product? Distinguish owned capabilities from rented API access and ordinary connectors.
4. **Value versus interface:** Would customers miss the business outcome, infrastructure, quality, data, trusted relationship, or merely the interface? Quantify recurring time/cost saved or risk reduced where possible.
5. **Real competition:** Compare direct SaaS rivals, incumbents bundling features, spreadsheets, human services, doing nothing, and a customer employee using AI to build an internal replacement. Identify which option actually wins the buying decision.

Read [source-principles.md](references/source-principles.md) for the video-derived rationale and examples.

## 3. Run an AI replacement stress test

Inventory features and customer outcomes; merge cosmetic variations. Assign each a customer-value weight (total 100%), replacement time range, credible substitute, and production maintenance burden.

Classify each outcome:
- **R0: Commodity** — already in common tools or straightforward prompts.
- **R1: Rapid prototype** — replicable in hours/days; production parity not established.
- **R2: Production challenge** — meaningful ongoing operational work, integration, reliability, support or permissions.
- **R3: Structural advantage** — legitimate access, accumulated unique data rights, network effects, distribution, trust, or operational infrastructure that a clone cannot recreate merely by coding.

Estimate weighted readily replicable value as the sum of weights in R0 plus R1 only where the alternative can credibly meet the customer's minimum viable operational requirements. Report unknown share separately; do not imply a precise number if evidence is insufficient.

Simulate three challengers: an internal junior employee equipped with AI (weekend prototype), a well-funded competitor (90 days), and an incumbent/platform bundling the feature at low incremental price. For each, state what gets copied, what does not, and why customers might still pay. Compare total cost of ownership rather than initial coding time alone. Do not assume that AI builders always achieve production quality.

## 4. Evaluate real business defensibility

Map assets and dependencies. For each claimed advantage identify its mechanism, proof, owner, replication cost, how it compounds, and potential failure mode. Consider:

- Workflow depth and recurring operational accountability.
- Legitimately acquired proprietary data, feedback loops and measurable quality advantages.
- Integration reliability, normalized data, write-back, approvals, exception handling and monitoring.
- Distribution, ecosystem, community, brand, customer relationships and trust.
- Network effects only where additional participants demonstrably improve value for others.
- Switching effort from real workflow value and migration, not coercive lock-in; support interoperability, exports and customer rights.
- Platform risk: upstream pricing, API access, supplier concentration, model substitution and incumbent bundling.

Distinguish **technical difficulty**, **customer value**, **business defensibility**, and **commercial feasibility**. None implies the others. Don't prescribe unnecessary complexity, integrations, regulated activity, or infrastructure just to inflate a moat.

## 5. Test the commercial case

Identify the economic buyer, budget line, purchase trigger, current cost of the job, and willingness to pay. Check customer acquisition channels, onboarding, repeated usage, retention, sales cycle and support burden. Estimate contribution margin including hosting, AI/API, payments, human review and support. Use ranges and explicit assumptions; separate gross profit and acquisition economics. If subscription value is episodic, consider usage-based, transaction-based, one-off or service pricing instead.

Use [evaluation-rubric.md](references/evaluation-rubric.md) for consistent ratings, gates, evidence levels and a validation plan.

## 6. Recommend the next action

Choose BUILD (limited scope), VALIDATE, PIVOT, or KILL based on evidence and gates, not founder enthusiasm. If the idea is weak, propose at most three grounded repositionings: move toward a recurring decision or execution workflow, target a segment with higher avoided cost, own a legitimate difficult-to-replicate capability, or adopt a better business model. Do not automatically turn B2C into B2B or add AI.

Specify the smallest test that could disprove each top assumption before substantial code investment. For an existing product, identify the next most valuable experiment or improvement and what not to build. Give timebox, success/failure thresholds and next decision. Label proposed thresholds as hypotheses, not industry benchmarks.

## Output contract

1. **Verdict:** action, one-sentence thesis and confidence.
2. **Five-question audit:** answer, evidence, risk and counterargument for each.
3. **AI replacement table:** weighted outcomes, substitute, class, time/cost range, surviving value.
4. **Moat and business economics:** verified versus hypothetical advantages, major dependencies, distribution, unit economics and gaps.
5. **Scorecard:** dimension scores, evidence coverage, gate failures; no false precision.
6. **Best counterargument:** steelman the case against your own verdict.
7. **Action plan:** up to three priorities, experiments, decision thresholds and explicit kill criteria.

Adapt depth to the user's request. Use compact tables and direct language; avoid generic startup advice and praise without proof. When comparing several SaaS concepts, apply the same scope, assumptions and rubric to each.
