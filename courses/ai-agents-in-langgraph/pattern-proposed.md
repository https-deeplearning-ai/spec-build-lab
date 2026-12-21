# Proposed pattern card — AI Agents in LangGraph

*PROPOSED, not confirmed. Written because `pattern.md` does not exist (guide v2.9, section 2: "If the pattern card is missing, write a proposed card instead … and stop for the owner's confirmation: no spec."). No spec was written.*

*Sources: `materials/transcripts/ai-agents-in-langgraph-transcripts.md` (lesson numbers below are the transcript's), `materials/notebooks/from-repo/ai-agents-in-langgraph-context.md` (cited by transcript lesson and cell), `materials/slides/ai-agents-in-langgraph-slide-descriptions.md`. Transcript quotes are verbatim, with the file's line breaks joined.*

## The one kind of program (P1, section 3)

A program that produces a written piece on a topic the user gives (the course's example: a short essay) by passing it through separate LLM roles in a fixed, looping flow: plan, research the web, draft, critique, research again, redraft. It stops at a revision limit and saves every step, so a person can pause the run, edit it, and go back to an earlier step.

Why this one: the course's final end-to-end build is the Lesson 7 essay writer. It is the project that Lesson 1 promises ("We will build a project using LangGraph"), and it uses the graph, state, checkpointing and human-in-the-loop parts taught in Lessons 3, 5 and 6. Lessons 2–6 build a different program, a tool-calling research assistant (see "Considered but left off the card").

## Pattern card (proposed)

**1. Fixed flow with one decision point, through separate roles that share one record.**
Every run follows the same order: plan → research → draft → decide. If the run continues, the order is critique → research → draft → decide again. The only branch is the decision after each draft: finish, or go round again. Each step is its own LLM role with its own instructions (planner, researcher, writer, critic). The roles pass work to each other only through one shared record of the run: task, plan, research, draft, critique and revision count.
- L7: "So after the generation step we're either going to finish or we're going to go into this critique loop."
- L7: "So we're going to want to keep track of a bunch of different things. First, we're going to keep track of the task. This is the human input. This is what we're trying to write an essay about."
- L9: "A multi-agent architecture is when multiple different agents work on the same shared state. And so these agents could be just a prompt and a language model as they were in the writer."
- L3: "Crucially, it allows for really controlled flows."

**2. A plan is made once, before any research or drafting, and every draft follows it.**
- L7: "So first we're going to generate a plan for the essay. This is going to happen once upfront."
- L7: "We're going to follow the plan using the documents that we researched. And we're going to write the essay."
- Notebook, L7 cell 14: the writer's input is the task followed by "Here is my plan:" and the plan.

**3. Web research grounds the writing, and the research only grows.**
Before the first draft, and again after every critique, the program writes a few search queries, runs them, and adds the results to the research gathered so far. Earlier research is never dropped. Every draft is written with all the research gathered so far.
- L7: "Then based on that plan we're going to do some research. This involves calling Tavily and getting back some documents."
- L7: "Then based on that critique, we're going to do another research step with Tavily, and get another set of documents. We're going to append those to the existing set of documents"
- L4: "First, the data on this is dynamic. So we couldn't, for instance, ask about the scores from the game last night."
- Notebook, L7 cells 13, 14, 16: queries are generated as a list, each is searched, and the result contents are appended to `content`. The writer's instructions include all of `content`.

**4. Critique drives each revision.**
After a draft, if the run continues, a critic role writes a critique of that draft. The next draft is written only after that critique has been turned into new research.
- L7: "If we continue, we're going to go into a reflect node where we're going to generate a critique of the current essay."
- L7: "…go all the way back to the generate step, where we're going to once again try to write this essay."
- L1: "Reflection, which refers to iteratively improve a result, possibly with multiple LLMs critiquing and making useful suggestions to drive that type of editing cycle."

**5. The loop is bounded by a revision count kept in the record.**
Each draft adds one to the revision count. After each draft, the program compares that count with the maximum given for the run, then ends or goes round again. Every run ends.
- L7: "So revision number, which is going to keep track of the number of revisions we've made and max revisions, which is keeping track of the maximum revisions that we want to make."
- L7: "This is going to look at the revision number. And if it's greater than the number of max revisions, we're going to end. If not, we're going to go on to reflect."
- L7: "And we've only told it to do two drafts. So this is the final one. It ends after this."

**6. Every step is saved, per thread.**
The record is saved after every step under a thread id. Continuing a thread resumes it with its full history. A different thread is a separate piece of work with no shared history.
- L5: "A check pointer basically checkpoints the state after and between every node."
- L5: "That's because it doesn't have access to any history. And that's because we're using a separate thread ID."
- L7: "Now you'll notice that we have two different threads to choose from. We have thread zero which is a pizza shop, and then one which is the New England IPA topic."

**7. A person can stop, inspect, edit and rewind the run.**
The run can stop after any step the person chooses. The person can then view the current record, change a field (for example the plan), and continue from the changed record. They can also pick an earlier step's saved record and continue from there. An edit or a rewind adds a new latest record and never erases the history.
- L7: "So when we're compiling the graph, we have "interrupt after set" for each of the states. after each state it'll stop."
- L7: "you can now update the state if you hit this modify button, that will run the update state command that we had seen earlier."
- L7: "So maybe we want to go back to the beginning. So with this update state from Tab, you can go back to the original planner state."
- L6: "So when we modify the state, we actually created a new state. And that became the new state."
- L6: "It allows you to go back to a previous point in time, and by editing, it allows you to correct what it has done."

## Considered but left off the card

- **Making the program the Lessons 2–6 research assistant** (an LLM that decides each turn whether to call search and stops when it calls none). Left off because the course's final end-to-end build is the essay writer (guide 4.1). The essay writer calls search directly and does not let the LLM choose tools. The owner may offer it from another lesson.
- **LLM-chosen tool calls in a loop, ending when there are none** (L2, L3). A feature of the earlier program, not of the essay writer.
- **The from-scratch ReAct agent: text prompt with Thought/Action/PAUSE/Observation, regex parsing, max_turns** (L2). A teaching step toward the graph version.
- **Parallel and sequential tool calls in one turn** (L3). A feature of the tool-calling agent.
- **Bad tool name answered with "retry"** (L3 notebook cell 6/7 note). A guard in the tool-calling agent; no tool names in the essay writer.
- **Approval before a tool runs (interrupt before the action step)** (L6). Specific to the tool-calling agent. The general "stop after chosen steps" is in item 7.
- **Editing a pending tool call, or adding a fake tool result as if the action step wrote it** (L6). Specific to the tool-calling agent's messages.
- **Replace-by-id message merging** (L6). An implementation detail of the message list.
- **Streaming messages and tokens** (L5). Only shows what ran (guide 3.3); the L7 run streams steps only for visibility.
- **Agentic search versus regular search plus scraping, and how a search tool works inside** (L4). This is about which search tool to use, not the program's behavior. Item 3 keeps the behavior: research returns content the writer can use.
- **Specific parts: Tavily, OpenAI models, an in-memory SQLite checkpointer, Gradio** (L3–L7). Implementations, not behavior.
- **The GUI's tabs, the last-node and step-count fields, the thread drop-down** (L7 helper). Features of the full program. The steering they give is item 7.
- **Values: 3 queries max (2 for critique research in the GUI), 2 search results per query, 5- vs 3-paragraph essay, max revisions 2, starting revision 1 vs 0, temperature 0** (L7 notebook and helper). Settings (guide 4.3).
- **Structured output for the query list** (L7). How the queries are obtained; item 3 keeps the behavior.
- **Prompt templates and the prompt hub; graph drawing** (L3). Background, or viewing only.
- **Multi-agent with a router, supervisor, flow engineering, plan-and-execute, Language Agent Tree Search** (L9). Named, not built.
- **LangSmith, LangServe, docs and resources** (L8). Not part of the program.

## Notes for the owner (not card items)

- **The writer never receives the critique or the previous draft.** The writer prompt says "If the user provides critique, respond with a revised version of your previous attempts" (L7 notebook cell 6; helper). Yet the writing step passes only task, plan and research (cell 14; helper `generation_node`). The transcript describes critique feeding only new research. Item 4 is therefore worded as "critique → new research → redraft", not "the writer revises against the critique". Guide 4.1 (keep an apparent bug and note it) will apply at spec time.
- **What the first research step is based on.** L7 narration says "based on that plan we're going to do some research". The code and the later narration generate the first queries from the task: "And so for this part, we're generating the queries based on the task." (cell 13). Item 3 does not say which, so both readings fit.
- **The revision count starts at different values.** The notebook run starts it at 1 with max 2, which gives two drafts. The GUI starts it at 0 with max 2, which gives three drafts. Item 5 states only that the run is bounded; the start value is a setting.
