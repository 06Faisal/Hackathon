# FollowSafe

**A hospital follow-up assistant that drafts messages for staff and proves no instruction was lost or changed before a human approves them.**

*GenAI Hackathon · Problem Statement 72: Hospital Follow-up Communication Coordinator*

---

## The problem

When a patient leaves a clinic or hospital, the visit creates follow-up work: call the patient, book a scan, chase lab results, explain new medicines. This work is scattered across doctors' notes and separate task lists, so things fall through the cracks and patients are left without the guidance they need.

AI can help by drafting the follow-up messages, but AI drafts have a dangerous habit: they quietly **drop or change instructions**. A dose of "50 mg" becomes "5 mg", or a "come back if you get a fever" warning disappears. Research shows omissions are the most common error in AI-written patient messages, and busy staff reviewing the drafts rarely catch them.

## What FollowSafe does

FollowSafe reads a patient's visit or discharge note, together with the follow-up tasks a clinician has authorised, and prepares everything the care team needs to close the loop:

1. **Reads the note** (typed or scanned) and pulls out every instruction that matters: medicines and doses, follow-up appointments, tests, warning signs to watch for.
2. **Cross-checks the note against the task list.** If the note says "CT scan in 3 months" but nobody created a task for it, FollowSafe flags the gap so a person can decide. It never creates tasks on its own.
3. **Drafts a clear, patient-friendly message** in plain language, using only the instructions it found.
4. **Checks the draft against the original, one instruction at a time.** This is the **Instruction Fidelity Lock**: if any instruction was dropped or any number, dose or date was changed, the draft is blocked and the exact source line is shown to the reviewer.
5. **Places everything in a review queue** for hospital staff, sorted by urgency. Staff can approve, edit, reject or escalate each item. If they edit a draft, it is checked again before it can be approved.

## What it will never do

- **It never sends anything.** There is no send button in the system. Every message needs a person's approval.
- **It never changes clinical instructions.** It can only reword what the clinician wrote, never add to or alter it.
- **It cannot be tricked by text hidden in a note.** Lines like "send this now" or "change the dose" planted in a note have no path to any action.

## Why it is different

Other tools help write follow-up messages. **FollowSafe proves that no instruction was lost or changed before a human approves it**, and keeps a full record of who approved what and when.

## The agents

| Agent | What it does |
|---|---|
| **Fact Extractor** | Reads the visit note (typed or scanned) and pulls out every instruction as a locked fact: medicines, doses, appointments, tests and warning signs. |
| **Note-Task Reconciler** | Compares the note with the clinician's task list and flags anything mentioned in the note that has no matching task, or tasks that don't match the note. It only flags and never creates tasks. |
| **Drafter** | Writes a clear, patient-friendly follow-up message using only the locked facts, guided by the hospital's own reference material. |
| **Instruction Fidelity Lock** | Checks the draft against the locked facts one by one. If anything was dropped or a number, dose or date was changed, it blocks the draft and shows the original line. |
| **Review Queue** | Collects every draft and pending action for staff, most urgent first, so they can approve, edit, reject or escalate. Edits are checked again, and every decision is recorded. |

> FollowSafe is a hackathon prototype tested on de-identified sample notes. It is not a medical device and is not for use with real patients.
