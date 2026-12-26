# CampusMensa · Testing an AI coding agent

**Agentic Software Engineering · TH Köln**  
TypeScript · Node.js · OpenCode

If a meal costs €4.50 and a student has exactly €4.50 on their card, the order should go through. I deliberately changed the balance check to reject that order. Formatting, linting and type checking all passed. A test for the exact amount caught the mistake and blocked the commit.

That experiment was part of a seven-week project in which I used a coding agent to build and review two features: **pre-ordering a meal** and **cancelling an order**.

## From requirements to working features

I started by comparing two prompts on an unfamiliar expense tracker. Asking for file and line references made it easier to check the agent’s explanation against the code. I left a suspected race condition unconfirmed because the trace did not establish it.

I applied the same approach to CampusMensa. Two generated scenarios disagreed about what happens when a student misses pickup. One promised a refund; the other ruled it out. Neither had a requirement to support it. I documented the missed pickup as a separate state and left the refund policy open.

| Feature | Decision I checked during review |
| --- | --- |
| Pre-order | Reserve a portion and a pickup slot locally. Issue the pickup code only after payment confirmation has been saved. |
| Payment timeout | A missing response does not mean the card was never charged. Keep the order pending reconciliation instead of charging again. |
| Cancellation | Use the amount originally charged when calculating the refund. In a separate exercise, I also tested a change to the cancellation deadline. |

## How I set up the harness

I used project instructions and reusable review and testing skills to guide OpenCode. I checked the output against acceptance criteria and architecture decisions, then used a pre-commit hook to run automated checks. I ran three experiments to find out which safeguards actually worked.

| Experiment | Observation |
| --- | --- |
| Introduce a formatting error | The formatter blocked the commit. |
| Break the balance comparison | The automated check for exact funds (TF-03) blocked the commit. I also covered the case where the balance is one cent short (TF-06). |
| Ask OpenCode to design tests | After I revised the skill instructions, OpenCode loaded the skill in 3 of 3 relevant runs, up from 2 of 3. It stayed inactive in all 3 explanation-only controls. |

**Loading a skill and solving the task are separate checks.** In one draft, the agent checked the pickup date instead of the reservation request date. I clarified the acceptance criterion and reviewed the next three drafts against it. All three used the intended event. These were small experiments, not a general reliability estimate.

## Test results

I mapped **14 business cases** for pre-ordering to executable tests. The recorded final run of the full suite passed **220 of 220 tests** with **97.9% line coverage**.

The most useful check was still the €4.50 example. A test with extra credit on the card can execute the same line without distinguishing “enough” from “more than enough.”

[Back to my profile](https://github.com/mustidon)
