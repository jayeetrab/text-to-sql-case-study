# Talk to Data: text-to-SQL

Ask a database a question in plain English and get the answer back.

> **This is a written case study, not source code.** I built this as an employee of Tata Consultancy Services for a client, so the code, data and client name stay private. The diagram is simplified.

**Role:** AI/ML Engineer, Tata Consultancy Services  
**Dates:** Between Jan 2024 and Sep 2025

## Results

| Measure | Result |
|---|---|
| Who it helped | **Non-technical teams, with no SQL to write** |

## The problem

Non-technical teams could not get answers from their databases without writing SQL or asking someone who could.

## What I built

- **API:** a FastAPI backend receives the question.
- **Translation:** a language model turns it into SQL.
- **Answer:** the backend runs the query and returns the result.

## How it works

```mermaid
flowchart LR
  Q[Question in English] --> F[FastAPI backend]
  F --> L[LLM writes SQL]
  L --> D[(Database)]
  D --> A[Answer]
```

## Trade-off

A query can run without errors and still answer the wrong question. If I built this again, I would show the SQL beside each answer, use read-only access and test against a set of known questions.

## Built with

Python, FastAPI, LLMs, SQL

## More

[Portfolio](https://www.jayeetra-bhattacharjee.co.uk) · [LinkedIn](https://www.linkedin.com/in/jayeetrabhattacharjee) · [Other projects](https://github.com/jayeetrab)
