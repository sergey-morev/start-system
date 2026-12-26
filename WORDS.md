# Procedures in plain words

Procedures have a bad name because people meet them as paperwork. A procedure is only an answer to "how do we do this, so that we do not have to be lucky?" Here are the useful ones, each in its smallest form. **Start with none of the forms and all of the questions.**

| The word | What it means | Smallest useful version | You need it when |
| --- | --- | --- | --- |
| **Discovery** | Finding out whether the problem is real before building | One evening: whose problem, what exists, what is missing | Always, before you start |
| **Scope** | The border of the work | "It does this. It does not do that." | Always |
| **Acceptance criteria** | How we will know it is good, agreed before it exists | One example that must work, one that must be refused | Always |
| **Anchor** (source of truth) | The one place that wins when two places disagree | The [project page](PROJECT_PAGE.md) | From day one |
| **Baseline** | A known good state that you compare with and can return to | A saved copy with a date and a name | Before every change that matters |
| **Decision log** | What was decided, by whom, why | One line with a date. Old lines are never rewritten; a new line replaces them | From the first decision you might forget |
| **Gate** | A point where work stops until someone says yes | The stop list in the [README](README.md) | Before money, data, users, deletion |
| **Verification** | Did we build it right? | Run your two examples | After every step |
| **Validation** | Did we build the right thing? | One real person uses it while you watch | Before you call it finished |
| **Version** | A name for one exact state | 0.1, 0.2, 1.0 | As soon as someone else uses it |
| **SOP** (standard operating procedure) | Steps written down so that the next person does the same | Five lines | When you do a thing for the third time |
| **CAPA** (corrective and preventive action) | Repair the fault, then repair the reason for it | "What happened. Why. What we changed. How we will see that it helped." | When the same trouble comes back |
| **Audit** | Someone who did not build it looks at it | A fresh pair of eyes with your examples | Before a release that people will rely on |
| **Handoff** | Giving the work to another person or chat | The project page and one sentence: "do this next" | Every new chat |

## Two pairs that people mix up

**Verification and validation.** A calculator that adds correctly passes verification. If the customer needed a calendar, it fails validation. AI is quick at the first and cannot do the second for you.

**Proposal and decision.** The AI suggests, you decide. On the page these are two different lists. If a suggestion has no "yes, [date]", it is still a suggestion.

## How much is enough?

Ask one question: *what is the worst that happens if this is wrong?*

- **I lose an afternoon.** One page, no gates.
- **Someone loses money or time.** One page, two examples, a saved copy, a second look.
- **Someone can be harmed, or the law is involved.** You need qualified people. Start System helps you talk to them. It does not replace them.

A rule earns its place by preventing something that really happened. If you cannot say what it prevented, remove it.
