# Proposed pattern card — Agent Memory: Building Memory-Aware Agents

*PROPOSED, awaiting owner confirmation (guide v2, section 2: no pattern card exists, so no spec is written). Lesson numbers follow the transcripts (W2). Inputs read: transcripts, notebooks context file, helper.py, requirements.txt. Slide images were not read.*

## The one kind of program (P1)

A tool-using agent that keeps its memory, split into separate kinds, in persistent storage outside the model: before every turn it loads the memory relevant to the request into a context window divided into labelled memory sections, during the turn it can call memory operations as tools, and after the turn it writes the exchange back, so it continues across turns and sessions.

## Pattern card

**1. Memory lives outside the model and survives the session.** What the agent learns in one turn or session is stored in persistent storage and is available to later turns and new sessions; nothing depends on the model or the process remembering it.
- L1: "You need memory engineering, treating long-term memory as first-class infrastructure, external to the model, persistent and structured."
- L2: "Turn 1 and 2 in a Memory-Augmented Agent would have been stored in an external memory source such as a database."
- L2: "The agent will also have no context awareness across sessions, meaning if a user was to interact with an agent and then leave and come back or start a new session, the information as to the user would be lost" (the stateless failure this prevents).

**2. Memory is kept as separate kinds, each in its own store, and goes beyond the chat log.** Conversation history is one store; at least one other kind of memory (for example knowledge, past workflows, entities or summaries) is kept in a store of its own, and each store is read and written through its own operations.
- L2: "you'd have your semantic memory, your procedural memory, or episodic memory, which can be conversational memory, as tables represented in a database. A memory manager could then be used to abstract away the methods and program used to read, write, update and delete data from these tables."
- L2: "Agents need structured, queryable knowledge, not just chat logs. ... Therefore, we need to expand and go beyond conversational memory"
- L3: "By adding an explicit memory type allocation to our AI agent, we're able to move into a fully memory augmented agent."

**3. Before the model reasons, memory is read automatically, and only what is relevant.** On every turn, before the first model call, the program (not the model) assembles the context from the memory stores: the current thread's recent conversation, and from the other stores the items most relevant to the request, not their whole contents.
- L6: "At a start condition, when we are about to enter the Agent Loop, we typically would have memory operations that read from memory. This is because we're assembling context for our LLMs."
- L3: "deterministic, which means that we are executing the memory operations programmatically. ... will be executed regardless of any situations and will be executed based on a fixed schedule or predefined conditions."
- L2: "we reduce the amount of information we have to pass into the context window and only pass in one that are relevant to the interaction that have been stored in an external memory store."

**4. Every exchange is written back automatically, in time order, per conversation.** The user's message and the agent's final answer are each stored with their role, their conversation (thread) and a timestamp, whatever the model does; conversation memory is read back in time order for that thread.
- L6: "Next, we'll write the conversational memory, the query, the role, and the thread_id." ... "And finally, we'll write_conversational_memory the final answer and the role of the assistant."
- L2: "In conversational memory, we have very specific attributes. We have a timestamp ... We have the user and the assistant message ... Ideally, conversational memory will be time-ordered"

**5. The agent is aware of its memory.** The context window is divided into labelled sections, one per kind of memory, and the model is told which memory kinds it has, what each one holds and how to use it.
- L3: "The first one is giving the AI agent an awareness of the memory stores via the system prompt. ... And the final step to move into a Memory Aware Agent is by segmenting the context window into portions or partitions allocated for specific memory types"
- L6: "this becomes even more memory aware as we tell the LLM the type of memory it has, how the context window is partitioned, and mention the different types of memory that we've created access to."

**6. Some memory operations are the agent's own choice.** Besides the automatic reads and writes, at least one memory operation is offered to the model as a tool that it decides when to call.
- L3: "The second is giving memory operations as tools to the AI agent so that the AI agent could store, retrieve, read, and forget memory at its own discretion."
- L3: "Agent Triggered. This is where the memory operations are provided to the agent as its tools, and the agent can decide as to when and where to use these memory operations."

**7. Shrinking the context never silently loses memory.** Whatever is taken out of the context window to save space (older conversation turns, oversized tool output) stays in storage under an identifier the agent can see, and can be brought back in full.
- L5: "we will just transfer it into the database and use the database as an external addition to the large language model, so that whenever the large language model needs more information about it, can just go into the database and access this information. ... put it with an ID into the database, and then let the large language model know that this information is available"
- L6: "it expands a summary of the ID that it has in its summary memory. And now it has information as to the actual summary or the uncompressed form of the summary that was generated."
- L6: "one of the memory operation we're going to conduct is to move some of the tool logs outside of the agent loop and into the database. This is context offloading."

## Considered but left off the card

- **The course's seven memory stores (conversation, knowledge base, workflow, toolbox, entity, summary, tool log).** The specific set is the full program; item 2 keeps only "separate kinds, beyond the chat log".
- **Semantic tool retrieval (toolbox memory, L4).** A feature of the full program for agents with many tools; a build with few tools is still this pattern.
- **LLM-enhanced tool descriptions before embedding (L4).** An improvement to tool retrieval, which is itself a feature.
- **Summarizing at 80% context usage, the 4-characters-per-token estimate, the 256000-token limit, k=5 tools, 10 iterations, 3000-character tool-output cut, 10 conversation rows.** Settings (guide 4.3), not essence.
- **Summarization as the compression method (L5).** One way to shrink context; the course calls it lossy. Item 7 keeps the essence (nothing is lost) whatever the method.
- **Workflow memory written after each run, entity extraction (L5, L6).** Particular memory kinds of the full program; covered generally by item 2.
- **Oracle AI Database, vector stores, cosine distance, hybrid search, the sentence-transformers embedding model, OpenAI models.** Implementation, not behavior.
- **Research-assistant domain, arXiv and Tavily tools, the MemGPT demo questions.** The course's example instance, not the program.
- **Markdown headings and the "what this memory is / how to leverage it" wording.** One way to satisfy item 5.
- **Conflict priority (current question over latest conversation over knowledge base over older summaries) and the fallback answer when the iteration limit is hit.** Rules of the recommended build, not what makes it this pattern.
- **Semantic cache, reranking, graph traversal, fine-tuning, memory decay.** Mentioned in L2, L3 or the notebooks but never built.
