# Triage

## Scope of work development

Prerequisites:

* None

Output:

* Task card that is essentially a scope of work for the feature on Github. Task labelled ReadyForPrototype on Github.

| What | Who | Timeframe |
| :--- | :--- | :--- |
| User story on Github in the format of “As a (user type) I want (feature) so that (benefit). | Anyone with a feature idea. | Ongoing |
| List of tasks that users must be able to accomplish (e.g. teacher or admin can enable shared school device mode, teacher or admin can disable school device mode, teacher or admin can see list of shared school devices) | Anyone with idea, reviewed by Mike and Akshat | Before prototype development |

## Prototype (design) development

Prerequisites

* Task card with user story and list of tasks users must be able to accomplish

Output:

* Clickable (Figma) prototype with unambiguous screen designs for all screens that are going to be newly added or modified for this task. Task labelled ReadyForDevelopment on Github

| What | Who | Timeframe |
| :--- | :--- | :--- |
| Prototype version 1 (internal) : Figma prototype as above: for internal review | Product (Akshat) | 1-3 working days |
| Internal comments | CEO (Mike), test engineer, developers (optional) | 1-2 working days |
| Prototype version 2 (external) Figma prototype as above with internal comments actioned | Product (Akshat) | 1 working day |
| Live finalization call: if there are any issues with the prototype that make it unsuitable for public comment release: call where all blocker issues are resolved live on call | Product (Akshat), CEO (Mike), Test Engineer (Pooja) | 10:00 UAE time / 11:30 India time Second working day after internal comments closed. |
| External comments | Education lead (Chere), any others (open source) | 2 working days |
| Implementation of external comments | | 1 working day |
| Live finalization call: if there are any issues with the prototype that make it unsuitable for release as ready for development: call where all blocker issues are resolved live on call | Product (Akshat), CEO (Mike), Test Engineer (Pooja) | 10:00 UAE time / 11:30 India time Second working day after external comments closed. |

## Software development (two week sprint cycles)

Every two weeks tasks will be selected for development from those that are in the backlog with the status/label ReadyForDevelopment.

Prerequisites (criteria for task selection):

* Software development must not have any not yet published dependency (e.g. anything that would require Mike or anyone else to do further development for the task to be completed).
* Completed prototype

| What | Who | Timeframe |
| :--- | :--- | :--- |
| Sprint kick-off call: reviewing previous sprint, assigning tasks to each developer, estimation (set dates on task card), prioritization | All | Sprint day 1 |
| Task kickoff call/guidance | CEO (Mike), Product (Akshat), Test Engineer (Pooja), assigned developer | Sprint day 1 |
| End to end automated (Maestro) test development based on prototype (included in development branch). Task labelled E2ETestReady on GitHub. | Test Engineer (Pooja) | As per story/estimate: should be within the first half of the time available for the software development itself. |
| Software developed as per coding guidelines to pass end-to-end automated test. | Assigned developer | As per estimate |
| Code review | Mike | Within 1-2 working days of software passing end-to-end test. |
| Merge to main branch | Mike | Upon completion of review and implementation of comments/tidyup as required. |
| Publish to Google Play | Mike | Monthly |