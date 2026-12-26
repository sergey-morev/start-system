# Sources

What stands behind Start System: published work, our own practice, and what is still unknown. Every link was opened on 25 December 2026. "Read" says how much of it.

## Why the owner needs their own checks

| What we say | Source | Read | Limits |
| --- | --- | --- | --- |
| People who build with AI often skip checking, trust the output, or let the AI check itself. Some can build a product but cannot repair it | Fawzy and others, 2025, [a review of 101 practitioner sources](https://arxiv.org/abs/2510.00328) | Abstract, results on checking | Preprint. Public posts that people chose to write, not a measured share of all users |
| Many people know the risks of AI-made code. The ability to evaluate, debug and verify it depends on experience | Fawzy and others, 2026, [a survey of 162 people](https://arxiv.org/abs/2605.24521) | Abstract, parts of methods and results | Preprint. People describe themselves |
| People with an AI assistant wrote less secure code in a study | Perry and others, 2023, [user study](https://arxiv.org/abs/2211.03622) | Abstract | Older AI model |
| A newer study found less secure code again. A short safety guide helped: 1.1% insecure submissions against 16.8% without it. Confidence said little about real safety | 2026, [a study with 53 participants](https://arxiv.org/abs/2612.35367) | Abstract, parts of the introduction | Preprint. Developers, five tasks. It did **not** confirm that AI makes people overconfident |
| Long instruction files for coding agents are not a cure: no general gain in solved tasks, over 20% higher cost on average | 2026, [an evaluation of context files](https://arxiv.org/abs/2602.11988) | Abstract, main results | Preprint. Tests coding agents, not owners. This is why our texts for the AI are short |

## Procedures and roles

| What we say | Source | Read |
| --- | --- | --- |
| Understand the problem before building; stopping after that is not a failure | UK Government Service Manual, [How the discovery phase works](https://www.gov.uk/service-manual/agile-delivery/how-the-discovery-phase-works). A typical discovery there takes 4 to 8 weeks. Our "one evening" is for small projects and is our own number | Main passages |
| One person orders the work, not a committee; "done" needs a shared description | [The Scrum Guide](https://scrumguides.org/scrum-guide.html), Product Owner and Definition of Done | These sections |
| A principal investigator has the authority and responsibility to direct the project. There can be more than one | NIH Grants Policy Statement, [2.1.2 Recipient Staff](https://grants.nih.gov/grants/policy/nihgps/HTML5/section_2/2.1.2_recipient_staff.htm) | This section |
| Who does, who decides, who is asked, who is told | [Responsibility assignment matrix (RACI)](https://en.wikipedia.org/wiki/Responsibility_assignment_matrix), an encyclopedia article used as an overview | Main text |
| Know what the people involved expect before you design | NASA Systems Engineering Handbook, [4.1 Stakeholder Expectations](https://www.nasa.gov/reference/4-1-stakeholder-expectations-definition/) | Main passages |
| "Was it done right?" and "was the right thing done?" are different questions | NASA, [5.3 Product Verification](https://www.nasa.gov/reference/5-3-product-verification/) and [5.4 Product Validation](https://www.nasa.gov/reference/5-4-product-validation/) | Main passages |
| A baseline is a known, agreed state to which changes are compared | NASA, [6.5 Configuration Management](https://www.nasa.gov/reference/6-5-configuration-management/) | Main passages |
| Small changes are checked better and are easier to undo | Google Engineering Practices, [Small CLs](https://github.com/google/eng-practices/blob/master/review/developer/small-cls.md) | First half |
| Write down a decision with its reason | [Architecture decision record](https://github.com/joelparkerhenderson/architecture-decision-record) | Introduction |

These sources describe good practice in large organisations. That their small versions here help one person with an AI is our assumption.

## From our own practice

These parts were worked out on several real projects, each because something had gone wrong or nearly did. They go further than the sources above, which were written for large organisations. No study stands behind them and there was no comparison group, so read them as experience, not as proof.

| What we do | What it answers |
| --- | --- |
| The way back in [RESCUE.md](RESCUE.md): freeze, copy, find what runs, close the doors, write one page | A project with many versions, where nobody could prove which one was in use |
| Three piles: take, wait, drop. Taking an idea is not taking its code | Useful ideas mixed with unsafe code |
| Three questions after "it is ready" | Reports that sounded finished and were not |
| Expected answers come from outside the project | Tests that only repeated what had been built |
| A fresh chat as a checker, without the builder's story | A builder that agreed with itself |
| Suggestions and decisions in two separate lists | Old suggestions that had quietly become "the plan" |
| One page instead of many registers; rules that changed nothing are removed | Procedures that grew faster than the project |
| Stop after three failed repairs | Long chains of repairs that broke other things |

The plain descriptions of SOP, CAPA, audit and handoff in [WORDS.md](WORDS.md) are ours too. Regulated fields define them more strictly.

## Not known

- Whether a person with no help from us gets further with Start System than without it.
- How much time it saves or costs.
- Which parts people skip. Those are the first candidates for removal.
