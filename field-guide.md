Field guide and technical appendix · November 29, 2026

# AI in Payments

Who chooses the route, who changes the authorization request, and what an additional settled order is worth.

<a id="takeaways"></a>
## One payment, several decisions

AI in payments spans several distinct decisions. A network can recognize a better moment to retry a renewal, an orchestrator can choose the processor, and a PSP can improve the request the issuer receives. Each can help collect the same order. The distinction matters to merchants judging value and to providers trying to understand where their products overlap.

Consider a failed subscription renewal. A card network can signal when another attempt is likely to succeed. Billing software chooses when to submit it. An orchestrator may select the processor, and that processor may change the credential or authorization message. The issuer decides whether to approve. One invoice can ultimately generate one payment even when several products helped recover it.

[DEUNA deployment options](https://docs.deuna.com/products/payments-intelligence/) · [Payrails Autopilot](https://docs.payrails.com/docs/orchestration/autopilot) · [Adyen Uplift](https://docs.adyen.com/uplift) · [Mastercard Payment Optimization](https://www.mastercard.com/us/en/business/payments/merchant-cloud/payment-optimization.html)

### Multi-PSP execution is becoming more specific

Payrails publishes how it chooses among processors, Juspay describes how it learns about alternative routes, and ProcessOut can combine eligible PSP and credential choices. Their usefulness depends on how much of the merchant’s traffic actually has interchangeable routes.

[Payrails](https://docs.payrails.com/docs/orchestration/autopilot) · [Juspay](https://github.com/juspay/hyperswitch-docs/blob/main/integration-guide/workflows/intelligent-routing/auth-rate-based-routing.md) · [ProcessOut](https://docs.processout.com/docs/defining-custom-routing-rules-1)

### The incumbent sets the baseline

Stripe, Adyen and Checkout.com already document native optimization and controlled testing. A merchant can ask the incumbent to show measured lift before committing to new routing, data or token infrastructure.

[Stripe test design](https://docs.stripe.com/payments/analytics/optimization/a-b-testing) · [Adyen experiments](https://docs.adyen.com/uplift/uplift-experiments) · [Checkout.com control](https://support.checkout.com/hc/en-us/articles/18675947298066-Acceptance-performance-uplift-calculation-with-Intelligent-Acceptance-IA)

### Analytics can win the first purchase

DEUNA and IXOPAY both let buyers start with existing data. The next commercial opportunity is to help the merchant act on a finding, test incremental value and repeat the process without giving up control of its stack.

[DEUNA](https://docs.deuna.com/products/payments-intelligence/) · [IXOPAY](https://www.ixopay.com/platform/payments-intelligence)

**Measure settled contribution.** Authorization lift, recovery GMV and processing savings answer different questions. In a merchant trial, keep the incumbent stack in control and compare settled orders or renewals after fees, retry costs, losses and vendor charges.

<a id="market-map"></a>
## Breadth and workflow depth

Merchants evaluating AI for payments face two buying decisions. First, which payment problems are worth addressing? Second, how much of the work should the product take on? A merchant investigating a new decline pattern may need a reliable explanation. A merchant with a known loss and enough traffic to test may need a product that changes live decisions and learns from their outcomes. This analysis compares 16 providers so both teams can focus on the capabilities that fit their operating model.

**Read across for breadth.** Count 15 defined levers across checkout and acceptance, recovery, routing and cost, fraud and disputes, and reconciliation and operations.

**Read up for depth.** Compare how far each provider takes the work, from diagnosis through execution and subsequent adaptation.

Breadth counts distinct documented AI levers out of 15. Depth averages the strongest documented stage in each covered workflow family. The dividers sit between five and six levers and at D2.5. Worldpay and PayPal / Braintree share a coordinate. The horizontal scale shows the range used by the plotted products.

<a id="placement"></a>
### How to read the map

Breadth counts documented interventions across 15 levers. Depth averages the highest supported stage in each covered workflow family, giving each family equal weight. A specialist can therefore reach 4.00 on one adaptive workflow. The dividing lines are editorial conventions. The [scorecard](#market-scores) shows the evidence behind each point.

### What the market map shows

**Multi-workflow execution has two implementation paths** Adyen, Stripe and Checkout.com combine native real-time interventions with controlled experimentation. Athia and Payrails bring execution to eligible orchestration flows and cover more adjacent merchant operations. ProcessOut adds a distinct multi-PSP execution surface within Checkout.com. Compare route eligibility and native behavior before choosing.

**Coverage and execution can move independently** IXOPAY spans performance, costs and operations, with payment recommendations and an alert-authoring workflow. Primer also has broad analytical coverage and executes its credential decision. Verify any broader live processor selection on the proposed deployment.

**A narrow product can have the deepest specific workflow** Juspay earns D4 for its adaptive processor policy. Worldpay and PayPal / Braintree have the same portfolio coordinates, with different route, retry and risk exposures. An exact tie on the map still leads to different pilots.

**Recovery has several distinct mechanics** Yuno brings customer outreach into scope. BridgerPay focuses on immediate cross-PSP retries. Mastercard adds a network signal that the buyer’s recovery system acts on. Measure the interventions against the same renewal deadline and baseline.

<a id="workflow"></a>
## How far can a payment workflow run?

A product may explain a loss, propose a remedy, apply a treatment or learn from the result. Consider a rise in issuer declines. Identifying the affected issuer, approving a route change and demonstrating that the change recovered orders are three separate accomplishments. The same product may reach a different stage in each workflow.

| Depth | Stage | What the product does | Ask the vendor to show |
| --- | --- | --- | --- |
| D1 | Diagnose | Detect and explain a problem using relevant payment data. | Which issuer or credential drove the decline change? |
| D2 | Recommend | Propose a specific action and leave application with the merchant. | Which cohort should we move, and where? |
| D3 | Execute | Apply the model-driven action within configured controls. A human may approve it first. | Which eligible route was selected, and why? |
| D4 | Measure and adapt | Execute and feed realized outcomes into later decisions or controlled policy updates. | Which outcomes changed the policy, and how can we roll it back? |

**Commercial diligence.** Confirm eligible traffic, data rights, connector coverage, integration cost and current merchant availability. Keep evidence quality visible separately. Documentation supports a capability claim, while an eligible holdout supports an incremental impact claim. Track announcements and previews as availability items.

Athia illustrates the difference between having data and having authority. An external feed can establish where acceptance fell. Creating a controlled experiment also requires an approved connection, a defined action and a way to observe the outcome. IXOPAY’s standalone analytics and Payrails’ live routing provide useful comparisons at either end of that workflow.

[Athia deployment options](https://docs.deuna.com/products/payments-intelligence/) · [IXO AI](https://www.ixopay.com/platform/intelligence-payment-optimization/ixo-ai) · [Athia Acceptance Agent](https://docs.deuna.com/docs/athia-acceptance-agent/)

<a id="ownership"></a>
## Who makes the payment decision?

A single order can pass through several products described as AI optimization. The most revealing comparison follows the information each product sees, the decision it controls and the system that records the outcome. Two products can contribute to different steps on the same order. They can also both claim credit for one recovery.

| Decision | Information available | Who chooses | Who acts and observes the result |
| --- | --- | --- | --- |
| First-attempt processor | Prior approvals by issuer, credential and eligible PSP. | An orchestrator ranks or selects among contracted routes. Payrails scores providers with training history. | The chosen PSP submits the authorization. The orchestrator sees its response. Settlement reports establish the final outcome. |
| Credential and authorization message | Token availability, card details and issuer response history. | ProcessOut can choose an eligible PSP and credential. On a Checkout.com route, Intelligent Acceptance can separately adapt the authorization treatment. | The acquirer submits the request. A non-Checkout.com route may retain the ProcessOut decision while losing the native treatment. Join both layers’ records. |
| Immediate retry | Decline reason, original treatment, alternative path and scheme eligibility. | A PSP can retry internally. An orchestrator can choose a second PSP. Both may be eligible for the same failed order. | Assign responsibility for the next attempt and a shared stop condition. Count settlement once even if both systems report a recovery. |
| Scheduled renewal retry | Invoice history, decline class and sometimes a new network signal. | Mastercard Payment Alerts can indicate when conditions favor a retry. Billing or recovery software determines how the alert fits its schedule. | The authorized system retries through a PSP. The billing ledger shows whether the invoice was paid before the collection window closed. |
| Operational investigation | Normalized processor reports, order events, fee records and incident history. | An analyst or agent identifies a cause. An authorized operator or workflow approves a remedy. Athia documents a schedule, evidence review and experiment gate. | An enabled tool changes the policy. The experiment owner monitors outcomes. Document the handoff when investigation and execution use different systems. |

**One order across two layers.** ProcessOut might choose a processor and a network token for a purchase. If it selects Checkout.com, Intelligent Acceptance may also adjust the issuer-facing message. A successful authorization reflects the whole path. To attribute value, the merchant needs the route chosen, the native treatment applied and a comparison with the same eligible baseline. On an external acquiring leg, confirm the treatments that processor supplies.

[Payrails training and route eligibility](https://www.payrails.com/blog/payments-on-autopilot) · [Stripe Adaptive Acceptance engineering](https://stripe.com/blog/ai-enhancements-to-adaptive-acceptance) · [Mastercard Payment Alerts](https://www.mastercard.com/us/en/business/payments/merchant-cloud/payment-optimization.html) · [DEUNA governed workflows](https://docs.deuna.com/docs/athia-agentic-workflows/) · [Hyperswitch routing and recovery ownership](https://juspay.io/blog/what-is-juspay-hyperswitch-open-source-payment-orchestration) · [ProcessOut routing and credential selection](https://docs.processout.com/docs/defining-custom-routing-rules-1) · [Checkout.com native treatments](https://www.checkout.com/blog/smart-ai-payment-optimization)

<a id="orchestration"></a>
## Orchestration platforms

Orchestrators gain an advantage when a merchant has meaningful choices across PSPs. Those choices are narrower than a connector count suggests. Two providers must be able to serve the same transaction under the relevant entity, currency, credential, authentication and capture requirements. The best technical comparison starts with the amount of traffic that can actually move and what the router does when a route becomes unavailable.

There are also two different ways to buy. A team with fragmented reporting can start with standalone diagnostics and keep executing through its current stack. A merchant with interchangeable routes may want the platform to make live choices. The profiles compare the public product evidence for both and identify an opportunity grounded in what peers already show.

| Company and product | Strongest buying case | Closest substitute and condition | Product opportunity and evidence |
| --- | --- | --- | --- |
| <a id="deuna"></a>**DEUNA** Athia [Deployment](https://docs.deuna.com/products/payments-intelligence/) · [Acceptance Agent](https://docs.deuna.com/docs/athia-acceptance-agent/) · [Model lifecycle](https://docs.deuna.com/docs/athia-model-training-testing/) [DEUNA governed workflows](https://docs.deuna.com/docs/athia-agentic-workflows/) [Technical profile](#tech-deuna) | A team can investigate a performance loss across PSPs and carry the finding into an approved experiment. That handoff is Athia’s clearest potential advantage. | **Substitute.** IXOPAY for investigation followed by a merchant-run change. Payrails for a known routing decision. **Constraint.** External feeds can support diagnosis before DEUNA has authority to change a live payment. Each missing connection or approval adds a handoff. | Publish an action-by-connector matrix and a controlled case showing the path from external data to measured production outcomes. **Decisive evidence.** Time the same incident from first alert to controlled exposure. Compare analyst hours, manual transfers and incremental settled contribution. |
| <a id="primer"></a>**Primer** Companion / Autopilot [November product update](https://primer.io/blog/building-the-next-chapter-of-primer) · [Credential optimization](https://primer.io/what-we-released-2026/q3) [Technical profile](#tech-primer) | A team already using Primer can investigate a decline pattern in Companion and use Autopilot for first-attempt token or card-number selection. | **Substitute.** ProcessOut when the credential and processor must be chosen together. **Constraint.** The business case weakens when the loss comes from processor choice and the desired model-led action is unavailable on the account. | Publish rollout status, connector limits and measured results for processor choice and joint credential selection. **Decisive evidence.** Show which eligible issuer cohorts gained from credential choice and what changed after fallback fees and subsequent recovery. |
| <a id="ixo"></a>**IXOPAY** Payments Intelligence / IXO AI [Standalone offering](https://www.ixopay.com/platform/payments-intelligence) · [Data and fees](https://documentation.ixopay.com/modules/docs/payments-intelligence/platform/payments) · [Routing](https://documentation.ixopay.com/docs/guides/features/smart-transaction-routing) [Technical profile](#tech-ixo) | A payments or finance team can reconcile inconsistent PSP reporting and investigate fees without moving transaction traffic. | **Substitute.** DEUNA in data-only mode, or a merchant-maintained warehouse and analyst. **Constraint.** The value depends on the completeness of source reports and the team’s ability to act on a finding. | Show how an IXO AI recommendation becomes a reviewable routing change with a control group and rollback. **Decisive evidence.** Trace one fee variance from the source statement to an alert, an owner and a verified correction. |
| <a id="payrails"></a>**Payrails** Ask Payrails / Autopilot [Runtime](https://docs.payrails.com/docs/orchestration/autopilot) · [Objectives](https://www.payrails.com/blog/payments-on-autopilot) · [Controlled routing trial](https://www.payrails.com/blog/how-we-use-machine-learning-to-lift-authorization-rates-payrails) [Payrails training and route eligibility](https://www.payrails.com/blog/payments-on-autopilot) [Technical profile](#tech-payrails) | A merchant with overlapping traffic on two established PSPs can inspect calibrated approval estimates and delegate first choice and subsequent attempts. | **Substitute.** ProcessOut for joint route and credential selection, or Juspay for controlled exploration of alternate routes. **Constraint.** Autopilot skips providers outside its training history. A newly contracted acquirer may require deliberately allocated traffic before it can compete. | Demonstrate higher settled contribution with fee-aware routing while honoring PSP volume floors and fraud guardrails. **Decisive evidence.** Show the onboarding policy for a new provider and measured performance on eligible routes before and after enough local history accrues. |
| <a id="yuno"></a>**Yuno** Payments Concierge / Smart Routing / NOVA [Smart Routing](https://www.y.uno/en/product-updates/introducing-smart-routing) · [Concierge](https://y.uno/en/payments-concierge) · [NOVA](https://y.uno/en/product/nova) [Technical profile](#tech-yuno) | Routing and customer outreach address different losses. NOVA can help when completing a payment depends on the customer taking another step. | **Substitute.** Existing billing outreach for customer-assisted recovery, or a silent cascade such as Bridger Retry when the customer can stay out of the flow. **Constraint.** Some customers would return unaided. Contact permissions, channel reach and contact costs affect the result. | Publish scoring and failover controls, and isolate recoveries attributable to NOVA from card retries and ordinary customer return. **Decisive evidence.** Compare incremental paid orders at the same deadline, contact costs and opt-outs against the merchant’s ordinary outreach. |
| <a id="juspay"></a>**Juspay Hyperswitch** Auth-Rate Routing / Revenue Recovery [Routing policy](https://github.com/juspay/hyperswitch-docs/blob/main/integration-guide/workflows/intelligent-routing/auth-rate-based-routing.md) · [Convesio](https://hyperswitch.io/case-studies/zero-disruption-upgrade-how-convesio-unlocked-smart-routing-with-juspay-hyperswitch) · [Revenue Recovery](https://hyperswitch.io/revenue-recovery) [Hyperswitch recovery engine](https://hyperswitch.io/revenue-recovery) · [Hyperswitch routing and recovery ownership](https://juspay.io/blog/what-is-juspay-hyperswitch-open-source-payment-orchestration) [Technical profile](#tech-juspay) | Hyperswitch exposes routing exploration controls and separately offers recurring-payment recovery on top of an existing billing system. | **Substitute.** Payrails for learned processor selection, or the billing platform’s existing scheduler for renewals. **Constraint.** Routes need comparable traffic to learn. In recovery, public materials describe both ML and merchant configuration, leaving the division of timing decisions open. | Publish a named bandit trial, measured exploration cost and which controls are available on hosted and self-managed deployments. **Decisive evidence.** Demonstrate a renewal where model output changes the schedule, identify the operator-set limits and compare recovery at the same billing deadline. |
| <a id="bridger"></a>**BridgerPay** Bridger AI / Bridger Retry [Bridger AI](https://bridgerpay.com/bridger-ai) · [Waves Audio](https://bridgerpay.com/stories/waves-audio-bridgerpay-powering-payments) [Technical profile](#tech-bridger) | A merchant with a compatible second PSP can attempt to rescue an eligible failed payment while the shopper is still present. | **Substitute.** The merchant’s existing fallback rules or a Payrails cascade. **Constraint.** Recovered volume includes orders that ordinary fallback or a later customer attempt might have saved. | Expose why a retry happened, the eligible alternatives, and value incremental to the merchant’s existing retry policy. **Decisive evidence.** Compare distinct settled orders against existing fallback, with decline eligibility, fee per attempt and duplicates visible. |
| <a id="gr4vy"></a>**Gr4vy** Grace [Grace](https://gr4vy.com/intelligence/grace/) · [Routing](https://gr4vy.com/optimize/routing/) [Technical profile](#tech-gr4vy) | Grace can help a payments operator investigate which issuers or providers drove a change while the merchant retains control of routing policy. | **Substitute.** IXO AI for cross-provider investigation, or a payments analyst working from the same normalized data. **Constraint.** An operator must translate advice into a configuration change. If approvals or testing are the bottleneck, faster diagnosis alone has limited value. | Let a user turn an evidence-backed recommendation into a reviewable routing experiment, with approval and a rollback path. **Decisive evidence.** Time a blinded incident investigation through an approved change and check whether a second operator can reproduce the conclusion. |
| <a id="spreedly"></a>**Spreedly** Ask Spreedly / Composer / Optimize [AI Analytics](https://developer.spreedly.com/docs/ai-analytics) · [Composer](https://developer.spreedly.com/docs/routing-rules-1) · [External assessment](https://www.spreedly.com/lp/payments-intelligence) [Technical profile](#tech-spreedly) | A team managing an existing vault can connect questions about credential health to its transaction and gateway data before changing payment flows. | **Substitute.** Primer’s combination of vault and analytics, or the merchant’s current vault reporting and analyst. **Constraint.** A recommendation creates little value if the credential cannot be used on the alternative route or the team cannot test a change. | Clarify current availability of statistical Smart Routing and show how a vault insight can be translated into a measured treatment. **Decisive evidence.** Follow a credential cohort from analysis through an eligible route change, including authentication, capture and refund support. |

<a id="processing"></a>
## PSPs, acquirers and network

PSPs and acquirers can improve payments within the processing flow by changing how they authenticate, format or retry a request. For a merchant with volume concentrated at one PSP, these capabilities are often the simplest place to measure lift. Compare a new tool with the incumbent’s best enabled configuration on the same eligible cohort, with enough data to separate better acceptance from changes in fraud or retry cost.

Mastercard adds a separate perspective through its network data. Adaptive Authorization can enhance eligible requests. Payment Alerts signals when a retry may succeed, while the merchant or its integration submits it. Checkout.com appears once in the profiles, with its processing and orchestration products assessed at their respective points in the payment flow.

[Mastercard eligibility and execution](https://www.mastercard.com/us/en/business/payments/merchant-cloud/payment-optimization.html) · [ProcessOut routing](https://docs.processout.com/docs/defining-custom-routing-rules-1) · [Checkout.com Intelligent Acceptance](https://www.checkout.com/products/intelligent-acceptance)

| Company and product | Strongest buying case | Closest substitute and condition | Product opportunity and evidence |
| --- | --- | --- | --- |
| <a id="checkout"></a>**Checkout.com** Intelligent Acceptance / ProcessOut [Intelligent Acceptance](https://www.checkout.com/products/intelligent-acceptance) · [ProcessOut](https://docs.processout.com/docs/defining-custom-routing-rules-1) · [Native holdout](https://support.checkout.com/hc/en-us/articles/18675947298066-Acceptance-performance-uplift-calculation-with-Intelligent-Acceptance-IA) [Intelligent Acceptance billing basis](https://support.checkout.com/hc/en-us/articles/18675819340178-Understand-Intelligence-Acceptance-IA-charges) [Technical profile](#tech-checkout) | ProcessOut can choose an eligible PSP and credential. An order routed to Checkout.com can also receive native Intelligent Acceptance treatment. | **Substitute.** Payrails for cross-PSP routing and Stripe or Adyen for eligible native processing optimization. **Constraint.** Sending traffic to another acquirer changes which native treatments can run. The portfolio’s combined feature list overstates what any one payment receives. | Publish an end-to-end capability matrix and measure the incremental contribution of orchestration and native acceptance separately. **Decisive evidence.** Join the route decision, native treatment, fee and settlement on one order. Measure the extra contribution from each layer where controls permit. |
| <a id="stripe"></a>**Stripe** Authorization Boost / Billing Smart Retries [Authorization Boost](https://docs.stripe.com/payments/analytics/optimization) · [A/B test](https://docs.stripe.com/payments/analytics/optimization/a-b-testing) · [Orchestration](https://docs.stripe.com/payments/orchestration) · [Retry signal](https://docs.stripe.com/billing/revenue-recovery/smart-retries-signal) [Stripe Adaptive Acceptance engineering](https://stripe.com/blog/ai-enhancements-to-adaptive-acceptance) [Technical profile](#tech-stripe) | Adaptive Acceptance models which declines are recoverable and can alter the retry request. Stripe describes a model pipeline capable of deploying updates several times per week. | **Substitute.** The incumbent Stripe configuration is the baseline for an added optimizer. Adyen Uplift is a processing alternative when a platform decision is open. **Constraint.** Benefits depend on the Stripe-eligible share of volume and which native treatments already run. Retraining capability alone cannot establish merchant-specific lift. | Publish which authorization and recovery treatments apply on each external route, with auditable test exports. **Decisive evidence.** Expose assignment, actual treatment and settled outcomes against the merchant’s current configuration. Identify which improvements survive after fees. |
| <a id="adyen"></a>**Adyen** Uplift [Architecture](https://www.adyen.com/knowledge-hub/the-ai-behind-uplift) · [Enablement](https://docs.adyen.com/partners/uplift-enablement) · [Experiments](https://docs.adyen.com/uplift/uplift-experiments) [Technical profile](#tech-adyen) | Uplift connects checkout, authentication, risk and eligible authorization choices within one processing environment, where decisions at one stage can affect the next. | **Substitute.** Stripe’s native suite or Checkout.com Intelligent Acceptance for overlapping acceptance decisions. **Constraint.** Available routes, checkout integration and experiment controls determine which interventions the merchant can expose and measure. | Make intervention-level results easier to export and join to the merchant’s wider multi-PSP baseline. **Decisive evidence.** Separate the effects on abandonment, authorization and mature fraud loss for one change, then measure the combined effect. |
| <a id="worldpay"></a>**Worldpay** Revenue Boost / Dynamic Routing [Revenue Boost](https://www.worldpay.com/en/products/revenue-boost) · [Dynamic Routing](https://www.worldpay.com/en/products/dynamic-routing) [Technical profile](#tech-worldpay) | Revenue Boost can manage credential selection and immediate recovery on existing Worldpay card traffic. Eligible debit routing offers a separate cost decision. | **Substitute.** The merchant’s existing credential and retry settings, or comparable native tooling at Stripe or Checkout.com. **Constraint.** Credential-cost savings and approvals recovered come from different mechanisms and have different denominators. | Publish a merchant-facing holdout protocol separating token/PAN choice, retry contribution and debit-network savings. **Decisive evidence.** Supply a holdout with separate treatment flags for credential choice, retry and network route, joined to actual fees. |
| <a id="paypal"></a>**PayPal / Braintree** Payment Optimization / Orchestration [Native optimization](https://www.paypal.com/us/business/payment-processing/auth-rate-optimization) · [Connector coverage](https://developer.paypal.com/braintree/docs/guides/orchestration/overview/) [Technical profile](#tech-paypal) | A Braintree merchant can combine native payment optimization with selected external acquiring connections while keeping supported operations together. | **Substitute.** An independent orchestrator when feature parity across several external acquirers is central. **Constraint.** Connector-specific token, wallet and authentication support affects where a native or partner intervention can run. | Publish parity by connector and separate PayPal-native, external-provider and partner-recovery effects in reporting. **Decisive evidence.** Trace one native and one externally acquired order through authorization, capture, refund and dispute ownership, with each intervention identified. |
| <a id="nuvei"></a>**Nuvei** Optimize / Smart Retry [Optimize](https://www.nuvei.com/solutions/authorization-optimization) · [Decision points](https://www.nuvei.com/posts/how-to-improve-payment-approval-rates-across-the-entire-transaction-lifecycle) [Technical profile](#tech-nuvei) | Local acquiring relationships, authentication and retry treatment can address a market where the existing route performs poorly. | **Substitute.** A direct local acquirer accessed through the merchant’s existing orchestrator. **Constraint.** An approval gain after launch can come from the new acquiring connection alone. That changes the value attributable to optimization. | Publish controlled cohort results that separate local acquiring gains from adaptive message, authentication and retry changes. **Decisive evidence.** Hold the local route fixed and compare treatment against its default settings, using settled contribution and mature losses. |
| <a id="mastercard"></a>**Mastercard** Payment Optimization Platform [Platform and eligibility](https://www.mastercard.com/us/en/business/payments/merchant-cloud/payment-optimization.html) · [How the signal works](https://www.mastercard.com/us/en/news-and-trends/stories/2026/payment-optimization.html) [Mastercard Payment Alerts](https://www.mastercard.com/us/en/business/payments/merchant-cloud/payment-optimization.html) [Technical profile](#tech-mastercard) | Payment Alerts supplies a retry signal that may add information to an existing renewal scheduler. Adaptive Authorization separately enriches eligible requests. | **Substitute.** The timing prediction already available in the merchant’s billing platform or PSP. **Constraint.** Value depends on eligible Mastercard volume, timely alert delivery and whether the merchant can act before its collection window closes. | Publish richer integration coverage and an incremental recovery test alongside an existing PSP or merchant retry policy. **Decisive evidence.** Add the signal to the existing scheduler in one randomized arm and measure additional collected renewals, attempts and fees by the same deadline. |

<a id="scope"></a>
## Where the market extends beyond the 16

The 16 selected platforms anchor a comparable November 21 market snapshot. Other companies also supply AI within payment acceptance, processing or orchestration. Three examples establish where the selection boundary matters. Each broadens a different part of the comparison.

| Company and product | What the public evidence establishes | Why it matters to this analysis |
| --- | --- | --- |
| Razorpay · Optimizer | Razorpay describes tree-based models that use payment data to choose gateways. | A comparison of multi-gateway optimization for India would be incomplete without considering a provider trained on local payment patterns. |
| Antom · Copilot | The merchant portal assistant monitors operational signals and uses retrieval and domain-specific operating procedures across integration, risk, disputes and payment performance. | Operations intelligence also comes from PSPs. Separate the ability to surface and investigate a problem from the authority to change a payment. |
| Visa Acceptance Solutions · Decision Manager | The acceptance platform uses machine learning for risk scoring and merchant fraud decisions. | When a suite receives credit for fraud tooling, an acceptance platform with a dedicated risk product is a relevant comparator for that decision. |

These adjacent products have no placement in the November 21 scorecard. Their inclusion here identifies specific alternatives a reader could otherwise overlook. Across the market, the enduring comparison is between decisions the merchant can already make and the additional decisions a product enables on eligible volume.

[Razorpay Optimizer routing models](https://razorpay.com/blog/boost-payments-success-rates-with-optimizers-ai-ml-routing/) · [Antom Copilot architecture and scope](https://www.antom.com/news/ant-international-upgrades-antom-copilot-to-advance-domain-specific-agentic-ai-to-solve-global-payment-complexity) · [Visa Acceptance Solutions Decision Manager](https://www.visaacceptance.com/en-us/solutions/decision-manager.html)

<a id="economics"></a>
## What is an additional settled order worth?

The commercial question turns on three counts: orders eligible for optimization, transactions on which an intervention is billed, and additional orders that settle because of it. In a live comparison, measure the last quantity against the incumbent over the same window. Use the contract’s billing unit for the second. Checkout.com, for example, says it charges once per transaction to which it applies Intelligent Acceptance optimization, even if it applies several changes.

| For 1,000 treated orders | Subscription renewal | Low-margin retail purchase |
| --- | --- | --- |
| Additional settled orders vs. control | 2 | 2 |
| Contribution per incremental order, before payment costs | $20 | $5 |
| Additional contribution before fees and losses | $40 | $10 |
| Break-even fee per treated order before other incremental costs | 4¢ | 1¢ |
| At an illustrative 2¢ fee per treated order | +$20 | −$10 |

Suppose each randomized arm contained 2,000 eligible orders, 1,000 orders in the challenger arm received one billable treatment each, and two more orders settled in that arm. That is a 0.1-percentage-point gain across eligible orders. The fee is paid on the 1,000 treated orders. Comparing only orders selected for treatment could bias the estimate. A uniform rollout would conceal a profitable renewal cohort and a loss-making retail cohort. The 2¢ fee is hypothetical. If a contract bills attempts, break out the number of billed transactions per order. Include incremental acquiring, retries, refunds, fraud and rollout costs before setting a deployment threshold.

**The operations case has a different unit.** Cutting an investigation from eight analyst hours to three saves five hours. At an illustrative loaded cost of $80 per hour, that releases $400 of team capacity per incident. Track elapsed time to an approved fix separately. Count any subsequent payment lift once, when the experiment measures it. Capacity released becomes a cash saving only if spending actually falls.

[Intelligent Acceptance billing basis](https://support.checkout.com/hc/en-us/articles/18675819340178-Understand-Intelligence-Acceptance-IA-charges)

<a id="pilot-tests"></a>
## What a useful pilot reveals

A product demonstration establishes what can run. A comparative test establishes what changes for the merchant. Three tests expose different gaps between a documented feature and its practical value.

### A processor with no traffic history

Replay the first day after adding an acquirer. Identify the default route, who allocates its first live traffic, the exploration limit and the stop condition. At day thirty, inspect how many comparable attempts each route actually saw, how uncertainty changed and what would promote the new provider. Payrails documents skipping providers outside the model’s history. Juspay recommends meaningful comparable traffic before turning on authorization-rate routing. High total merchant volume may still leave a particular issuer and currency sparse.

### An optimizer above an active incumbent

Keep existing eligible protections and optimization active. Randomize eligible orders between incumbent alone and incumbent plus challenger. This measures the value of adding the challenger. When controls and volume allow, use four arms: ordinary baseline, incumbent only, challenger only and both. Keep essential protections in every arm. If the incremental gain with both is smaller than the sum of the standalone gains, investigate overlap in what the products recover. If the native treatment cannot be disabled, report the incremental result that the two-arm design can establish.

### The same incident for every operations product

Give each finalist the same de-identified incident, with the eventual cause and outcome withheld. Ask the team to identify the affected cohort, rule out alternative causes, propose a reversible change and take it as far as its permissions allow. Record diagnosis accuracy, analyst time, handoffs, elapsed time to an approved experiment and the first result that would trigger rollback. An accurate answer delivered quickly has real value even if an operator must run the experiment.

[Payrails training and route eligibility](https://www.payrails.com/blog/payments-on-autopilot) · [Hyperswitch routing and recovery ownership](https://juspay.io/blog/what-is-juspay-hyperswitch-open-source-payment-orchestration) · [Adyen live experiment eligibility](https://docs.adyen.com/uplift/uplift-experiments) · [DEUNA governed workflows](https://docs.deuna.com/docs/athia-agentic-workflows/)

<a id="appendix"></a>
Technical appendix

## How the comparison was built

The appendix traces each position on the market map to its underlying levers, then documents the decisions, deployment limits and evidence for each provider. The final tables show how an experiment connects those decisions to settlement.

<a id="method"></a>
## Scoring method and vendor results

The scorecard reflects published evidence as of November 21, 2026. Each lever counts once toward breadth. Each covered family contributes its highest evidenced stage to the depth average. Production eligibility depends on the account and integration. A position on the map describes documented scope and does not estimate merchant lift.

<a id="breadth-rubric"></a>
### The 15 breadth levers

The same intervention is credited to its primary lever. Distinct interventions can receive separate credit, such as choosing a first-attempt processor and deciding whether to run a later retry. The scoring unit is the named capability in an eligible merchant deployment.

| Workflow family | Documented AI levers |  |  |
| --- | --- | --- | --- |
| Checkout and acceptance | **A.P**<br>Checkout or payment-method presentation | **A.T**<br>Authorization or authentication performance and treatment | **A.K**<br>Credential selection, lifecycle or performance |
| Decline and renewal recovery | **R.I**<br>Immediate retry or cascade | **R.S**<br>Deferred retry timing or recovery signal | **R.U**<br>Customer-assisted recovery outreach |
| Routing and payment cost | **C.P**<br>Processor or acquiring-route choice | **C.N**<br>Card-network or scheme-route choice | **C.F**<br>Fee analysis or independent cost intervention |
| Fraud and disputes | **F.R**<br>Fraud risk scoring or policy | **F.D**<br>Dispute investigation, evidence or response | **F.P**<br>Pre-dispute prevention or resolution |
| Reconciliation and operations | **O.M**<br>Payment anomaly monitoring or investigation | **O.X**<br>Reconciliation, matching or exception analysis | **O.W**<br>Scheduled reporting or other operations workflows |

<a id="market-scores"></a>
### Vendor scorecard

| Company and products | Breadth | Depth | Scored levers and stages | Placement rationale and primary sources | Merchant diligence |
| --- | --- | --- | --- | --- | --- |
| <a id="score-deuna"></a>[DEUNA](#tech-deuna) Athia | 9 / 15 | 3.20 | A.P · D3<br>A.T · D4<br>R.I · D4<br>R.S · D2<br>C.P · D4<br>C.F · D2<br>F.D · D2<br>O.M · D2<br>O.X · D2 | **Broad execution**<br>Athia covers checkout presentment, authorization and retry in the acceptance path, plus cost, disputes and reconciliation. The live acceptance model uses outcomes to adapt. Dispute and reconciliation scores reflect the recommend or exception-assist stage. Presentment and actions depend on account and provider. [Agent portfolio](https://docs.deuna.com/agents/) · [Checkout](https://docs.deuna.com/products/agents/conversion-optimization/) · [Acceptance feedback](https://docs.deuna.com/docs/athia-acceptance-agent/) · [Cost](https://docs.deuna.com/products/agents/cost-optimization/) · [Disputes](https://docs.deuna.com/products/agents/disputes/) · [Reconciliation](https://docs.deuna.com/products/agents/reconciliation/) | Use existing PSP data to identify one loss, then verify the path to live action and an incumbent holdout.<br> **Verify.** Agent access, enabled connectors and authority outside the acceptance workflow. |
| <a id="score-adyen"></a>[Adyen](#tech-adyen) Uplift and Auto Rescue | 8 / 15 | 3.75 | A.P · D3<br>A.T · D4<br>A.K · D3<br>R.I · D3<br>R.S · D3<br>C.P · D4<br>C.N · D4<br>F.R · D4 | **Broad execution**<br>Uplift scores checkout presentation, token and authorization treatment, risk and eligible acquiring or network routes. Auto Rescue schedules eligible renewal retries. Outcome-based challenger evaluation and controlled promotion support the depth score for Uplift. [Uplift model lifecycle](https://www.adyen.com/knowledge-hub/the-ai-behind-uplift) · [Optimize and routing](https://www.adyen.com/uplift/optimize) · [Feature enablement](https://docs.adyen.com/partners/uplift-enablement) · [Auto Rescue](https://docs.adyen.com/online-payments/auto-rescue/cards/) | Compare merchant-controlled risk, routing and acceptance interventions on the same eligible Adyen traffic.<br> **Verify.** Route eligibility, intervention attribution and exposure outside Adyen processing. |
| <a id="score-stripe"></a>[Stripe](#tech-stripe) Payments Intelligence Suite, Billing and Radar | 8 / 15 | 3.25 | A.P · D3<br>A.T · D3<br>A.K · D3<br>R.I · D3<br>R.S · D3<br>C.N · D3<br>F.R · D4<br>F.D · D3 | **Broad execution**<br>Adaptive Acceptance changes eligible authorization, credential and retry treatment, including eligible debit paths. Billing predicts renewal timing. Dynamic payment methods optimize presentment. Radar refines fraud models from observed activity, and eligible Smart Disputes can assemble and submit evidence. [Payments Intelligence Suite](https://stripe.com/blog/using-ai-optimize-payments-performance-payments-intelligence-suite) · [Authorization Boost](https://docs.stripe.com/payments/analytics/optimization) · [Payment method presentment](https://docs.stripe.com/payments/payment-methods/dynamic-payment-methods) · [Billing Smart Retries](https://docs.stripe.com/billing/revenue-recovery/smart-retries) · [Smart Disputes](https://docs.stripe.com/disputes/smart-disputes) | Use Stripe’s strongest eligible controls as the baseline. Test eligible native improvements by lever and confirm what travels off Stripe.<br> **Verify.** Which treatment flags are exportable and whether the relevant module runs on external payments. |
| <a id="score-payrails"></a>[Payrails](#tech-payrails) Autopilot and Ask Payrails | 7 / 15 | 3.20 | A.T · D3<br>R.I · D4<br>C.P · D4<br>C.F · D2<br>F.D · D2<br>O.M · D2<br>O.X · D3 | **Broad execution**<br>Autopilot learns from outcomes when choosing providers and retry paths. The connected AI portfolio documents automatic 3DS decisions, fee anomaly insights, dispute evidence and LLM-assisted matching. Approval is the live Autopilot objective. Cost analysis scores independently of proposed cost-aware routing. [Autopilot runtime](https://docs.payrails.com/docs/orchestration/autopilot) · [Outcome learning](https://www.payrails.com/blog/payments-on-autopilot) · [Connected AI workflows](https://www.payrails.com/ai) | Compare measurable adaptive routing with merchant-controlled alternatives and verify which finance and disputes actions are enabled.<br> **Verify.** Fee-based route choice availability, sample needs and chargeback action owner. |
| <a id="score-yuno"></a>[Yuno](#tech-yuno) Smart Routing, Concierge and NOVA | 7 / 15 | 2.50 | A.P · D2<br>A.T · D2<br>R.I · D3<br>R.U · D3<br>C.P · D3<br>C.F · D2<br>O.M · D2 | **Broad execution**<br>Concierge recommends payment-method and performance changes and flags issues. Smart Routing sends eligible traffic among PSPs and can cascade. NOVA is a distinct customer outreach intervention. Fee insights are advisory. [Smart Routing](https://www.y.uno/en/product-updates/introducing-smart-routing) · [Concierge](https://y.uno/en/payments-concierge) · [Concierge fee transparency](https://y.uno/en/newsroom/yuno-launches-payments-concierge) · [NOVA](https://y.uno/en/product/nova) | Compare the routing policy and outreach against separate baselines, including ordinary customer recovery.<br> **Verify.** How frequently route estimates update and which outreach outcomes are incremental. |
| <a id="score-primer"></a>[Primer](#tech-primer) Companion and Autopilot | 7 / 15 | 2.25 | A.T · D2<br>A.K · D3<br>C.P · D2<br>C.F · D1<br>F.D · D1<br>O.M · D2<br>O.W · D3 | **Broad decision support**<br>Autopilot runs the first-attempt network token versus PAN decision. Companion can investigate PSP performance and fees, query disputes, and schedule analysis. Model-led PSP execution is excluded pending documented availability on the evaluated deployment. [Companion and Autopilot](https://primer.io/blog/building-the-next-chapter-of-primer) · [Released credential decision](https://primer.io/what-we-released-2026/q3) · [Companion in practice](https://www.primer.io/case-studies/airalo) | Buy credential execution if network-token economics matter. Test whether separate Companion recommendations can be turned into a controlled routing change.<br> **Verify.** Processor-selection access and whether token choice learns from the buyer’s outcomes. |
| <a id="score-ixo"></a>[IXOPAY](#tech-ixo) IXO AI and Payments Intelligence | 7 / 15 | 1.80 | A.T · D2<br>R.I · D1<br>C.P · D2<br>C.F · D2<br>F.R · D1<br>F.D · D1<br>O.M · D3 | **Broad decision support**<br>IXO AI investigates declines and retry behavior, simulates routing and fees, and explains risk or chargeback trends. It can create monitored alerts from chat. The wider platform offers reconciliation. That capability is outside the counted AI levers without clearer documentation of AI-led matching or reconciliation analysis. A separate rules engine applies payment routing. [IXO AI](https://www.ixopay.com/platform/intelligence-payment-optimization/ixo-ai) · [Fee, reconciliation and risk](https://www.ixopay.com/platform/payments-intelligence) · [Retry and scenario tools](https://documentation.ixopay.com/releases/pi-2026-09) · [Chat to alert](https://documentation.ixopay.com/releases/pi-2026-10) · [Routing rules](https://documentation.ixopay.com/docs/guides/features/smart-transaction-routing) | Start with the quality of connected data and an actionable fee or authorization diagnosis. Check how the finding becomes a change in production.<br> **Verify.** Whether any AI recommendation can change a live route without separate merchant configuration. |
| <a id="score-checkout"></a>[Checkout.com](#tech-checkout) Intelligent Acceptance, ProcessOut and Fraud Detection | 6 / 15 | 3.75 | A.T · D4<br>A.K · D3<br>R.I · D4<br>C.P · D3<br>C.N · D4<br>F.R · D3 | **Broad execution**<br>Intelligent Acceptance uses tested production changes for authorization formatting, selective retry and scheme routing. ProcessOut chooses eligible PSPs and credentials. The adjacent Fraud Detection module supplies ML risk scoring. [Intelligent Acceptance](https://www.checkout.com/products/intelligent-acceptance) · [Outcome-led promotion](https://www.checkout.com/blog/smart-ai-payment-optimization) · [ProcessOut selection](https://docs.processout.com/docs/defining-custom-routing-rules-1) · [Fraud Detection](https://www.checkout.com/products/fraud-detection) | Test each contribution separately. ProcessOut route selection and Checkout.com’s native intervention can affect the same order.<br> **Verify.** Which native treatments are available on externally processed transactions. |
| <a id="score-nuvei"></a>[Nuvei](#tech-nuvei) Optimize and Smart Retry | 5 / 15 | 3.00 | A.T · D3<br>A.K · D3<br>R.I · D3<br>C.P · D3<br>C.N · D3 | **Focused execution**<br>Optimize applies authorization and credential treatment, short-window recovery and bank or local-scheme choice. The public family describes in-path decisions, with limited disclosure on which models refresh and when. [Optimize](https://www.nuvei.com/solutions/authorization-optimization) · [Adaptive routing and retry](https://www.nuvei.com/posts/how-to-adopt-payment-innovation-and-emerging-technologies) · [Credential and operational levers](https://www.nuvei.com/posts/meet-tim-cooper-nuvei-product-manager-for-payment-optimization) | Separate market access and new local acquiring from the optimization value of changing the route or treatment.<br> **Verify.** Which parts of the workflow are model-driven, rule-based or managed by specialists. |
| <a id="score-spreedly"></a>[Spreedly](#tech-spreedly) Ask Spreedly and AI Analytics | 4 / 15 | 1.33 | A.T · D2<br>A.K · D1<br>C.P · D1<br>O.M · D1 | **Focused decision support**<br>Ask Spreedly provides deeper research and recommendations on payment outcomes, vault metrics and gateway performance, with anomaly investigation. Current Composer rules and Recover are retained in the profile but do not earn an AI execution score. [AI Analytics and supported models](https://developer.spreedly.com/docs/ai-analytics) · [Current Composer](https://developer.spreedly.com/docs/routing-rules-1) · [External assessment status](https://www.spreedly.com/lp/payments-intelligence) | Test transaction and vault answers, then verify the specific routing SKU before assigning execution value.<br> **Verify.** Access to external data and whether legacy Smart Routing is an eligible live feature. |
| <a id="score-paypal"></a>[PayPal / Braintree](#tech-paypal) Payment Optimization and Fraud Protection | 3 / 15 | 3.00 | R.I · D3<br>C.P · D3<br>F.R · D3 | **Focused execution**<br>Payment Optimization predicts the primary and retry processing paths. Braintree’s Fraud Protection applies an ML-powered risk score. Vaulting and routing connectivity are adjacent foundations rather than additional AI levers by themselves. [Payment Optimization](https://www.paypal.com/us/business/payment-processing/auth-rate-optimization) · [Fraud Protection](https://developer.paypal.com/braintree/articles/guides/fraud-tools/premium/fraud-protection/) · [Orchestration connectors](https://developer.paypal.com/braintree/docs/guides/orchestration/overview/) | Validate the PayPal-native decision and connector coverage before attributing value across the Braintree estate.<br> **Verify.** Which external legs get the same decision and which changes depend on partner FlexFactor. |
| <a id="score-worldpay"></a>[Worldpay](#tech-worldpay) Revenue Boost and Dynamic Routing | 3 / 15 | 3.00 | A.K · D3<br>R.I · D3<br>C.N · D3 | **Focused execution**<br>Revenue Boost selects a credential and retries eligible declined transactions. Separate Dynamic Routing uses AI to choose an eligible debit network. These represent in-path execution with limited public detail about iterative model changes. [Revenue Boost](https://www.worldpay.com/en/products/revenue-boost) · [Dynamic Routing](https://www.worldpay.com/en/products/dynamic-routing) · [AI debit routing](https://worldpay.com/en-GB/innovation-focus/smarter-payments-stronger-growth) | Test the combination as an incumbent upgrade and separate the retry contribution from network-fee savings.<br> **Verify.** Control exposure, decision traces and debit eligibility. |
| <a id="score-gr4vy"></a>[Gr4vy](#tech-gr4vy) Grace | 3 / 15 | 2.00 | A.T · D2<br>R.I · D2<br>C.P · D2 | **Focused decision support**<br>Grace diagnoses authorization outcomes, compares retry performance and advises on routing across connected PSPs. A merchant applies configuration changes through the separate flows product. [Grace scope and authority](https://gr4vy.com/intelligence/grace/) · [Routing execution](https://gr4vy.com/optimize/routing/) | Benchmark Grace as a payments analyst for merchants seeking control of execution.<br> **Verify.** Which data and calculations are visible under the merchant’s permissions. |
| <a id="score-bridger"></a>[BridgerPay](#tech-bridger) Bridger AI and Bridger Retry | 2 / 15 | 3.00 | R.I · D3<br>C.P · D3 | **Focused execution**<br>BridgerPay documents AI selection in Router and Retry. The Bridger AI assistant is advertised for early access. The score credits the released routing and retry workflows and excludes early-access or coming-soon specialists. [AI product and specialists](https://bridgerpay.com/bridger-ai) · [ML router and retry](https://bridgerpay.com/newsroom/algorithms-that-pay) · [Bridger Retry](https://bridgerpay.com/Retry) | Replay a soft decline across eligible providers and measure incremental settled recovery against your current cascade.<br> **Verify.** How the analytics models feed the runtime, agent availability and whether a sustained learning loop is exposed. |
| <a id="score-mastercard"></a>[Mastercard](#tech-mastercard) Payment Optimization Platform | 2 / 15 | 2.50 | A.T · D3<br>R.S · D2 | **Focused execution**<br>Adaptive Authorization can enrich eligible network requests. Payment Alerts identifies when a merchant should retry a declined renewal, while the merchant or its integration executes it. Count integrated authorization enhancement once. [Platform boundaries](https://www.mastercard.com/us/en/business/payments/merchant-cloud/payment-optimization.html) · [Recovery model and merchant action](https://www.mastercard.com/us/en/news-and-trends/stories/2026/payment-optimization.html) | Evaluate the signal as a complement to the existing renewal policy, on eligible Mastercard rails.<br> **Verify.** Signal delivery, credential and decline eligibility, and the executing party. |
| <a id="score-juspay"></a>[Juspay Hyperswitch](#tech-juspay) Auth-Rate Routing and Revenue Recovery | 1 / 15 | 4.00 | C.P · D4 | **Focused execution**<br>The auth-rate bandit adapts processor rankings from recent outcomes and allocates a controlled share to exploration. Public retry configuration and debit-routing capabilities are distinct. They do not earn an AI lever without an identifiable predictive decision in the released capability. [Bandit implementation](https://github.com/juspay/hyperswitch-docs/blob/main/integration-guide/workflows/intelligent-routing/auth-rate-based-routing.md) · [Revenue Recovery](https://hyperswitch.io/revenue-recovery) | Evaluate it for learning-based PSP routing when there are interchangeable routes and enough eligible volume.<br> **Verify.** Recovery model and connector availability by cloud or self-hosted deployment. |

<a id="implementation"></a>
## Implementation boundaries

Checkout.com occupies one row with two execution surfaces. The scope covers payment platforms and the documented AI or ML capabilities sold within them. Vendor case results retain the original denominator and scope where disclosed.

| Platform | Analysis and signals | Action | Where it runs | Controls and evidence |
| --- | --- | --- | --- | --- |
| [DEUNA](#tech-deuna) | External data + conversational research | Processor, issuer message, retry, conditional cost | Data-only, batch or DEUNA runtime | Shadow, controlled variants, fail-open |
| [Primer](#tech-primer) | Primer-native assistant | Network token vs PAN live. Processor selection announced | Primer workflows and compatible credential paths | Traffic split to measure changes |
| [IXOPAY](#tech-ixo) | Standalone normalized data + IXO AI | Rules via meta-connector | Standalone intelligence or IXOPAY routing | Visual/JSON rules and failover |
| [Payrails](#tech-payrails) | Ask Payrails, anomaly and fee intelligence | PSP and next untried PSP | Payrails Workflow Studio | Calibrated, merchant-trained scores and attempt limits |
| [Yuno](#tech-yuno) | Concierge and real-time monitors | Performance-informed PSP choice, cascades | Yuno router. NOVA outreach | BIN history, PSP availability, configured rules |
| [Checkout.com](#tech-checkout) | Telescope and internal IA experiments | Joint PSP/credential in ProcessOut. IA message, 3DS, scheme and retry | ProcessOut across PSPs. IA on Checkout.com traffic | Configurable fallback and IA holdout |
| [Juspay Hyperswitch](#tech-juspay) | Operational telemetry and cost observability | Auth-rate bandit, separate renewal recovery | Cloud or applicable self-hosted deployment | Exploration share, thresholds, traffic split |
| [BridgerPay](#tech-bridger) | Bridger AI specialists | Alternate-PSP retries | Bridger orchestration | Retry behavior verified. Model controls sparse |
| [Gr4vy](#tech-gr4vy) | Grace, analyst and recommendations | Configured payment flows and fallback | Across Gr4vy-connected PSPs | Merchant applies Grace recommendations |
| [Spreedly](#tech-spreedly) | Ask Spreedly transaction and vault models | Composer rules and Recover | Spreedly-connected gateways | Conditional splits, defaults and recovery limits |
| [Stripe](#tech-stripe) | Analytics and optimization reporting | Message, tokens, retry, debit route, attempt suppression | Stripe processing. External orchestration in preview | Merchant 50/50 test with feature-specific caveats |
| [Adyen](#tech-adyen) | Uplift recommendations and reporting | Risk, 3DS, message, eligible route and retries | Eligible live Adyen integration | Ghost/challenger/principal and merchant experiments |
| [Worldpay](#tech-worldpay) | Managed processing optimization | Token/PAN, updates, retry, eligible debit route | Worldpay processing | Revenue Boost indicator. Limited public control detail |
| [PayPal / Braintree](#tech-paypal) | Native optimization and reporting | Primary/retry routing, credential, partner recovery | PayPal Enterprise or supported Braintree connectors | Connector and feature eligibility |
| [Nuvei](#tech-nuvei) | Managed expertise and optimization | Local route, authentication, credential, retry | Nuvei and applicable routes | Controls vary by module. Model internals sparse |
| [Mastercard Merchant Cloud](#tech-mastercard) | Network intelligence | Enrich message or signal retry | Network overlay on eligible flows | Verify who executes the retry alert |

<a id="competitors"></a>
## Technical profiles for the 16 providers

Each profile describes the decision mechanism, the permissions and integrations it needs, and the limits of the available evidence. The linked commercial comparison covers buying cases and substitutes.

<a id="tech-deuna"></a>
### DEUNA

Athia · Acceptance and Cost Optimization Agents

External data, batch guidance, or in-path execution

**Model and decision** 

The analysis plane accepts processor reports, warehouse sources, files and APIs. Governed workflows can collect evidence, invoke specialists and pause for approval. In the live payment plane, the Acceptance Agent uses available issuer and BIN, amount and currency, time, prior customer behavior and comparable outcomes to choose amongst permitted processors, message configurations and retry behaviors. DEUNA also documents a cost agent, conditional on available fee data and account scope.

**Deployment and controls** 

Three deployable shapes matter. Data-only returns intelligence or approved outputs to the merchant. Recurring batch scores scheduled charges and requires an outcome feed to learn when the merchant executes. Real-time actions normally run inside DEUNA Orchestration. On timeout the runtime uses the configured rules. DEUNA documents time-aware validation, calibration and cohort error, versioned artifacts, readiness, shadow and controlled variants before promotion. The estimator family, required samples and numeric latencies are undisclosed publicly.

**Evidence and limits** 

Flybondi is a named infrastructure and routing reference. The public case covers a broader deployment. Request a cohort-level trial that isolates the AI-assisted intervention from connector changes, PSP additions and the merchant’s incumbent optimization.

[Implementation](https://docs.deuna.com/products/payments-intelligence/) · [Acceptance Agent](https://docs.deuna.com/docs/athia-acceptance-agent/) · [Training and testing](https://docs.deuna.com/docs/athia-model-training-testing/) · [Workflows](https://docs.deuna.com/docs/athia-agentic-workflows/) · [Cost agent](https://docs.deuna.com/products/agents/cost-optimization/) · [Flybondi](https://www.deuna.com/success-cases/how-flybondi-scaled-its-vision-with-intelligent-payments-infrastructure)

[DEUNA governed workflows](https://docs.deuna.com/docs/athia-agentic-workflows/)

[Return to provider comparison](#deuna)

<a id="tech-primer"></a>
### Primer

Companion · Autopilot

Embedded analyst and live credential selection

**Model and decision** 

Companion queries Primer data and context, including payments, disputes and PSP costs. It investigates anomalies and schedules analysis. Autopilot is a separate in-flow ML system. Its released credential decision weighs issuer, processor, geography and amount to choose network token or PAN for the first attempt. Token-to-PAN fallback can rescue some attempts and may incur another PSP fee.

**Deployment and controls** 

Autopilot uses historical and subsequent outcomes. Primer’s November update says it is applying the same approach to processor selection, with objectives and commercial guardrails. Confirm current coverage and merchant eligibility for that decision. Companion-authored workflow changes are described as work in progress. Workflows offer controlled traffic splits, and standalone vault or raw-card integration can support a phased rollout.

**Evidence and limits** 

Primer reports up to three percentage points of authorization improvement for its token-versus-PAN use case in some merchant traffic profiles. Airalo is a named example of Companion investigation and controlled Workflows testing. Dabble is a broader orchestration story. These support different outcomes.

[November release](https://primer.io/blog/building-the-next-chapter-of-primer) · [Credential ML release](https://primer.io/what-we-released-2026/q3) · [Token integration](https://primer.io/docs/payment-services/network-tokenization) · [Airalo](https://www.primer.io/case-studies/airalo) · [Dabble](https://primer.io/case-studies/dabble-picks-a-winner-by-partnering-with-primer)

[Return to provider comparison](#primer)

<a id="tech-ixo"></a>
### IXOPAY

Payments Intelligence · IXO AI

Standalone data and an independently configured router

**Model and decision** 

PSP reporting APIs, webhooks and files feed a normalized transaction and financial data model. The platform connects monitoring, fee allocation, reconciliation and data export. IXO AI uses the normalized data for questions, root-cause investigation and scheduled recommendations. October release notes renamed IXONav to IXO AI and document creating monitoring alerts from chat. Those alerts automate monitoring. Payment configuration changes remain with the merchant and its router on the documented workflow. Look at the unified report schema for what counts as an attempt, fee or payout.

**Deployment and controls** 

Payments Intelligence can be bought without moving traffic. IXO One packages it alongside orchestration and tokenization. In orchestration, a meta-connector dispatches payments based on merchant-defined attributes such as currency, country, card or risk. Visual or JSON-authored rules also control failover and load balancing. Public docs establish separate analytics and rules-based execution. They leave model-driven per-attempt routing by IXO AI unverified.

**Evidence and limits** 

IXOPAY publishes a customer testimonial about cross-PSP cost visibility. Its technical docs expose ingestion monitoring, normalized reports and allocated fees, which you can validate with a sample reconciliation. Public materials reviewed give little controlled evidence for IXO AI authorization uplift.

[Intelligence guide](https://documentation.ixopay.com/modules/docs/payments-intelligence/platform/payments) · [Unified report schemas](https://documentation.ixopay.com/modules/docs/payments-intelligence/data-pipelines/unified-reports) · [Routing guide](https://documentation.ixopay.com/docs/guides/features/smart-transaction-routing) · [IXO AI](https://www.ixopay.com/platform/intelligence-payment-optimization/ixo-ai) · [October rename and alert controls](https://documentation.ixopay.com/releases/pi-2026-10) · [IXO One launch](https://www.ixopay.com/news/ixopay-announces-ixo-one-a-modular-payments-platform-built-for-an-era-of-fluid-commerce) · [Standalone offering](https://www.ixopay.com/platform/payments-intelligence)

[Return to provider comparison](#ixo)

<a id="tech-payrails"></a>
### Payrails

Ask Payrails · Autopilot

Merchant-trained approval scoring with a live cascade

**Model and decision** 

Each merchant’s model predicts approval probability for each eligible PSP using transaction, instrument, customer, history and timing signals. The vendor publishes per-provider calibration so scores are comparable. Its earlier production experiment describes LightGBM gradient-boosted trees, confidence floors for recommended changes and weekly retraining. That experiment documents the earlier workflow, while the November Autopilot docs describe the live node.

**Deployment and controls** 

Autopilot sits inside Workflow Studio. The merchant selects PSPs, attempt limits and hard-decline policy. Each retry chooses the best remaining candidate rather than retrying the same PSP. The system records scores and historical support. November materials identify approval as the live objective and cost-aware Autopilot routing as in development. The broader platform can still express cost controls in Workflows.

**Evidence and limits** 

The published experiment used approximately 12 million historical payments, six providers and more than five months of history. It reports a +0.8% total approval uplift as published for one unnamed merchant, using a production-policy control. Payrails says it first randomizes a slice when historical routing is deterministic. Its named inDrive +11% case combined platform changes and does not isolate the live Autopilot node.

[Autopilot runtime docs](https://docs.payrails.com/docs/orchestration/autopilot) · [LightGBM and controlled trial](https://www.payrails.com/blog/how-we-use-machine-learning-to-lift-authorization-rates-payrails) · [November release](https://www.payrails.com/blog/payments-on-autopilot) · [AI platform](https://www.payrails.com/ai) · [inDrive](https://www.payrails.com/customers/indrive)

[Payrails training and route eligibility](https://www.payrails.com/blog/payments-on-autopilot)

[Return to provider comparison](#payrails)

<a id="tech-yuno"></a>
### Yuno

Payments Concierge · Smart Routing · NOVA

Cross-PSP routing and customer-assisted recovery

**Model and decision** 

Smart Routing compares issuer BIN approval history, PSP availability, fees and merchant rules, then selects an eligible route and can cascade to a fallback. The public docs establish inputs and actions. The model family, training mix, scoring calibration and exploration policy are undisclosed. Concierge provides anomaly monitoring, natural-language analysis and targeted recommendations.

**Deployment and controls** 

NOVA is a separate recovery intervention. It detects failure or abandonment and reaches users by voice or WhatsApp, helping them complete a payment. That changes the customer journey and should be evaluated separately from a silent acquiring retry. For market coverage, check the PSP, payment method, entity, currency and transaction type together.

**Evidence and limits** 

Yuno cites around 90% absolute approval at inDrive and describes comparing PSP costs and acceptance. The separate Payrails inDrive story has different scope and reports uplift. Neither published case establishes a head-to-head for the same traffic.

[Routing inputs](https://www.y.uno/en/product-updates/introducing-smart-routing) · [Concierge](https://y.uno/en/payments-concierge) · [NOVA](https://y.uno/en/product/nova) · [inDrive](https://y.uno/en/success-stories/indrive)

[Return to provider comparison](#yuno)

<a id="tech-checkout"></a>
### Checkout.com

Intelligent Acceptance · ProcessOut Smart Routing and Telescope

One company with two execution surfaces

**Model and decision** 

Intelligent Acceptance runs on Checkout.com processing. Its optimization families include authentication, authorization-message formatting, scheme routing, retries and credential choice. It can adapt ISO 8583 messaging for issuer preferences. Checkout.com describes an internal agent layer that helps its payments specialists generate and monitor experiments, with successful changes promoted after controlled evidence.

**Deployment and controls** 

ProcessOut sits above supported PSPs. It uses historical outcomes to predict gateway authorization or authentication, then chooses inside a merchant-defined gateway set. Rules support up to two fallback PSPs and retriable-code filters. Network Token Optimization chooses DPAN or FPAN per gateway and transaction and can combine that with acquirer selection. Telescoped monitoring and alerting provide cross-PSP visibility. Public docs establish each product’s controls. Confirm combined integration, commercial terms, and which other-PSP legs receive any Checkout.com-native IA treatment.

**Evidence and limits** 

Checkout.com documents an untouched control fraction and an export for optimized-and-authorized transactions, while explaining that the latter does not identify individual counterfactual saves. Paddle reported a 2% acceptance uplift on Checkout.com traffic in a vendor case also involving issuer outreach. Curve’s 96% approval and seven-basis-point cost reduction are broader program outcomes.

[IA engineering](https://www.checkout.com/blog/smart-ai-payment-optimization) · [IA holdout](https://support.checkout.com/hc/en-us/articles/18675947298066-Acceptance-performance-uplift-calculation-with-Intelligent-Acceptance-IA) · [IA event attribution](https://support.checkout.com/hc/en-us/articles/18676107177746-Extract-Intelligent-Acceptance-IA-saved-transactions) · [ProcessOut architecture](https://docs.processout.com/docs/getting-started) · [ProcessOut routing and token controls](https://docs.processout.com/docs/defining-custom-routing-rules-1) · [Paddle](https://www.checkout.com/case-studies/how-paddle-increased-acceptance) · [Curve](https://www.checkout.com/case-studies/curve-optimizes-fees-to-save-millions)

[Intelligent Acceptance billing basis](https://support.checkout.com/hc/en-us/articles/18675819340178-Understand-Intelligence-Acceptance-IA-charges)

[Return to provider comparison](#checkout)

<a id="tech-juspay"></a>
### Juspay Hyperswitch

Auth-Rate Routing · Revenue Recovery

A documented exploration policy and open-source option

**Model and decision** 

Auth-Rate Routing is described as a non-stationary multi-armed bandit with delayed feedback. It ranks eligible PSPs from a sliding window across payment type, amount, currency, country, network and authentication. Most traffic goes to the current leader, while a smaller portion explores alternatives to keep estimates fresh. Downtime can deprioritize a route.

**Deployment and controls** 

The merchant can configure traffic share, exploration, window sizing, elimination threshold and fallback. Open-source availability provides an architectural option, but confirm which model services, connector features and support are included in the chosen cloud or self-hosted deployment. Revenue Recovery is a separate retry capability for renewal payments.

**Evidence and limits** 

Convesio kept its VGS tokenization and existing Adyen and NMI connections while adding server-to-server Hyperswitch orchestration. The named story demonstrates volume-based router deployment and vault preservation. It does not isolate bandit uplift.

[Auth-rate algorithm and controls](https://github.com/juspay/hyperswitch-docs/blob/main/integration-guide/workflows/intelligent-routing/auth-rate-based-routing.md) · [Revenue Recovery](https://hyperswitch.io/revenue-recovery) · [Convesio architecture](https://hyperswitch.io/case-studies/zero-disruption-upgrade-how-convesio-unlocked-smart-routing-with-juspay-hyperswitch) · [Deployment options](https://docs.hyperswitch.io/)

[Hyperswitch recovery engine](https://hyperswitch.io/revenue-recovery) · [Hyperswitch routing and recovery ownership](https://juspay.io/blog/what-is-juspay-hyperswitch-open-source-payment-orchestration)

[Return to provider comparison](#juspay)

<a id="tech-bridger"></a>
### BridgerPay

Bridger AI · Bridger Retry

Cross-PSP recovery within an orchestration platform

**Model and decision** 

BridgerPay describes a proprietary Payments LM trained on payments, failure, risk and related signals. It presents AI specialists for analytics and optimization. Bridger Retry can reattempt eligible failures through alternative PSPs. These are concrete product surfaces, with limited public detail on which AI outputs the retry runtime consumes.

**Deployment and controls** 

The company describes adaptive retry logic using decline and transaction context and an API/dashboard for its agents. The estimator architecture, alternate-route exploration, retraining mechanism and control design remain undisclosed. Ask for an attempt trace and matched processor feature support.

**Evidence and limits** 

Waves Audio is a named SaaS reference for alternative-PSP retries. BridgerPay reports more than $3 million rescued. Verify the measurement window, settled amounts and what an existing retry policy would already have recovered.

[Bridger AI](https://bridgerpay.com/bridger-ai) · [Bridger Retry](https://bridgerpay.com/retry) · [Waves Audio](https://bridgerpay.com/stories/waves-audio-bridgerpay-powering-payments)

[Return to provider comparison](#bridger)

<a id="tech-gr4vy"></a>
### Gr4vy

Grace · Routing

An embedded analyst with merchant-run configuration

**Model and decision** 

Grace analyzes connected PSP transactions using established payment calculations and existing permissions. It can compare authorization and retry performance, isolate trends by country or scheme and explain individual failures. Gr4vy says merchant data is not used to train its AI models.

**Deployment and controls** 

The assistant is advisory. Gr4vy’s separate router uses merchant-defined flows, geography, card and co-badge BIN logic, fallback and dynamic retry parameters. This makes for a good analyst-plus-rules comparison. Ask for proof before treating the routing logic as a merchant-trained predictive model.

**Evidence and limits** 

The November 17 Grace launch describes feedback from its pilot. Gr4vy’s published broader orchestration cases demonstrate payment operations outcomes. Public evidence reviewed did not isolate Grace-driven authorization gains.

[Grace product](https://gr4vy.com/intelligence/grace/) · [Launch and data policy](https://gr4vy.com/posts/gr4vy-launches-grace-making-payment-intelligence-accessible-through-conversational-ai/amp/) · [Router and retries](https://gr4vy.com/optimize/routing/) · [Customer cases](https://gr4vy.com/case-studies/)

[Return to provider comparison](#gr4vy)

<a id="tech-spreedly"></a>
### Spreedly

Ask Spreedly · Composer / Optimize

Two analytical data models and explicit routing controls

**Model and decision** 

The AI assistant selects the transaction or vault data model for plain-language queries. The docs define eligible authorization and purchase transaction types. It offers rapid visualization and a deeper research mode, anomaly highlights and token comparisons. An external payments intelligence assessment is separately advertised on a waitlist.

**Deployment and controls** 

Composer applies ordered rules with a default path, conditional or percentage splits, and optional BIN enrichment from Advanced Vault. Recover can retry selected soft declines or outages on up to two failover gateways. Spreedly has described statistical Smart Routing in other materials. Confirm which policy is available on the current contract and connector set.

**Evidence and limits** 

A historical digital-goods analysis used 6.7 million transactions and compared actual outcomes to modeled gateway selection. It is a retrospective best-case scenario, rather than a live randomized result. Use current Composer controls for reproducibility.

[AI analytics schemas](https://developer.spreedly.com/docs/ai-analytics) · [Composer routing and Recover](https://developer.spreedly.com/docs/routing-rules-1) · [Historical Smart Routing analysis](https://www.spreedly.com/blog/we-got-the-digital-goods-smart-routing-case-study) · [External assessment](https://www.spreedly.com/lp/payments-intelligence)

[Return to provider comparison](#spreedly)

<a id="tech-stripe"></a>
### Stripe

Payments Intelligence Suite · Authorization Boost · Smart Retries

Processor-native authorization and a separate renewal policy

**Model and decision** 

Stripe’s Payments Foundation Model uses self-supervised learning to create representations from large-scale payment data. Stripe also describes specialized decision models. Adaptive Acceptance changes issuer-facing message formatting before authorization or after a decline. Eligible actions include selective real-time retries, US PINless debit retry, credential updates, and suppression of attempts likely to fail or incur penalties. Token, PAN and updater outcomes are distinct levers.

**Deployment and controls** 

Stripe documents a randomized 50/50 Authorization Boost test against the merchant’s existing configuration, with different measurement for Card Account Updater. Billing Smart Retries selects timing for overdue invoices. Merchant-managed Smart Retries Signal is private preview and sends a webhook when a retry is predicted to help. Separate Stripe Orchestration is also documented as private preview, with processor-specific capability limits. Verify optimization feature coverage on externally routed legs.

**Evidence and limits** 

Stripe’s Twilio case reports a 2% revenue increase associated with Card Account Updater, alongside other optimization results. For a deal, an account-level randomized test on Stripe traffic is stronger evidence than a portfolio average or an ‘optimized and approved’ event count.

[Adaptive Acceptance and cost definitions](https://docs.stripe.com/payments/analytics/optimization) · [A/B testing details](https://docs.stripe.com/payments/analytics/optimization/a-b-testing) · [Foundation model](https://stripe.com/payments/ai) · [Smart Retries Signal](https://docs.stripe.com/billing/revenue-recovery/smart-retries-signal) · [Orchestration support](https://docs.stripe.com/payments/orchestration/feature-support) · [Twilio](https://stripe.com/customers/twilio)

[Stripe Adaptive Acceptance engineering](https://stripe.com/blog/ai-enhancements-to-adaptive-acceptance)

[Return to provider comparison](#stripe)

<a id="tech-adyen"></a>
### Adyen

Uplift · Optimize · Auto Rescue

Integrated models across the Adyen funnel

**Model and decision** 

Uplift combines Protect, Tokenize, Authenticate, Optimize and Personalize. Adyen describes an entity graph, Spark and Flink feature computation, and the Alfred inference service. Models can influence fraud, authentication and exemption, payment method order, eligible scheme or acquiring routes, message fields such as CVC and AVS, and selected retries. Auto Rescue is a separate time-based recurring retry workflow.

**Deployment and controls** 

Adyen’s internal deployment uses ghost, challenger and principal stages, with a shared control that keeps basic payments protections and treatments active. Merchant-facing live experiments cover supported recommendations, checkout and risk settings. Routing requires at least two eligible routes. On eligible US debit configurations, the merchant can favor cost, conversion or a balance. The optimization runs within the Adyen environment.

**Evidence and limits** 

Nord Security is a named subscription reference for experimentation and multiple modules. Adyen’s vendor-reported funnel results can combine risk changes and other interventions. Scope any comparison to the selected module, eligible volume and live baseline.

[Architecture and experiments](https://www.adyen.com/knowledge-hub/the-ai-behind-uplift) · [Enablement and required integration](https://docs.adyen.com/partners/uplift-enablement) · [Merchant experiments](https://docs.adyen.com/uplift/uplift-experiments) · [Auto Rescue](https://docs.adyen.com/online-payments/auto-rescue/cards/) · [Nord Security](https://www.adyen.com/en_GB/knowledge-hub/nord-security-optimize-payments-ai)

[Return to provider comparison](#adyen)

<a id="tech-worldpay"></a>
### Worldpay

Revenue Boost · Dynamic Routing

Managed CNP optimization and eligible debit routing

**Model and decision** 

Revenue Boost evaluates an incoming card-not-present payment, draws on Worldpay transaction data, and can choose a network token, use the original card number, update credentials or retry immediately. Dynamic Routing separately responds to eligible debit network conditions, issuer behavior and risk. Buyers should evaluate scheme-level routing and cross-PSP orchestration as distinct surfaces.

**Deployment and controls** 

Worldpay manages execution through its processing flow. The token API and payment API changelog provide concrete integration evidence for provisioning and the Revenue Boost indicator. Model architecture, per-route training, merchant-level controls and experimental assignment remain lightly disclosed in the materials reviewed.

**Evidence and limits** 

Worldpay’s launch gives one anonymous merchant’s $1.2 million annual network-token cost savings as an example. That is a credential outcome, with a different denominator from approval lift. Request the merchant’s own fee classification and incumbent holdout.

[Revenue Boost](https://www.worldpay.com/en/products/revenue-boost) · [Technical product brochure](https://assets.ctfassets.net/zhwqbd2ar3b8/1iVrPeUQkzyhtl2byx940Q/c9a7bd2b176da1cee51ba8dd4fa4dc40/Revenue_Boost_updated.pdf) · [Dynamic Routing](https://www.worldpay.com/en/products/dynamic-routing) · [API release notes](https://docs.worldpay.com/access/products/payments/changelog) · [Launch proof](https://www.worldpay.com/en/press-releases/worldpay-fis-launches-revenue-boost-maximizing-ecommerce)

[Return to provider comparison](#worldpay)

<a id="tech-paypal"></a>
### PayPal / Braintree

Payment Optimization · Payment Orchestration

Native optimization plus supported external acquiring

**Model and decision** 

PayPal describes ML routing for primary and retry paths, using customer behavior, payment history and processing performance. The native toolbox includes account updating, network tokens, fraud and 3DS. Braintree’s separate orchestration documentation lists external acquiring connectors and a partner, FlexFactor, for real-time false-decline recovery on eligible PayPal Enterprise payments.

**Deployment and controls** 

The orchestration flow requires auth, capture, void and refund to go through Braintree for synchronized operations. Connectors differ in wallets, tokens, 3DS and regional rails. Braintree can also accept certain externally provisioned network tokens. Validate feature parity per provider and who owns dispute handling when a retry routes through a partner.

**Evidence and limits** 

PayPal reports a 5% increase in approval rates for Naked Wines. The case also covers account updater, network tokenization, retries and broader platform migration. It does not isolate the ML routing effect.

[Payment Optimization](https://www.paypal.com/us/business/payment-processing/auth-rate-optimization) · [Orchestration and connector details](https://developer.paypal.com/braintree/docs/guides/orchestration/overview/) · [Bring Your Own Tokens](https://developer.paypal.com/braintree/docs/guides/network-tokens/getting-started/) · [Naked Wines](https://www.paypalobjects.com/marketing/brc/us/naked-wines-uses-paypal-braintree-increase-approvals/naked-wines-case-study.pdf)

[Return to provider comparison](#paypal)

<a id="tech-nuvei"></a>
### Nuvei

Optimize · Authorization Optimization · Smart Retry

Local acquiring, alternate routing and assisted optimization

**Model and decision** 

Nuvei describes authentication and exemptions, local scheme and bank routing, credential and data enrichment, and retries. Its payments specialists describe routing informed by issuer, authentication and card-brand patterns, with network-token-to-PAN fallback. Public evidence is stronger on workflow and feature behavior than on the ML model family or the training loop.

**Deployment and controls** 

Nuvei documents gateway error responses, configurable Payment Recovery rules and a separate Rebilling retry schedule. Those docs describe different surfaces. Ask which retry path the merchant would run, which PSPs are eligible, and whether issuer advice, fraud guardrails and retry fees are enforced consistently across those surfaces.

**Evidence and limits** 

Microsoft is a named reference for emerging-market expansion, local acquiring, issuer collaboration and observed authorization performance. The case does not give a model-isolated control-group lift.

[Authorization Optimization](https://www.nuvei.com/solutions/authorization-optimization) · [Transaction lifecycle](https://www.nuvei.com/posts/how-to-improve-payment-approval-rates-across-the-entire-transaction-lifecycle) · [Recovery controls](https://docs.nuvei.com/documentation/control-panel-docs/payment-page/payment-recovery/) · [Rebilling](https://docs.nuvei.com/documentation/features/subscription-rebilling/) · [Microsoft](https://www.nuvei.com/posts/expertise-meets-innovation-microsoft-scales-its-payment-strategy-with-nuvei)

[Return to provider comparison](#nuvei)

<a id="tech-mastercard"></a>
### Mastercard Merchant Cloud

Payment Optimization Platform · Adaptive Authorization · Payment Alerts

Network-level signals with different execution boundaries

**Model and decision** 

Adaptive Authorization uses network and transaction context to enhance eligible authorization requests before issuer decisioning. Payment Alerts detects favorable conditions from near-real-time credential activity and signals a retry for an eligible declined merchant-initiated payment. The merchant or its integration resubmits the payment. A network signal can therefore coexist with merchant-side orchestration and recovery.

**Deployment and controls** 

Merchant, acquirer and PSP connectivity depend on product and eligibility. Existing clearing and settlement can stay in place for supported paths. Verify the exact Mastercard credentials, decline classes, geographies, acquirer channels and exclusions, and whether a webhook or other delivery path fits the merchant’s scheduler.

**Evidence and limits** 

Mastercard’s November story names Adobe and quotes Matt Wegner on its use of retry signals. It establishes usage, without a controlled uplift figure. The MRC material on the earlier Authorization Optimizer is useful background on merchant advice codes and evaluation, with a different product scope.

[Payment Optimization Platform](https://www.mastercard.com/us/en/business/payments/merchant-cloud/payment-optimization.html) · [Payment Alerts and Adobe](https://www.mastercard.com/us/en/news-and-trends/stories/2026/payment-optimization.html) · [Gateway integration](https://www.mastercard.com/us/en/business/payments/merchant-cloud/payment-gateway.html) · [MRC evidence background](https://merchantriskcouncil.org/-/media/Project/MRC/MRC/Advocacy/Documents/PDFs/Mastercard-Authorization-Optimizer---Case-Study.pdf)

[Mastercard Payment Alerts](https://www.mastercard.com/us/en/business/payments/merchant-cloud/payment-optimization.html)

[Return to provider comparison](#mastercard)

<a id="guidance"></a>
## Measuring what changed

Two products that improve the same metric can reach it through different decisions. A credible comparison specifies which transaction could change, what was already running and when the final outcome can be observed.

### Why renewal recovery needs a common deadline

**Objective.** Recover more soft-declined renewals by the end of the existing dunning window. Set D2 as sufficient for a retry timing signal if the merchant controls scheduling. Require D3 for a vendor that will submit retries. Require D4 if adaptive timing and feedback are part of the purchase.

**Comparator.** Start with the incumbent Billing or Auto Rescue policy and any existing network alerts. Evaluate a data-only recommendation, a network alert or an in-path retry policy on their respective integration terms. Assign recurring exposure at the customer level where necessary. Compare net paid renewals over the same window and hold dunning and fraud rules steady unless one is the treatment.

### Design a pilot the buyer can audit

- **Define eligibility.** Start with one country, entity, currency, payment type and cohort. Name the current PSP, rules, credential flows, 3DS, retry signals and deadlines. Require at least two genuinely substitutable routes for routing tests. For a single PSP, specify the treatment that changes.

- **Join attempts to outcomes.** Link the order or invoice to each attempt, with timestamp, PSP and MID, issuer BIN bucket, country, amount, currency, scheme, credential type, initial or renewal flag, 3DS outcome, advice code, policy, authorization, capture, settlement, refund, dispute and fee. Use governed, appropriately redacted identifiers.

- **Keep an order or renewal in one arm.** Randomize at the order or renewal level. For repeated customer exposure, consider customer-level assignment and clustered inference. Stratify relevant markets or issuers when samples permit. Keep existing incumbent treatments active in control.

- **Promote gradually.** Replay to validate data, shadow to verify policy and latency, then introduce a live randomized holdout. Predeclare minimum detectable effect, duration, fraud maturity and stop criteria. Track p95/p99 added latency, fallback and duplicate authorizations. Preserve an off switch and policy version for every attempt.

- **Track business outcomes.** Report first-pass approvals per first attempt, paid or settled orders per eligible order, total attempts, renewals recovered within the agreed period, chargebacks, refunds and processing cost per settled order. Attempts saved or retries approved can include orders that would have recovered anyway.

- **Calculate incremental contribution.** Multiply additional settled orders by pre-payments contribution per order. Subtract incremental acquiring, network, retry, fraud/refund, vendor and operational costs using nonoverlapping categories. Report confidence intervals and material cohort differences.

[Stripe randomized test design](https://docs.stripe.com/payments/analytics/optimization/a-b-testing) · [Adyen live experiments](https://docs.adyen.com/uplift/uplift-experiments) · [DEUNA cost guardrails](https://docs.deuna.com/products/agents/cost-optimization/) · [Checkout.com control group](https://support.checkout.com/hc/en-us/articles/18675947298066-Acceptance-performance-uplift-calculation-with-Intelligent-Acceptance-IA)

### Ask every finalist to show the same transaction

Replay one eligible order from request to settlement. Ask to see candidate routes, scores and confidence, decision-time data, hard constraints and reason codes, chosen treatment, timeout behavior, outcome ingestion, policy version and costs per attempt. Include exportability and provider support for network tokens, 3DS, MIT, voids, captures, refunds and disputes. Require the exact version or enablement status for every action in the proposal.

<a id="data-fields"></a>
## Joining decisions to outcomes

The order or invoice is the unit of assignment. Attempts, interventions and fees each have their own records. Aggregating each to the order first prevents a multi-attempt order from multiplying settled revenue in the analysis.

| Record | Fields that matter | What it establishes |
| --- | --- | --- |
| Eligible order or invoice | Order ID, eligibility timestamp, arm, amount, currency, renewal deadline, market and entity. | The denominator and observation window, including orders that never received treatment. |
| Decision and attempt | Order ID, attempt ID, available routes, chosen route, credential type, policy version, reason, timestamp, fallback and treatment owner. | Which alternatives were feasible, which layer acted and whether a second attempt belonged to the same order. |
| Financial outcome | Capture and settlement references, settled amount, refund or dispute loss, fees, billing unit and maturity date. | Net contribution by randomized arm, including costs incurred on attempts that failed. |
| Operational incident | Incident ID, verified cause, analyst time, handoffs, approval timestamp, rollback criterion and experiment ID. | Time released and time to action. Follow-on payment lift belongs to the linked experiment. |

For equally sized arms, incremental settled orders are the difference in settled counts. With unequal arm sizes, compare settlement rates and apply the difference to a stated eligible population. Two layers can both act on one order. Random assignment estimates the effect of the combined policy. Event logs explain which actions occurred. Assigning each layer full credit would count the same order twice.

<a id="sources"></a>
## Sources and evidence limits

Each vendor profile links implementation docs, engineering write-ups, product materials and customer evidence where available. Public disclosure varies on model architecture, training data, sample sizes, retraining, market coverage and latency. The comparisons reflect supported mechanisms and merchant fit. They provide no measured ranking of vendor lift across a common population.

Named customer usage, retrospective simulation, bundled platform results and live controlled lift each support different claims. The assessment uses publicly accessible materials. Merchant-specific data, supported volume, contracts and production coverage belong in diligence.

- [DEUNA](#tech-deuna) · [Implementation](https://docs.deuna.com/products/payments-intelligence/) · [Acceptance Agent](https://docs.deuna.com/docs/athia-acceptance-agent/) · [Training and testing](https://docs.deuna.com/docs/athia-model-training-testing/) · [Workflows](https://docs.deuna.com/docs/athia-agentic-workflows/) · [Cost agent](https://docs.deuna.com/products/agents/cost-optimization/) · [Flybondi](https://www.deuna.com/success-cases/how-flybondi-scaled-its-vision-with-intelligent-payments-infrastructure)

- [Primer](#tech-primer) · [November release](https://primer.io/blog/building-the-next-chapter-of-primer) · [Credential ML release](https://primer.io/what-we-released-2026/q3) · [Token integration](https://primer.io/docs/payment-services/network-tokenization) · [Airalo](https://www.primer.io/case-studies/airalo) · [Dabble](https://primer.io/case-studies/dabble-picks-a-winner-by-partnering-with-primer)

- [IXOPAY](#tech-ixo) · [Intelligence guide](https://documentation.ixopay.com/modules/docs/payments-intelligence/platform/payments) · [Unified report schemas](https://documentation.ixopay.com/modules/docs/payments-intelligence/data-pipelines/unified-reports) · [Routing guide](https://documentation.ixopay.com/docs/guides/features/smart-transaction-routing) · [IXO AI](https://www.ixopay.com/platform/intelligence-payment-optimization/ixo-ai) · [October rename and alert controls](https://documentation.ixopay.com/releases/pi-2026-10) · [IXO One launch](https://www.ixopay.com/news/ixopay-announces-ixo-one-a-modular-payments-platform-built-for-an-era-of-fluid-commerce) · [Standalone offering](https://www.ixopay.com/platform/payments-intelligence)

- [Payrails](#tech-payrails) · [Autopilot runtime docs](https://docs.payrails.com/docs/orchestration/autopilot) · [LightGBM and controlled trial](https://www.payrails.com/blog/how-we-use-machine-learning-to-lift-authorization-rates-payrails) · [November release](https://www.payrails.com/blog/payments-on-autopilot) · [AI platform](https://www.payrails.com/ai) · [inDrive](https://www.payrails.com/customers/indrive)

- [Yuno](#tech-yuno) · [Routing inputs](https://www.y.uno/en/product-updates/introducing-smart-routing) · [Concierge](https://y.uno/en/payments-concierge) · [NOVA](https://y.uno/en/product/nova) · [inDrive](https://y.uno/en/success-stories/indrive)

- [Checkout.com](#tech-checkout) · [IA engineering](https://www.checkout.com/blog/smart-ai-payment-optimization) · [IA holdout](https://support.checkout.com/hc/en-us/articles/18675947298066-Acceptance-performance-uplift-calculation-with-Intelligent-Acceptance-IA) · [IA event attribution](https://support.checkout.com/hc/en-us/articles/18676107177746-Extract-Intelligent-Acceptance-IA-saved-transactions) · [ProcessOut architecture](https://docs.processout.com/docs/getting-started) · [ProcessOut routing and token controls](https://docs.processout.com/docs/defining-custom-routing-rules-1) · [Paddle](https://www.checkout.com/case-studies/how-paddle-increased-acceptance) · [Curve](https://www.checkout.com/case-studies/curve-optimizes-fees-to-save-millions)

- [Juspay Hyperswitch](#tech-juspay) · [Auth-rate algorithm and controls](https://github.com/juspay/hyperswitch-docs/blob/main/integration-guide/workflows/intelligent-routing/auth-rate-based-routing.md) · [Revenue Recovery](https://hyperswitch.io/revenue-recovery) · [Convesio architecture](https://hyperswitch.io/case-studies/zero-disruption-upgrade-how-convesio-unlocked-smart-routing-with-juspay-hyperswitch) · [Deployment options](https://docs.hyperswitch.io/)

- [BridgerPay](#tech-bridger) · [Bridger AI](https://bridgerpay.com/bridger-ai) · [Bridger Retry](https://bridgerpay.com/retry) · [Waves Audio](https://bridgerpay.com/stories/waves-audio-bridgerpay-powering-payments)

- [Gr4vy](#tech-gr4vy) · [Grace product](https://gr4vy.com/intelligence/grace/) · [Launch and data policy](https://gr4vy.com/posts/gr4vy-launches-grace-making-payment-intelligence-accessible-through-conversational-ai/amp/) · [Router and retries](https://gr4vy.com/optimize/routing/) · [Customer cases](https://gr4vy.com/case-studies/)

- [Spreedly](#tech-spreedly) · [AI analytics schemas](https://developer.spreedly.com/docs/ai-analytics) · [Composer routing and Recover](https://developer.spreedly.com/docs/routing-rules-1) · [Historical Smart Routing analysis](https://www.spreedly.com/blog/we-got-the-digital-goods-smart-routing-case-study) · [External assessment](https://www.spreedly.com/lp/payments-intelligence)

- [Stripe](#tech-stripe) · [Adaptive Acceptance and cost definitions](https://docs.stripe.com/payments/analytics/optimization) · [A/B testing details](https://docs.stripe.com/payments/analytics/optimization/a-b-testing) · [Foundation model](https://stripe.com/payments/ai) · [Smart Retries Signal](https://docs.stripe.com/billing/revenue-recovery/smart-retries-signal) · [Orchestration support](https://docs.stripe.com/payments/orchestration/feature-support) · [Twilio](https://stripe.com/customers/twilio)

- [Adyen](#tech-adyen) · [Architecture and experiments](https://www.adyen.com/knowledge-hub/the-ai-behind-uplift) · [Enablement and required integration](https://docs.adyen.com/partners/uplift-enablement) · [Merchant experiments](https://docs.adyen.com/uplift/uplift-experiments) · [Auto Rescue](https://docs.adyen.com/online-payments/auto-rescue/cards/) · [Nord Security](https://www.adyen.com/en_GB/knowledge-hub/nord-security-optimize-payments-ai)

- [Worldpay](#tech-worldpay) · [Revenue Boost](https://www.worldpay.com/en/products/revenue-boost) · [Technical product brochure](https://assets.ctfassets.net/zhwqbd2ar3b8/1iVrPeUQkzyhtl2byx940Q/c9a7bd2b176da1cee51ba8dd4fa4dc40/Revenue_Boost_updated.pdf) · [Dynamic Routing](https://www.worldpay.com/en/products/dynamic-routing) · [API release notes](https://docs.worldpay.com/access/products/payments/changelog) · [Launch proof](https://www.worldpay.com/en/press-releases/worldpay-fis-launches-revenue-boost-maximizing-ecommerce)

- [PayPal / Braintree](#tech-paypal) · [Payment Optimization](https://www.paypal.com/us/business/payment-processing/auth-rate-optimization) · [Orchestration and connector details](https://developer.paypal.com/braintree/docs/guides/orchestration/overview/) · [Bring Your Own Tokens](https://developer.paypal.com/braintree/docs/guides/network-tokens/getting-started/) · [Naked Wines](https://www.paypalobjects.com/marketing/brc/us/naked-wines-uses-paypal-braintree-increase-approvals/naked-wines-case-study.pdf)

- [Nuvei](#tech-nuvei) · [Authorization Optimization](https://www.nuvei.com/solutions/authorization-optimization) · [Transaction lifecycle](https://www.nuvei.com/posts/how-to-improve-payment-approval-rates-across-the-entire-transaction-lifecycle) · [Recovery controls](https://docs.nuvei.com/documentation/control-panel-docs/payment-page/payment-recovery/) · [Rebilling](https://docs.nuvei.com/documentation/features/subscription-rebilling/) · [Microsoft](https://www.nuvei.com/posts/expertise-meets-innovation-microsoft-scales-its-payment-strategy-with-nuvei)

- [Mastercard Merchant Cloud](#tech-mastercard) · [Payment Optimization Platform](https://www.mastercard.com/us/en/business/payments/merchant-cloud/payment-optimization.html) · [Payment Alerts and Adobe](https://www.mastercard.com/us/en/news-and-trends/stories/2026/payment-optimization.html) · [Gateway integration](https://www.mastercard.com/us/en/business/payments/merchant-cloud/payment-gateway.html) · [MRC evidence background](https://merchantriskcouncil.org/-/media/Project/MRC/MRC/Advocacy/Documents/PDFs/Mastercard-Authorization-Optimizer---Case-Study.pdf)

Editorial review through November 29, 2026. The 16-provider market map and scorecard are dated November 21, 2026.
