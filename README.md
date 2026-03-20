# Task 09 - LangGraph + RAG + Logical Inference

This task migrates the Task 8 LangChain pipeline to LangGraph, adds a relevancy judge, and wires everything together as a stateful graph.

## What Changed from Task 8

Instead of a linear sequence of function calls, the pipeline is now modeled as a LangGraph state graph. Each step is a node, the shared `GraphState` object flows between them, and edges can be conditional. The biggest addition is a relevancy judge node that sits between retrieval and generation and decides whether the retrieved context is actually useful before proceeding.

## The Graph

The pipeline flows through five nodes in this order:

`retrieve` retrieves the top 5 most relevant facts from the FAISS vector store for the given query.

`judge` uses an LLM to decide if the retrieved context is relevant to the question. If it returns 'no', the graph exits early with a failure message. This is the conditional edge in the graph.

`generate` passes the query and context to the LangChain chain, which translates the natural language question into a Prolog query in JSON format.

`refine` runs the self-refiner from Task 8, checking whether the generated predicate exists in the KB and asking the LLM to fix it if not.

`infer` normalizes the Prolog query, splits compound goals, runs backward chaining, and collects the deduction trace.

## Setup
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file with your OpenAI key:
```
OPENAI_API_KEY=your-key-here
```

## Running It
```bash
python3 task09.py
```

Example queries to try:

- `Did miyazaki direct spirited away?` — simple fact lookup
- `Who directed ponyo?` — variable binding
- `Does spirited away and ponyo have the same composer?` — compound query
- `Is same_director true for spirited away and ponyo?` — rule-based inference
- `What is the capital of France?` — triggers the relevancy judge and exits early

## Limitations

The relevancy judge adds a layer of protection against off-topic queries but relies on the LLM's judgment, so edge cases near the boundary of relevance may not always be handled consistently. Rules using operators like `<`, `>=`, `;`, and `\=` from `ghibli.pl` were not ported since the string-based inference engine does not support them.