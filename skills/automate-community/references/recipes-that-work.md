# Routines to explore

These examples describe goals for tailored planning. Discover actual module support and configurations first. For packaged templates, use qreate_get_recipes and the exact IDs returned.

| Routine | What runs by itself when enabled | Details to agree |
| --- | --- | --- |
| Welcome | On a member join, the configured welcome message goes to the selected destination. | Channel, exact wording, allowed mentions, optional supported roles |
| Onboarding | On the supported join or interaction trigger, the configured steps run, such as posting guidance or assigning an agreed role. | Arrival channel, eligibility, role permissions, member steps |
| Reminder | At the agreed time and recurrence, the enabled reminder sends its configured message. | Channel, time zone, recurrence, text, end date if supported |
| Event | The supported scheduled event action or reminder runs at its configured time. | Event name, date, time zone, destination and signup method |
| Ticket panel | A member uses the configured panel control and the supported ticket workflow opens a request for staff. | Panel location, button labels, staff roles and visibility |

Read the preview to establish which trigger and actions actually exist. A scheduled message is different from automatic event creation. A ticket panel requires a member interaction and staff still handle the request. If a requested action is unsupported or unavailable, explain the limit and offer a supported alternative. Never promise delivery before a real trigger occurs.
