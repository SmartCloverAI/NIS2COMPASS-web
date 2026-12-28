# MedTech manufacturing playbook

**Can the next shift tell which instructions to use?**

Imagine you are handing over a shift at a medical device factory. The website that stores approved instructions is down. The printed labelling instructions say **version B**. The approval list says **version C** applies to this batch.

<fieldset class="sector-checklist">
  <legend>Write a handover note</legend>
  <label><input type="checkbox">Name the affected task and the two versions you found.</label>
  <label><input type="checkbox">Ask the person who manages approved documents to check the version. Use the staff directory to reach them.</label>
  <label><input type="checkbox">Ask the quality team who can decide whether labelling may continue.</label>
  <label><input type="checkbox">Tell the next shift what is still uncertain and who will follow up.</label>
</fieldset>

**Example handover**

“The printed labelling instructions say B and the approval list says C. I called document control to check. The quality lead will decide whether we can continue. I’ll update the next shift when we have that decision.”

The site does not save your ticks. To keep a record of this exercise, use rows **M03, M04 and M07** in the worksheet.

[Download the MedTech worksheet (CSV)](../templates/medtech-manufacturing-worksheet.csv) · [Browse all playbooks](README.md)

## Run the exercise with your team

Use a fictional batch and sample records. Keep real equipment, batch records and patient information out of the exercise. Follow your organisation’s quality procedures for any decision about real work. Save completed worksheets privately.

## 1. Follow one instruction from approval to use

Choose one production step that relies on a controlled instruction. Invite a shift lead, the person responsible for document control, a quality reviewer and the person who supports the document system. If another company runs the portal, include the person who manages that relationship.

Ask the team to trace the last approved change. Start with the approval record and finish with the copy available to the next shift. Use the worksheet to record what each person can show.

| Who | Question | Record to check |
| --- | --- | --- |
| Document control | Which revision applies to this batch and from what date? | Approved revision history and effective date |
| Production | Where does the next shift find the approved fallback copy? | Distribution list and shift handover |
| Quality | Who can resolve conflicting records or missing approvals? | Current decision procedure and deputy |
| Technology lead | Who may change the document, and how would an unexpected change come to light? | Access review and change history |
| Supplier manager | If the portal fails, how do we confirm the outage and request assistance? | Agreed support route and recovery responsibilities |

If nobody can show which record confirms approval, record the problem in the [risk register](../templates/risk-register-template.csv). A recent file date alone cannot establish approval.

Check who approved the supplier’s access and when it should end. If the supplier still has access after that date, ask the person responsible to review it. Keep a dated record of the decision.

## 2. Run a shift handover

Read the labelling scenario above to the group. Now introduce a new message offering a replacement copy of the instructions.

1. Ask the shift lead to explain which task is affected, what they would tell the next shift and who must decide whether work can proceed.
2. Ask document control to show how it would verify the revision through an approved alternative source. Have the team explain how it would verify the message independently using a known contact.
3. Ask the quality reviewer to record the decision and what evidence would change it. If the discrepancy remains unresolved, follow the existing escalation procedure.
4. Announce that the website is back online. Give the team three sample entries from the outage. Two have matching approvals and one has none. Who checks the entries and reports the missing approval to the quality team?

<details>
<summary>Compare your decision with a worked example</summary>

The shift lead records a hold on the affected fictional step. Document control confirms revision C through the approved fallback register and withdraws the obsolete exercise copy. Quality records the unresolved approval separately. The portal is back, but the team can account for only **two of three approvals**.

The document owner adds the fallback folder to the revision checklist and assigns the shift lead to verify the replacement copy at handover. On a repeat exercise, the next shift locates the correct revision, traces every sample entry and escalates the deliberately missing approval. Quality reviews the record before closing the distribution issue. The missing approval remains open until resolved under the quality procedure.

</details>

## 3. Decide what the exercise demonstrated

- **Revision check.** Start the clock when the facilitator announces the outage. Stop when document control shows which approved revision applies to the batch. If the team cannot verify it, record “unverified” and the time spent.
- **Missing approvals.** Count how many sample entries have a matching approval. List the entries still waiting for a decision.
- **Decision quality.** Did the shift lead escalate the discrepancy and inform the next shift? A team can make the right decision to stop even when it cannot retrieve the required evidence.

For each gap, name the person responsible, set a due date and state what a reviewer should observe on a repeat check. Repeat after a change to the portal, supplier or fallback process. If there is a real incident or possible product impact, involve the responsible security and quality teams through established procedures.

## 4. Keep a reviewable record

Link the approved revision reference, handover note, exception decision and repeat check in the [evidence register](../templates/evidence-record-template.csv). Use the [Evidence Graph review guide](../evidence-graph/review-and-corrections.md) to distinguish proposed links from reviewed ones. Keep production records, personal details and supplier correspondence in approved internal storage.

For background, see [NIS2 in plain language](../nis2-in-plain-language.md). Article 21(2) of the [European Union’s NIS2 Directive](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32022L2555) covers continuity, supplier oversight, effectiveness checks and access control. This exercise examines one organisational process. It cannot determine legal scope or establish medical device conformity.
