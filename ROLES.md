# Roles: who decides, who builds, who checks

A role is a job, not a person. When you work alone with an AI, you still have all these jobs; you only need to know which one you are doing right now. Most trouble starts when two of them quietly become one.

## The four you always have

| Role | The question it answers | Who |
| --- | --- | --- |
| **Owner** | Do we want this, and do we accept the result? | You. Always one person |
| **Product manager** | Whose problem is it, and what comes first? | You, with help from the AI |
| **Builder** | How do we make it? | Usually the AI |
| **Checker** | Is it true that it works? | Not the one who built it |

**Owner.** You do not need to understand the code. You need to say what must stay true in the real world, accept or refuse, and live with the result. The AI cannot take this over, because it does not carry the consequences.

**Product manager.** Keeps the list short and in order. The hardest and most useful word is "later".

**Builder.** Free to choose how, not free to choose what. A builder who also decides that the work is good enough is marking their own homework.

**Checker.** Looks for what is wrong and does not repair it at the same moment. If you have no second person, open a **new chat**, give it the result and your examples but not the builder's story, and ask: *"Try to show that this does not work."* Better than nothing, but not independent: the same kind of AI can make the same mistake twice. For anything serious, ask a human who knows the field.

## Add these only when you need them

| Role | You need it when | What it brings |
| --- | --- | --- |
| **Principal investigator** | You make a scientific or medical claim | A named person who answers for the question, the method and the honesty of the result |
| **Subject expert** | Being wrong matters and you cannot tell | Knows what "right" looks like in the field |
| **Security reviewer** | Money, passwords or other people's data | Tries to break in before others do |
| **Keeper of the page** | More than one person or chat works on it | Keeps the project page true, decides nothing |
| **Editor** | You publish | Checks that the words promise no more than the thing does |

In research the owner and the principal investigator are often one person. They still answer different questions: "do we want it?" and "is it true?"

## One line per task

| Task | Does it | Decides | Is asked | Is told |
| --- | --- | --- | --- | --- |
| *Add online booking* | *AI* | *Me* | *Shop assistant* | *Regular customers* |

Exactly one name under **Decides**. This is a small version of what project managers call a RACI table.

## Giving a role to an AI

A name and a personality are not needed. Four lines are:

```text
Your job: [one job].
You may: [what it can do without asking].
You may not: [accept the work, publish, spend, delete, ...].
When you are done, give me: [the result, the proof, what was not checked].
```

More AI helpers do not mean more independent opinions. Begin with one builder and one fresh checker.

## Signs that roles got mixed up

- The AI writes "approved" and you do not remember approving anything.
- The test was written by the builder, after the build, from the build.
- A suggestion from last week is now called "the plan".
- You are asked to choose between two technical options you do not understand. Ask back: *"What happens in real life with each, and which can we undo?"*
