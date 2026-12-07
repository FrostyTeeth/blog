# Most of Your AI Project Is a Script

*2026-12-07 — AI, automation, scripting, engineering, implementation*

When I ran an example engineering firm's work through the decision tree in [Where AI Actually Fits in Your Workflow](/blog/which-ai-for-which-problem), most of the steps left at the second question, "Would fixed rules handle it?" Those steps don't need an AI model at all. They need a script.

That can sound like a letdown if you were hoping to tell your board you've rolled out AI. The AI is still there, one step earlier, in how the script gets built. AI coding tools have changed what a script costs to write, and I'd expect that to be where most firms see their first real return.

## Why Scripts Are the Foundation of AI

A script is a set of rules, and a computer follows them the same way every time. Give it the same input and you get the same output, so you can test it once and rely on it after that. When it's wrong, it's wrong the same way every time, and a fix stays fixed.

That predictability is worth a lot at a firm where a licensed engineer's stamp is on the line. Nobody has to check every result a script produces the way they'd check an LLM's draft, and it doesn't cost anything extra each time it runs.

## Where the Hours Actually Go

The three processes that scored highest at the example firm were coordinating between disciplines, writing field reports, and managing change orders. Each one has a scriptable layer:

- **Field reports:** fill the template, number the report, and send it to the right distribution list.
- **Change orders:** log each one, number it, tally the quantities against the agreed rates, and track its status until it closes.
- **Coordination:** check the disciplines' models against each other for design conflicts, which coordination software has done for years.

None of it is glamorous. It's the retyping, the copying between systems, and the checking that a number in one place matches the number in another, and it adds up across every project the firm runs.

So why isn't it scripted already? Writing a script used to need a developer, and a developer's time went to bigger projects. A script that saved an inspector a few minutes per report never made the list.

## How AI Makes It Cheap to Build

AI coding tools such as Claude Code, Cursor, and GitHub Copilot help at every stage of building a script, and I use them for all of it.

### Getting the Rules Right First

Before any code, the hard part is getting the rules right. I describe the process to an AI tool, give it the procedure or the template, and ask it to list the rules and the cases those rules don't cover. What happens when a change order has no agreed rate, or the distribution list changes halfway through a project? Those questions come up early, while they're cheap to answer, instead of after the script is running.

### A Working Version the Same Day

A working version of a small script can exist the same day someone asks for it. That changes the conversation with the people who'll use it. Instead of reviewing a requirements document, the inspector gets something to try and tells you what's wrong with it, which is a far easier thing to ask of a busy person.

### Development

The tool writes most of the code. I direct it, read what it writes, and test it against real examples. That changes which scripts are worth writing, because the small ones that never made a developer's list are now cheap enough to build.

### Catching What the First Tool Missed

AI tools review code as well as write it. I have one review what another wrote, looking for missed cases, errors, and anything that would break when next year's template changes. A person still reads the final version, because a script runs thousands of times without anyone checking each result, so the one review it gets before it runs has to be a good one.

### Software You Already Own

Most firms already own software that works but is written in a language their newer systems can't work with, so it sits off to the side and someone retypes its output into the next system.

AI tools can now convert a piece of software from one language to another so it's compatible with the software around it. This is a recent development, and it changes how scripting gets done. Rewriting a working tool in another language used to be a project few firms could justify. Now its rules, which took years to get right, can carry over into a version that connects to everything else.

The old version also gives you a way to check the new one. Feed both the same inputs, and the outputs should match.

## Running It from Tools Your Team Already Uses

Once a script exists, it doesn't have to sit behind a button someone has to go and find. The Model Context Protocol, or MCP, is an open standard for connecting AI chat tools like Claude and ChatGPT to other software. Wrap a script as an MCP tool and a chat agent can run it.

So the contract administrator can type "log a change order for the extra rebar on level 3 and tally it against the agreed rates" into the firm's chat assistant. The agent reads the request, pulls out the details, and calls the change order script. The script logs it, numbers it, and does the arithmetic the same way it always does, and the agent reports back what was done. A well-built tool can also ask the person to confirm before it writes anything.

That split keeps each side doing what it's good at. The LLM handles the messy part, understanding a request written the way people actually write, and the script handles the part that has to be right. The agent never does the arithmetic itself, so a confident wrong paragraph can't turn into a wrong number on a change order.

## Proven Methods, Lower Risk

The other thing to understand is that all of this is still software engineering, and that's good news, because software engineering is a mature discipline with standard ways of working. Version control tracks every change to a script. Automated tests catch one that has stopped doing its job, and review and release steps keep an untested change away from live work.

You also have options at every level. Open-source libraries already handle most of what a script needs to do, like reading a spreadsheet, filling in a PDF, or talking to your project management system, so nobody writes those parts from scratch. There are established ways to organize the work, whether that's one developer on staff or a small team. And there are vendors who will build it, host it, or sell you a product that already does it.

For a manager, that makes scripting the low-risk end of AI adoption. Nobody is asking you to bet on an experimental technology. You're buying a well-understood kind of work that AI tools have made faster and cheaper.

## Your Experts Stay in the Loop

Someone has to own the rules. An AI tool can draft them from the procedure, but the contract administrator knows which rate applies when the contract is unclear, and the inspector knows which distribution list the owner actually reads. The person who owns the process signs off on the rules, and someone who can read code signs off on the script.

That second sign-off is the expertise a firm either builds or brings in. AI coding tools make the work faster, but they don't decide whether the script is right.

## Where to Start

1. Take the steps that left the decision tree at the second question, and write down who does each one and how often.
2. Pick the one that runs most often.
3. Have the person who does it describe the rules, and use an AI tool to turn that description into a list of rules and the cases they miss.
4. Build a prototype and let that person try to break it.
5. Review it, test it, and run it beside the manual process until the results match.
6. Once people trust it, wrap it as an MCP tool so they can run it from the chat assistant they already use.

Scripts also prepare the ground for the AI that comes later. A custom-trained model needs clean, consistent data to learn from, and an LLM needs organized documents to search. Without that preparation, a model trains on whatever each person happened to type into whatever system they happened to use, and the results show it.

What a script prepares depends on what the AI will work with:

- **Text:** correspondence, field notes, contract clauses, and reports. A script can file each document in a standard location, name it consistently, and tag it with the project, discipline, and date. That gives an LLM a library it can actually search, instead of a folder of files named "Final_v3_revised."
- **Images:** site photos, drawing markups, and as-builts. A script can rename them with the date and location they were taken, strip or attach metadata, and sort them by project and area. Metadata is the information stored alongside an image, such as when, where, and by whom it was taken, as opposed to what's in the image itself. A script can also measure sharpness and flag a blurry site photo before the inspector leaves, while there's still a chance to retake it. What a script can't do is understand what's in the image, such as recognizing that a crack in concrete is structural. That's a trained model's job, and it still needs the script to have put the right images in front of it.
- **Structured data:** costs, quantities, schedule dates, and sensor readings. A script can enforce the same format across projects, flag values outside a reasonable range, and fill in fields that one project manager records and another skips. A custom-trained model that predicts cost overruns is only as good as the cost records it learned from.

Part 2 covers the steps where the rules are too many or too fuzzy to write down, and the firm's own history has to supply them through a custom-trained model. Part 3 covers the steps where an LLM finds the documents and writes the drafts. Both depend on the scripts from this post doing their job first.
