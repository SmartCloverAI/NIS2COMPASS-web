# Digital infrastructure and hosting playbook

**The website is back. Can the customer open an order?**

Imagine you work in customer support for a hosting company. At **09:38** the online shop loads again, but the customer still cannot open orders. Your team has promised an update at **10:00**.

<fieldset class="sector-checklist">
  <legend>Prepare a customer update</legend>
  <label><input type="checkbox">Say what works again and which task still fails.</label>
  <label><input type="checkbox">Ask the service team who will check that an order can be saved and opened.</label>
  <label><input type="checkbox">Name the person who will send the 10:00 update, even if the problem continues.</label>
  <label><input type="checkbox">Ask the customer to confirm when the task works. Record the time or mark it as unconfirmed.</label>
</fieldset>

**Example message at 09:38**

“Your shop loads again, but you still can’t open orders. Our team is checking this and I’ll update you at 10:00.”

The site does not save your ticks. To keep a record of this exercise, use rows **H07 and H09** in the worksheet.

[Download the hosting worksheet (CSV)](../templates/digital-infrastructure-hosting-worksheet.csv) · [Browse all playbooks](README.md)

## Run the exercise with your team

Use a fictional shop and a made-up timeline. Keep real customer data, access details and live systems out of the discussion. Record the targets privately before sharing the timeline. To measure actual recovery, arrange a separate authorised test in an isolated environment.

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

- **How long can the customer wait?** Agree how much time may pass before the customer can save and open an order again. This limit is the recovery time objective (RTO). Decide when the clock starts and how the customer will confirm success.
- **How many minutes of orders could the customer afford to lose?** This limit is the recovery point objective (RPO). Compare the expected orders with the recovered list. Find the latest time up to which every expected order is present and correct. The last order alone could simply mark the start of a quiet period.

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

Ask support to write the promised **10:00 update** using only what the team knows at that time. Then ask the service owner which targets were met and what evidence supports the decision.

<details>
<summary>Check the calculation and a sample customer update</summary>

**Sample 10:00 update**

“We’ve checked again and you still can’t open orders. We’ll contact you as soon as we can confirm that you can save and open an order, and we’ll update you by 10:30 in any case.”

Recovery took **73 minutes**, missing the time objective by **13 minutes**. The platform's 38-minute recovery is an intermediate milestone. The verified recovery point precedes the interruption by **8 minutes**, within the 15-minute allowance. Record each result separately.

The service owner investigates the **35 minutes** between platform recovery and the first successful order. The team checks when the application became ready, when the customer was contacted and when verification began. If these times are unknown, the cause of the delay remains unknown. Record those milestones on the next run.

</details>

## 4. Review the evidence

Use the [monitoring guide](monitoring-evidence-playbook.md) to identify the records that establish the timeline. Keep the service scope, decision log, customer update, recovery point and task result together in an [evidence pack](evidence-pack-playbook.md). Label simulated and measured results separately. Keep customer identifiers, tickets and detailed system records private.

Give each missed target an owner, deadline and repeat check. Revisit the exercise when a service plan, backup arrangement or upstream provider changes. Route actual incidents through the established incident process, including assessment of any applicable notification duties.

Read [NIS2 in plain language](../nis2-in-plain-language.md) for background. For providers within its scope, [Commission Implementing Regulation (EU) 2024/2690, Annex sections 4 and 5](https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj/eng) addresses continuity and supplier security. The [European Union Agency for Cybersecurity’s implementation guidance](https://www.enisa.europa.eu/publications/nis2-technical-implementation-guidance) includes evidence examples. Verify which rules apply to the services you provide.
