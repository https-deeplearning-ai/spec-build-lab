# Proposed pattern card — Evaluating AI Agents

*Proposed by the spec generator under guide v2.9 because `pattern.md` does not exist. Not confirmed by the owner. No spec was written.*

## The one kind of program (P1)

A program that runs a tool-using agent (a router that picks among skills) over a fixed set of test questions, records every step of each run, scores the router's decisions, each skill's output and the path taken with separate evaluators, and shows the scores per agent version so that changes can be compared.

## Pattern card

Lesson numbers follow the transcripts. Notebook quotes name the lab's transcript lesson.

**1. The agent is judged part by part, not only by its final answer.** The router's choice of tool, the arguments it passes to that tool, and each skill's output each get their own evaluator, so a failure points to the part that caused it.
- Lesson 1: "You'll then learn how to evaluate each tool in your agent workflow using different types of evaluators. You also evaluate if the router chooses the right tool based on the user's query, and if it extracts the right parameters to execute the tool"
- Lesson 2: "you need to evaluate not just the LLMs raw output, but also how the agent decides on each action along the way."
- Lesson 7: "Routers are typically evaluated in two different ways. First, you'll evaluate the function calling choice [...] The second kind of thing that gets evaluated in routers is typically the parameter extraction."
- Lesson 8: "So at this point, you now have at least one evaluator set up for each main part of your agent."

**2. Every run leaves a record of its steps, and the evaluators score that record.** For each run the record holds the question, each router decision, each tool call with its arguments and result, the final answer and the number of steps; evaluators read the parts they judge from it.
- Lesson 5: "these traces will become the bedrock that is used to run evaluation."
- Lesson 8: "the pattern of evaluation in Phoenix typically involves exporting spans from your Phoenix instance, either using LLM as-a-Judge or a code-based eval to add labels to each row of those spans"
- Lesson 12 (notebook, Lab 5): the task's output "is a dictionary that organizes the messages into these keys: "tool_calls", "tool_responses", "final_output", "unchanged_messages" and "path_length"."

**3. The path the agent takes is measured, not only what it outputs.** Similar questions are run through the agent, the steps of each run are counted, and each run is compared with the shortest path seen for that kind of question.
- Lesson 1: "you can also evaluate the path taken by the agent to ensure it doesn't get stuck in a loop or repeat steps unnecessarily."
- Lesson 9: "Convergence as a measurement for how closely your agent follows an optimal path for a given query."
- Lesson 9: "you run each of these queries through your agent and record the number of steps taken for each of those queries, and then find the length of the optimal path taken. In this case, that's the minimum number of steps that your agent took"

**4. One fixed set of test cases is run through every version of the agent, and the scores are compared side by side.** A change to the agent (a prompt, a tool description, the model, the logic) is judged by re-running the same test set through all the evaluators and comparing the new version's scores with the old one's.
- Lesson 2: "you want a consistent set of tests covering different user cases that get run every time you make a change."
- Lesson 11: "Those evaluators will give you a set of scores that you can then use to compare the different iterations of your agent on an apples to apples basis."
- Lesson 12: "you might want actually change this experiment name to say V2 [...] And then you can run that experiment again and you'll get a comparable line."

## Considered but left off the card

- **LLM judges answer with a fixed label (correct/incorrect, clear/unclear), never a number score** (Lesson 7): the course says never to use open scores, so it becomes a rule and a test of every LLM judge, not the essence of the pattern.
- **Which evaluator type each part gets (code check against an expected value, or LLM judge)** (Lessons 7, 12): the course says either works for SQL and argues the trade-off, so it is a choice, not the essence.
- **Tracing to a viewer (Phoenix, OpenTelemetry spans, projects, UI)** (Lessons 5, 6): a tool that shows what ran; section 3 says it is not a stage. Item 2 keeps only the step record the evaluators need.
- **Convergence score details (0 to 1, only completed runs count, misses a step every run takes)** (Lesson 9): rules and background notes of the path evaluator in item 3, not separate essence.
- **The sales-data agent itself (three tools: SQL lookup, analysis, two-step chart code; DuckDB over a parquet file; error checks in tools; generated code not run by the agent)** (Lessons 3, 4): the course's example instance and features of the full program.
- **Conversation memory / message list passed back to the router** (Lesson 3): how the course's agent works; a feature of the full program.
- **Router built as an LLM with function calling, many tools per step allowed** (Lessons 3, 9): an architecture choice the course names as such; a candidate question, not essence.
- **Suppressing tracing of judge calls** (Lesson 8): an implementation detail so judge calls do not count as agent steps.
- **Several runs per experiment for significance** (Lesson 12): advice; a setting at most.
- **Prompt playground** (Lesson 12, optional part): a UI alternative for trying prompts; not a stage.
- **Human annotations and end-user feedback** (Lessons 7, 14): named as a technique but not built; an option at most.
- **Evaluating the LLM judge against ground truth ("judge the judge")** (Lesson 13, slides-only lesson, no lab): another lesson's part; it would only change the program if the owner offers it.
- **Production monitoring, golden datasets, CI/CD gates, self-improving agent** (Lesson 14): another lesson, concepts only, no code.
