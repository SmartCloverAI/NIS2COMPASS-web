# Digital infrastructure and hosting playbook

**The platform is back online. Can the customer use the service and recover the records they expected?**

A hosting provider may see a healthy platform while a customer still cannot complete an order. Use this exercise to agree who checks each part of recovery, when the clock stops and what the customer should hear.

[Download the hosting worksheet (CSV)](../templates/digital-infrastructure-hosting-worksheet.csv) · [Browse all playbooks](README.md)

Save a private spreadsheet copy for each exercise. Record both targets before the group sees the timeline. Use a separate row for each follow-up action.

> **Exercise boundary.** Use a fictional customer and a simulated timeline. Keep real customer data, access details and live systems out of the discussion. A discussion can reveal a gap in the plan. Measuring actual recovery requires a separate authorised exercise in an isolated environment.

## 1. Agree who owns each step

Choose one service plan and one customer task, such as saving and retrieving a sample order. Bring together the service owner, on-call engineer, customer support lead and the person who manages suppliers. Assign someone to represent the customer.

Read the agreement for that plan. For each task below, name the person who acts, the person who accepts the result and a deputy. A managed application and a self-managed server can have different owners even when they use the same platform.

| Decision | Question to settle | Evidence to keep |
| --- | --- | --- |
| Escalation | Who acknowledges the alert and involves the upstream supplier? | Alert handover and supplier support route |
| Authority | Who may request a restore, and how does support verify the request? | Current authorisation procedure |
| Coverage | Which data, settings and dependencies can each party recover? | Service description and backup scope |
| Verification | Who checks platform availability and who verifies the customer task? | Agreed checks and acceptance record |
| Communication | Who reports partial recovery and schedules the next update? | Customer communication plan |

Record any unassigned task as a gap. For a customer-managed application, distinguish what the provider promises to restore from what the customer still needs to verify.

For example, the provider may restore the server while the customer restores the application. Record who tells the customer the server is ready and who confirms that the application works. If either party assumes the other backs up the order database, compare the contract with a recent recovery record and agree who will close the gap.

## 2. Set two targets before the exercise

- **Recovery time objective (RTO)** is the maximum time agreed for restoring the defined service. Decide which event starts the clock and what counts as success.
- **Recovery point objective (RPO)** is the maximum acceptable data loss expressed in time. Compare the interruption time with the latest point through which all expected records are present and consistent. The last order alone may simply mark the start of a quiet period.

Use the same time zone throughout. Include time spent waiting for a supplier in the end-to-end timeline. Keep any contractual exclusions visible in a separate calculation.

## 3. Work through a fictional outage

In this managed plan, the customer must be able to save and retrieve a sample order within **60 minutes**. The maximum acceptable data loss is **15 minutes**. These are illustrative targets. The facilitator has a list of expected sample orders, one per minute up to 09:00.

| Time | What the facilitator reveals |
| --- | --- |
| 09:00 | The service becomes unavailable. The on-call engineer opens the exercise record. |
| 09:12 | The upstream provider acknowledges the case. Customer support prepares an update. |
| 09:38 | The platform responds. The application cannot yet retrieve a sample order. |
| 10:00 | Support sends the promised update. Order retrieval is still unavailable. |
| 10:13 | The customer representative saves and retrieves a new sample order. Comparison with the list confirms that all orders through 08:52 are present and consistent. The later pre-interruption orders are missing. |

Ask support to draft a short update at 09:38. Ask the service owner which targets were met and what evidence supports the decision.

<details>
<summary>Check the calculation and a sample customer update</summary>

“The platform is responding again, but order retrieval is still unavailable. We will update you at 10:00.”

Recovery took **73 minutes**, missing the time objective by **13 minutes**. The platform's 38-minute recovery is an intermediate milestone. The verified recovery point precedes the interruption by **8 minutes**, within the 15-minute allowance. Record each result separately.

The service owner investigates the **35 minutes** between platform recovery and the first successful order. The team checks when the application became ready, when the customer was contacted and when verification began. If these times are unknown, the cause of the delay remains unknown. Record those milestones on the next run.

</details>

## 4. Review the evidence

Use the [monitoring guide](monitoring-evidence-playbook.md) to identify the records that establish the timeline. Keep the service scope, decision log, customer update, recovery point and task result together in an [evidence pack](evidence-pack-playbook.md). Label simulated and measured results separately. Keep customer identifiers, tickets and detailed system records private.

Give each missed target an owner, deadline and repeat check. Revisit the exercise when a service plan, backup arrangement or upstream provider changes. Route actual incidents through the established incident process, including assessment of any applicable notification duties.

Read [NIS2 in plain language](../nis2-in-plain-language.md) for background. For providers within its scope, [Commission Implementing Regulation (EU) 2024/2690, Annex sections 4 and 5](https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj/eng) addresses continuity and supplier security. The [European Union Agency for Cybersecurity’s implementation guidance](https://www.enisa.europa.eu/publications/nis2-technical-implementation-guidance) includes evidence examples. Verify which rules apply to the services you provide.
