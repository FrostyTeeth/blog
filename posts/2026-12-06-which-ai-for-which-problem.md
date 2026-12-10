# Where AI Actually Fits in Your Workflow

*2026-12-06 — AI, strategy, decision-tree, engineering, implementation*

![Where AI Actually Fits in Your Workflow](../images/which-ai-for-which-problem/featured.webp)

You might have some idea how AI tools fit into your own work, but deciding where they fit within the organization is a different problem entirely.

I’ve implemented AI in my organization’s workflow and learned what works and what doesn’t. Here’s what I’d recommend.

## Three Kinds of Automation

Most of what gets called AI in a business is one of three kinds of automation.

The first is scripting. A script is a set of rules, and a computer follows them the same way every time. It doesn’t use any AI, and it’s often the right answer anyway.

The second is the custom-trained model, which is what people usually mean by machine learning. It’s a specialized tool for one narrow job, and it’s usually predictive, estimating what comes next or flagging what doesn’t fit the pattern. It can’t do much until that history exists.

The third is the large language model, or LLM, the kind behind ChatGPT and Claude. An LLM arrives already trained, so it needs instructions and documents from you, but no training of its own. It can read, search, summarize, and draft, and it can offer ideas and do research before you know what you want.

The three fail differently. A script is wrong the same way every time, a custom-trained model is wrong a measurable share of the time, and an LLM can be wrong in a confident paragraph, so someone has to check its work. Most tasks need more than one of the three, which is why the first move is to break a task into steps.

## An Example Engineering Firm

The firm I’ll use as an example is a composite, organized the way most consulting engineering companies are.

The firm runs as a matrix. Civil, structural, mechanical, and electrical engineers each belong to a discipline, every project borrows people from several, and principals sell the work and own the client relationships. A coordinator keeps the disciplines’ models lined up with each other. On the construction side, site inspectors and contract administrators work with the contractor. Most people are specialists in something narrow, and a lot of time goes into the work that connects one specialist to another.

People at a firm like this are often hesitant about AI, and I think their reasons are sound. A licensed engineer is personally accountable for whatever they stamp and can’t hand that to a tool. The firm also bills by the hour, so a tool that does four billable hours of work in 20 minutes is exciting and threatening at once.

## How to Pick the First Problem

A firm like this runs dozens of processes. I’d score each one on four tests, which are how much staff time it takes, how much accuracy it needs, how tight the turnaround is, and how orderly its records are. At a firm like this I’d expect three processes to score near the top: coordinating between disciplines, writing field reports from site inspections, and managing change orders and claims. They take a lot of staff time. A mistake in any of them can cost money on site, and a contractor or a crew is often waiting on the answer.

The orderly records make the other tests safe to act on. Time, accuracy, and turnaround tell you where automation would be valuable, and documentation tells you where you can trust it, because a reviewer can hold a tool’s output against the drawing, the contract, or last week’s report.

The three are also links in one chain. A design conflict that coordination misses turns up on site and goes into a field report, and one that makes it to construction ends up as a change order.

## The Decision Tree

The tree below starts by breaking a task into steps, then sorts one step at a time with five questions.

```mermaid
flowchart TD
  accTitle: Decision tree for one step of a task
  accDescr: Break a task into steps, then five questions route each step to exploring with an LLM, a script, AI preparing while a person decides, a custom-trained model or an LLM, and finally a small pilot or not ready yet.
  S["Break the task into steps"]:::plain
  Q1["1. Do you know what a good result looks like?"]:::plain
  Q2["2. Would fixed rules handle it?"]:::plain
  Q3["3. Costly to undo, or needs a licensed signature?"]:::plain
  Q4["4. What goes in?"]:::plain
  Q5["5. Enough past examples, and a quick way to check?"]:::plain
  E1["Explore with an LLM<br/>You judge, then bring the step back"]:::blue
  G1["Script it<br/>AI can help write it"]:::success
  R2["AI prepares,<br/>a person decides"]:::blue
  T3["Documents and email:<br/>an LLM"]:::plain
  T1["Images, geometry, numbers:<br/>a custom-trained model"]:::plain
  R3["Not ready<br/>Collect examples first"]:::danger
  G2["Run a small pilot"]:::success

  S --> Q1
  Q1 -- yes --> Q2
  Q1 -- no --> E1
  Q2 -- no --> Q3
  Q2 -- yes --> G1
  Q3 -- no --> Q4
  Q3 -- yes --> R2
  Q4 --> T3 & T1
  T3 & T1 --> Q5
  Q5 -- no --> R3
  Q5 -- yes --> G2
```

A green box means you can go ahead, with a script or a small pilot. A blue box means AI prepares or explores and a person makes the decision. The one red box means the step isn’t ready, and the firm has examples to collect before it buys any software.

1. **Do you know what a good result for this step looks like?** If you don’t, the step isn’t ready to automate, but an LLM can still help you explore it, offering ideas, research, and rough drafts that you judge. Once you can say what good looks like, bring the step back to the top.
2. **Would fixed rules handle it?** Then script it. AI is still useful here, because it can write the script and find the documents the script needs.
3. **Is a wrong answer costly to undo, or does it need a licensed signature?** Then AI gathers the material and a qualified person makes the decision. The tool doesn’t propose the answer.
4. **What goes in?** Documents and email point to an LLM. Images, building geometry, sensor readings, and numeric history point to a custom-trained model.
5. **Do you have enough past examples, and can someone check an answer quickly?** A custom-trained model needs the examples, and either kind of AI needs the quick check. If a person takes as long to check an answer as to produce it, the tool hasn’t saved anything.

## Three Processes Through the Tree

### Coordinating Between Disciplines

Say the mechanical team has drawn a duct through a structural beam. Finding that design conflict is a rules problem, and coordination software has handled it for years, so the step leaves the tree at Question 2. The coordinator’s time goes into what comes after. A check on a real building can return hundreds of design conflicts, many of them trivial, and the coordinator has to pick out the ones that matter and work out which discipline changes its design. That sorting is a judgment about geometry, which makes it a candidate for a custom-trained model at Question 4. It passes Question 5 only if the firm has kept a record of how the coordinator ruled on past conflicts, because those rulings are what the model learns from. The check is quick, since the coordinator can open that spot in the building model.

### Field Reports

A script can handle the routine parts of a field report, like the template, the numbering, and the distribution list. What slows the inspector down is finding the drawing revision that applies, the previous report on that area, and the photos, then turning rough notes into instructions a contractor can act on. An LLM can find those documents and draft the report, which puts the step at Question 4. I’d place it there and not at Question 3 because the inspector made the judgment on site, and the draft restates their notes. The inspector still reads it before sending it, and that check is quick enough to pass Question 5 because the report sits beside the drawings it refers to.

### Change Orders

A script can log a change order, number it, tally the quantities against the agreed rates, and track its status. The slow part for the contract administrator is building the case, which means finding the contract clauses that decide who pays and assembling the drawings, reports, and correspondence that show who knew what and when. An LLM can find that material and put it in order. The decision itself lands at Question 3, because money and contract rights are at stake, so the contract administrator makes the recommendation and answers for it.

| Step | Where it lands | Who or what does it |
| --- | --- | --- |
| Detect design conflicts between models | Question 2 | A script, with AI helping write the rules |
| Sort the design conflicts that matter from the noise | Question 4 | A custom-trained model suggests, the coordinator confirms |
| Fill the field report template | Question 2 | A script |
| Find the drawings and draft the report | Question 4 | An LLM, checked by the inspector |
| Log and tally the change order | Question 2 | A script |
| Assemble the contract and correspondence trail | Question 4 | An LLM |
| Decide who pays and recommend a price | Question 3 | The contract administrator, with the file AI prepared |

The right-hand column shows the same pattern in all three processes. A script does the rule-based steps, an LLM finds the documents and writes the drafts, and a person makes the call. The custom-trained model gets one job out of seven, and only if the firm has the history to train it.

## What Should Wait

Some of the firm’s problems don’t pass the tree yet. Forecasting which projects will run over budget sounds like an obvious job for a custom-trained model, but at a firm like this it would likely fail Question 5, because each project has recorded its costs differently. That one waits until every project records costs the same way.

Capturing lessons learned stops earlier, at Question 1, because nobody can say what a good lesson looks like. It isn’t ready to automate, but it’s ready to explore. An LLM can read the notes from a few finished projects and draft some candidate lessons, and the senior people can argue over which ones are useful. When they agree, the step goes back to the top of the tree.

## How to Iterate

Start with one process. Field reports are a good first choice because inspectors write them often, the reports follow a template, and a reviewer can check one quickly. Before changing anything, write down how long a report takes today and how often it comes back with corrections.

Run the tool in shadow first, which means the inspector writes the report as usual, the model drafts its own version alongside, and a reviewer compares the two. Nothing the model writes goes to the contractor yet. Each week, sort the differences by cause. Either the tool was wrong, the inspector was wrong, or the task was never clearly defined. I’d expect the undefined-task group to be the biggest, and it sends you back to Question 1.

Then give the model more of the work a step at a time, and take each step only when the results from the one before support it.

## Next Steps

1. List your processes and score each one on time, accuracy, turnaround, and whether it has documentation you can check a tool’s output against.
2. Take the top three and break each one into steps.
3. Run every step through the tree, and expect many of them to leave at Question 2.
4. Script the rule-based steps first, and use AI to help write the code. [Your AI Project Starts with a Script](https://steve-glen.com/blog/most-of-your-ai-project-is-a-script) covers how.
5. Pilot one AI step the way the section above describes.
6. Pick one step that isn’t ready. If nobody can say what a good result looks like, explore it with an LLM, and if the past examples are missing, start capturing them.

## What Success Looks Like

The firm is succeeding when it catches a design conflict in the office more often than on site, and on site more often than in a change order. The coordinator spends the morning on the handful of conflicts that matter, the inspector sends the field report the same afternoon, and the contract administrator builds a change order file quickly because an LLM has already found the documents.

The other measure of success is that the stamp hasn’t moved. The engineer still signs the drawings, the contract administrator still makes the recommendation, and the tools around them have taken over the searching and the retyping.

The tree doesn’t settle the billing question, but it does show which hours are at stake, and they’re mostly the searching and retyping hours.

## Sources

- [Practice Bulletin No. 5: Coordinating Licensed Professional, Professional Engineers Ontario, January 2021](https://www.peo.on.ca/sites/default/files/2021-02/CoordinatingLicensedProfessional.pdf)
- [Practice Advisory 4.1 iv: Building Information Modelling, Delivery Planning, Ontario Association of Architects, November 2022](https://oaa.on.ca/knowledge-and-resources/practice-advisory-knowledge-base/practice-advisory-knowledge-base-detail/4-1-iv-Building-Information-Modelling--Delivery-Planning)
