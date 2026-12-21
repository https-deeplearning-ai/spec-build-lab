# Proposed pattern card: LangChain for LLM Application Development

*PROPOSED, not yet confirmed by the owner. No spec has been written (guide v2, section 2: a missing pattern card means you write a proposed card and stop).*
*Lesson numbers follow the transcript headers (W2): Lesson 1 Introduction, 2 Models, Prompts and parsers, 3 Memory, 4 Chains, 5 Question and Answer, 6 Evaluation, 7 Agents, 8 Conclusion.*

## The one kind of program (P1, section 3)

A program that answers a person's plain-language questions about their own collection of documents: it finds the few pieces of the collection that mean the most like the question, and has a language model write the answer from those pieces only.

(Why this one: the course surveys several components. Lesson 5 is the one place they come together into a whole program. Lesson 6 evaluates that same program ("we're going to use the document question answering chain from the previous lesson"), and Lesson 8 names it among what the course built. The pieces from the other lessons (prompts, parsers, memory, chains, agents) either feed into this program or are a different kind of program.)

## Pattern card

**1. Before any question is asked, the documents are indexed by meaning.** Each document is broken into pieces when it is too big to pass whole. Each piece gets a numeric representation of what it means, and that representation is stored next to the piece's original text, so pieces with similar meaning can be found later.
- L5: "The way that we create this vector database is we populate it with chunks of text coming from incoming documents. When we get a big incoming document, we're first going to break it up into smaller chunks. ... We then create an embedding for each of these chunks, and then we store those in a vector database. That's what happens when we create the index."
- L5: "Embeddings create numerical representations for pieces of text. This numerical representation captures the semantic meaning of the piece of text ... Pieces of text with similar content will have similar vectors."
- Slide `question_and_answer_3` (covered in the L5 narration): "create": chunks → embed → Vector Database holding "embedding vector" plus "original chunks".

**2. For each question, the program retrieves only the few stored pieces most similar in meaning to the question, not the whole collection.**
- L5: "When a query comes in, we first create an embedding for that query. We then compare it to all the vectors in the vector database, and we pick the n most similar."
- L5: "Language models can only inspect a few thousand words at a time. So if we have really large documents, how can we get the language model to answer questions about everything that's in there? This is where embeddings and vector stores come into play."
- L5: "we may not be able to pass the whole document to the language model. So we want to create these small chunks so we can only pass the most relevant ones to the language model."
- Slide `question_and_answer_4` (covered in the L5 narration): "Compare all entries" → "Pick the n most similar" → "The returned values can now fit in the LLM context".

**3. The answer is written by a language model from the question plus the retrieved pieces, so it rests on the person's documents rather than on what the model already knows.**
- L5: "These are then returned, and we can pass those in the prompt to the language model to get back a final answer."
- L5: "This is really powerful because it starts to combine these language models with data that they weren't originally trained on."
- L5: "we're going to create a retrieval QA chain. This does retrieval and then does question answering over the retrieved documents."

**4. When the retrieved pieces do not contain the answer, the program says it does not know instead of making one up.**
- L6 (the prompt the course's question-answering chain uses, revealed with debug output): "Use the following pieces of context to answer the user's question. If you don't know the answer, just say that you don't know, don't try to make up an answer."
- Note for the owner: this item is supported only by the library's built-in prompt as shown in L6. The instructor never states it as a principle. Keep it on the card, or demote it to a rule of the recommended build?

## Considered but left off the card

- **Evaluation with question/answer pairs graded by a model (L6).** A stage of the full program, not its essence: a build without it is still a document question-answering program. It belongs to the recommended build's rules, and a learner could choose to leave it out.
- **Seeing what goes in and out of each step (L6 debug mode, evaluation platform).** Developer tooling, not program behavior.
- **How the retrieved pieces are combined: stuff, map_reduce, refine, map_rerank (L5).** These are options for the answer stage. Every one of them still answers from retrieved pieces (items 2 and 3).
- **Always splitting into chunks.** The course skipped it for short rows ("Because these documents are already so small, we actually don't need to do any chunking here", L5). Item 1 says "when too big", and chunk size is a setting.
- **The in-memory vector store, the embedding provider, the CSV loader, the one-line index versus step-by-step (L5).** These are implementation. The instructor says the store and the embedding can be swapped ("we can also swap out the vector store here for a different type of vector store").
- **Retriever as a generic interface (L5).** A design note ("any method that takes in a query and returns documents"). It describes code structure, not behavior.
- **Product-catalog data and the "table in markdown" answer format (L5).** The course's example instance and one sample query, not the program.
- **Temperature 0 (L2, L5, L6).** A setting.
- **Conversation memory (L3).** From another lesson. It enters only if follow-up questions are wanted, so it is an option candidate, not essence.
- **Prompt templates and structured output parsing (L2).** Building blocks from another lesson. The program does not depend on structured output.
- **Sequential and router chains (L4).** From another lesson. Routing questions to specialised chains is at most an option candidate.
- **Agents and tools: search, Wikipedia, custom tools (L7).** A different kind of program (a model choosing actions), not this one.
