# Proposed pattern card: Multi AI Agent Systems with crewAI

*PROPOSED, not confirmed by the owner. Written because `pattern.md` does not exist (guide v2.6, section 2). No spec was written.*
*Lesson numbers are transcript numbers (W2). Notebook quotes name the transcript lesson they belong to.*

## The one kind of program (P1)

A program that takes a few named inputs for one job, runs a team of specialised AI agents through a set of defined tasks, passes each task's result on to the tasks that depend on it, and returns the finished outcome.

## Pattern card

**1. The work is split across several specialised agents, and each agent has its own role, goal and backstory.** No single agent does the whole job.
- Lesson 3: "you can have each agent be customized to do one single thing and do it well. You can have one agent, for example, being a researcher and another agent being a writer."
- Lesson 5: "You shouldn't rely on one agent to do it all, but instead many agents that work better together."
- Lesson 4: "When creating that instance, there are a few attributes that you really care about, namely the role, the go, and the backstory." and "agents perform better with role playing."
- Lesson 7: "think about what are the people that you would hire to get this job done? ... you're going to know exactly what should be their roles. What should be their backstories? What should be their goals?"

**2. Every piece of work is a task with a clear description and a stated expected output, and each task is assigned to an agent.**
- Lesson 4: "In the task expect at least three attributes. The description, the expected output, and the agent."
- Lesson 11: "crewAI makes sure that it's mandatory for you to share at least two attributes on every task that you create. The description and the expected outcome."
- Lesson 13: "we should be very much thinking about what are the clear descriptions and what is the clear expected output that we want to get for each and every one of them."

**3. Results move between agents: a task works from the outputs of the tasks it depends on, does not start until they are done, and the run ends with one final outcome.**
- Lesson 4: "the output of one task is going to be sent as part of the input for the next. So you really want to make sure that you get that right."
- Lesson 3: "whenever you task an agent with something this agent can also task another agent with another task. And in the end you get one single final answer."
- Lesson 16: "the resume strategy task is going to wait until both of those tasks finishes before it can actually move on and use those context in order to come up with a new strategy for your resume."
- Lesson 15 (hierarchical run): "everything that the previous agents learned, is now being sent to this new agent. And all of that is being coordinated by this crew manager"

**4. One team definition serves any instance of the job: each run takes its named inputs and puts them in place wherever the agents and tasks use them.**
- Lesson 4: "passing an input dictionary into the kickoff method. In this input we have all the variables that you interpolated throughout your tasks and agents."
- Lesson 9: "these inputs are going to be used into any place in the tasks descriptions or the agents definitions."
- Lesson 15: "Bring your stocks, the stocks that you care about. Play around with the initial capital. ... see how these agents behave differently, given the different inputs"

## Considered but left off the card

- **Tools for agents (search, scrape, file read, semantic search, custom tools; Lessons 6, 8, 9, 16).** The course's first crew (Lesson 4) used no tools and was still called "your first multi-agent system", so tools are not needed for a build to be this pattern. They belong to the recommended build, and each tool is a stage choice.
- **A failed tool call goes back to the agent instead of stopping the run (Lessons 8, 9).** The course shows this working in Lesson 9, but it only applies when tools are used, and the course says crewAI does it "by default". It belongs as a rule and test of the recommended build, not on the card.
- **Tool caching across agents (Lesson 8).** This is a framework feature for speed and rate limits, not part of what the program does.
- **Limiting each agent's or task's tools, with task tools overriding agent tools (Lessons 5, 6, 9).** This is advice on focus and a way to configure tools. It is part of the full program, not the essence.
- **Delegation and agents asking each other questions (Lessons 5, 6, 14).** Lessons 4 and 9 turn it off and their crews still count, so it is an option, not essence.
- **The QA reviewer agent (Lesson 6).** The course recommends it ("I do recommend you considering adding a QA agent") but the final crew (Lesson 16) has none. It is a possible option.
- **Sequential vs hierarchical process with a manager (Lessons 14, 15).** The course calls the switch "one single line change". It is a question for the spec. Item 3 holds under both.
- **Running independent tasks in parallel (Lessons 12, 16).** This is a feature of the final program (Lesson 16) and a candidate setting or option. Item 3 covers the waiting rule it needs.
- **Memory: short-term, long-term and entity (Lessons 5, 6, 9).** The course praises it strongly ("it can make more difference than all the other things combined"), but the final crew (Lesson 16) does not turn it on. It is an option.
- **Structured (Pydantic/JSON) output and writing results to files (Lessons 12, 16).** These are output formats of the full program. The final program writes two markdown files. They are rules of the recommended build.
- **Asking a person for feedback before a task finishes (Lesson 12).** This is an extra task feature shown once. It is a candidate option.
- **Different models for different agents, or other providers (Lessons 3, 4; Lesson 4 notebook).** This is a choice about models, not essence.
- **Prompt instructions not to make things up ("don't make up any information", Lesson 16; "Don't make assumptions", Lesson 9).** These are task wording in the recommended build, not a structural part of the pattern.
- **Framework guardrails against loops ("Guardrails prevents agents from going into 'rabbit holes'", Lesson 7 slide).** This is built-in framework behaviour that the course does not build or test. It belongs in a background note.
- **The course's example scenarios (article writing, support, outreach, event planning, trading, resume tailoring).** These are instances of the program (section 3.4), not the program itself.
