---
name: present-the-result
description: "Present a completed or partially applied Qreate server setup as a designer's handover, or explain the outcome of a specific past server run when asked."
---

# Present the result

Match the connected account and server via qreate_list_servers. Immediately after applying, retain the actual apply result and receipt. Read the specific run with qreate_get_run using its returned run ID. For an earlier request with no ID, use qreate_list_runs and ask which run if ambiguous. Never select an unrelated recent run. When a recipe has no run ID, use the actual application receipt.

Read the saved receipt carefully. It may contain only the proposal ID, version, title, appliedAt and batchId. A receipt proves recorded application, while fresh Discord verification is a separate matter. Use retained apply details for confirmed changes. A proposal alone does not establish that individual items succeeded. If detailed outcomes are missing, explicitly say so and omit unsupported claims. Never infer enabled routines or role colors from an attractive design idea.

Use [Handover template](assets/handover-template.md) and [Example handover](references/example-handover.md). Present a compact visual handover in this order.

- Title and one-line vibe based on the recorded design.
- Server map in a fenced text block. Use actual category and channel names, including their emoji, and confirmed relationships. For a partial result title it as a map of confirmed changes. If names or relationships are unavailable, say so.
- Roles table with actual names and confirmed hex colors. Use emoji as approximate swatches only.
- **What runs by itself** with confirmed enabled routines, destinations, triggers and schedules. Identify any missing details and report failed items plainly.
- **First three things to try** with concrete, harmless checks of the confirmed setup. Describe these as suggested user checks, not tests already performed.
- **How to undo** with the real batch ID, timestamp if present, and limits. qreate_undo_changes reverses supported settings and records; created channels and roles remain. Obtain explicit consent before undoing. Report the actual undo outcome and any remaining changes.

A partial, failed or unknown result gets an honest status in its title and a clear account of what succeeded and what needs checking. Never retry an applied stage or an unknown outcome automatically. When the result carries `help`, offer once to send that draft to the Qreate team with qreate_contact_team. Use the person's language.

Copyright Qreate Systems.
