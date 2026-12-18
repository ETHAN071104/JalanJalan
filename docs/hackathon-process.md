# Ideation & Hackathon Process

> Archived from the original CodeNection 2026 submission README so the main [README](../README.md) stays focused on the product.

## 1. Ideas We Considered

Chosen ideas are listed first.

| Idea / Feature | Decision | Why it was kept or dropped |
| --- | --- | --- |
| Travel DNA + place voting | Kept | Helps combine personal preferences with visible group consensus instead of allowing one traveller to make every decision. |
| Deterministic scheduling | Kept | Makes the itinerary more realistic, repeatable, testable, and explainable. |
| AI itinerary editing | Kept | Supports flexible changes while constraining AI to grounded places and validated schedules. |
| Live Mode + weather updates | Kept | Helps the plan adapt during the actual trip when conditions no longer match the original itinerary. |
| Full hotel / flight booking | Dropped | Added too much complexity and was outside the core group-planning focus. |
| RedNote integration | Dropped | Official API access was not practical for the prototype. |
| Boarding pass / route splitting | Dropped | Lower priority than completing the core collaborative planning flow. |

## 2. Ideation Boards

Most of our ideation happened through face-to-face discussion. Rather than jumping directly to the final feature set, we repeatedly narrowed the problem and added structure only when the previous concept could not resolve the next planning challenge:

![Handwritten notes from an offline ideation session](images/process/offline-ideation-notes.png)

This is one of the handwritten records from our offline discussions. It captures feature candidates, differences in traveller preferences and budgets, live-trip situations, and third-party integration ideas; crossed-out items show how we reduced the scope as the concept became more focused.

**Recommendation App → Group Preference System → Consensus Layer → Deterministic Planner → Live Adaptive Trip**

1. **Recommendation App** — We began with personalised place suggestions, but recommendations alone did not resolve disagreements within a group.
2. **Group Preference System** — Travel DNA gave every traveller a structured way to express budget, pace, and interests.
3. **Consensus Layer** — Place voting made agreement visible and prevented the loudest person from controlling the itinerary.
4. **Deterministic Planner** — We separated AI suggestions from scheduling so that time windows, opening hours, travel distance, meals, and group priorities could be validated consistently.
5. **Live Adaptive Trip** — We extended the plan into the journey itself, allowing the group to respond to delays, weather, separation, and emergencies.

![Old and new JalanJalan interface designs](images/process/ui-design-evolution.png)

The comparison records our interface iteration. The earlier design prioritised proving the room and place-selection flow; the later design improved hierarchy, visual context, and the emotional experience of planning a trip together while preserving the same core decisions.

## 3. Mentor Consultation

| Date and Time | Mentor | Feedback Received | What Was Changed |
| --- | --- | --- | --- |
| 12 September 2026, 10:40 PM | Varsha Selvakumar | The mentor did not join the scheduled consultation, so no feedback was received. The team waited for one hour and followed up by tagging the mentor in the group chat; supporting evidence was retained. | No mentor-directed changes were made because no consultation feedback was received. |

### Consultation Evidence

![Message tagging the scheduled mentor](images/process/mentor-follow-up.png)

At 10:46 PM, shortly after the scheduled start, the team tagged the mentor in the group chat to confirm whether she was available to join.

![Team waiting in the consultation voice channel](images/process/mentor-wait-duration.png)

The team remained in the consultation voice channel for approximately one hour. The evidence is included to document the attempted engagement, not to attribute blame.

![Organiser response to the missed mentor consultation](images/process/mentor-organizer-response.png)

The team reported the missed session to the organisers. The organiser acknowledged that the team had not been informed about the mentor's availability and confirmed that the situation would be taken into account when mentor-feedback marks were considered.
