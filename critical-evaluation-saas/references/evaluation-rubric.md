# Evaluation rubric

Use 0–5 per dimension and the indicated illustrative weights. Unknowns are U, never automatically 0 or 5. Use judgment, document rationale and adapt weights explicitly before evaluation if the business model warrants it.

| Dimension | Weight | 0 | 3 | 5 |
|---|---:|---|---|---|
| Customer pain and paid demand | 20 | No meaningful problem | Clear repeated problem; buyer identified | Verified payment for an urgent recurring outcome |
| AI/internal replacement resistance | 20 | Commodity, cheaper sufficient substitutes | Some meaningful production or operational gap | Credible challengers cannot readily deliver equivalent outcome |
| Workflow criticality | 15 | Optional convenience | Recurring workflow improvement | Verified substantial disruption on loss |
| Durable assets/integrations | 15 | No special access or durable asset | Meaningful integration or distribution advantage | Measurable, controlled, compounding asset or infrastructure |
| Distribution and acquisition | 15 | No credible route to customers | Plausible channel and buyer | Repeatable measured acquisition with sustainable costs |
| Economics and retention | 15 | Structurally uneconomic or no repeat value | Feasible pricing and margin hypothesis | Demonstrated contribution margin and repeated retention |

Score = sum(weight × rating / 5) for known dimensions, then show a possible range [known sum, known sum + unknown weights] and evidence coverage (sum of weights rated). If evidence is weak, prefer a qualitative range and provisional verdict over exact numbers.

Evidence tags: E0 assumption, E1 indirect signals or documented substitute, E2 first-party buyer behavior/interviews or reproducible hands-on comparison, E3 paid usage/renewal, operational telemetry, audited or independently corroborated results. Evidence of one dimension cannot be borrowed uncritically for another. Confidence depends on relevant evidence and coverage, not the score itself.

## Decision gates

- BUILD: compelling demand, feasible delivery, sustainable economics and credible route to customers, supported by relevant evidence. Start with a bounded wedge. An illustrative score of 75+ may support but never force this outcome.
- VALIDATE: crucial facts unknown or only hypothetical; run the cheapest discriminating tests. A high hypothetical score is not permission to scale.
- PIVOT: a genuine problem exists but the solution, segment, business model, or positioning loses to an adequate substitute or has poor economics. Identify a specific alternative with an evidence plan.
- KILL: strong contrary evidence demonstrates no worthwhile demand, no viable pricing/cost balance, or an inaccessible required capability with no practical alternative. Do not kill solely because unknowns exist or a product is easy to code.

Hard constraints override scores: unsafe or unlawful model, inaccessible mandatory infrastructure, unaddressable poor margin, or confirmed inability to satisfy critical customer needs. If these are only suspected, validate first.

## Experiment library

| Assumption | Test | Evidence / decision |
|---|---|---|
| Urgent pain | Interview buyers about the last real incident; inspect current workflow with permission | Repeated concrete incidents plus measurable burden; reject hypothetical enthusiasm |
| Willingness to pay | Offer a transparent paid pilot, quote or preorder with clear terms | Actual commitments relative to a predeclared target; distinguish payment from interest |
| Replacement resistance | Build a lawful internal surrogate using public or synthetic data; measure end-to-end parity and upkeep | Determine when it meets minimum requirements, including errors and exceptions |
| Recurring value | Concierge or small MVP pilot through multiple natural usage cycles | Repeat use, renewal and measurable outcome; not just onboarding completion |
| Integration | Test authorized sandbox integration with realistic edge cases | Reliable read/write, recovery and permissions; no production data without authorization |
| Cost and distribution | Run a small channel test, estimate variable cost per active account | Compare acquisition cost, conversion and contribution with scenario sensitivity |

For each, set named segment, sample size, timebox, a priori success/failure threshold, confounders and next action. Do not claim a small experiment establishes product-market fit.

## Minimal TCO comparison

Compare annual subscription plus onboarding versus internal build hours × fully loaded labor cost plus annual upkeep, infrastructure, incident exposure, opportunity cost, integration maintenance and relevant compliance/support. For a manual alternative count time, error cost and capacity limits. Avoid double-counting; model uncertainty rather than inventing inputs.

For SaaS contribution: revenue minus usage-dependent AI, API, hosting, transaction fees, human review and marginal support. If advertising, sales or setup cost is one-off, report it separately; use assumed retention only for explicitly labeled scenarios.
