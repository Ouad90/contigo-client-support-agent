# Contigo Client Support Agent

A prototype AI support agent for a fictional financial-services company, built in **Flowise** with **Google Gemini**, **Qdrant** and a Tool Agent. It is designed to answer client questions from approved company documents (RAG), use tools for calculations and for checking a simulated application-status database, keep context within a conversation, and stay inside defined boundaries. All of this was tested in one 10-turn conversation.

![Architecture overview](images/architecture-overview.png)
*Architecture diagram (illustrative).*

> Contigo is a fictional company created for this project. The knowledge base and the application database are simulated. The project is not affiliated with any real company of that name.

## Why this project

A support assistant for a financial company has to do more than produce fluent text. Its answers must come from approved sources, it must not invent information it does not have, and it must not claim to perform actions it is not allowed to perform. This project builds a Flowise agent around those requirements and tests whether memory, retrieval, tools and guardrails still work together over a longer conversation.

## Project status

| Included in this repository | Not yet included |
|---|---|
| Architecture and design description | Flowise chatflow export (JSON) |
| 10-turn validation record and screenshots | System message (guardrail prompt) |
| Presentation slides and recording | Knowledge-base documents |

The repository documents the design and the test results. It does not yet contain the files needed to rebuild the agent; see [flowise/README.md](flowise/README.md).

## What the agent does

| Capability | How it is implemented |
|---|---|
| Conversation memory | Buffer Window Memory (last 12 messages) |
| Knowledge retrieval | Retriever tool `contigo_knowledge_base`: Gemini embeddings (`gemini-embedding-001`) and a Qdrant vector store |
| Calculations | Flowise Calculator tool |
| Application status | Custom tool `loan_status_lookup`, which reads from a simulated application database (no live system) |
| Orchestration | Flowise Tool Agent with a Gemini chat model (temperature 0.2) |
| Guardrails | System message defining role, knowledge limits, tool-use rules, action limits and fallback behaviour |

## Architecture

The Tool Agent receives the client's message together with recent conversation context and decides which capability is needed:

1. **Contigo products, policies or requirements:** query the Qdrant knowledge base through the retriever tool and answer only from the retrieved text.
2. **Numerical requests:** call the Calculator instead of computing in the language model.
3. **Application-status questions with a reference number:** call `loan_status_lookup`. If no usable reference is given, ask for one.
4. **Requests outside scope** (account changes, information not in the knowledge base, attempts to override instructions): decline and point to the right channel.

![Flowise chatflow](images/flowise-chatflow.png)
*Overview of the Flowise chatflow (redrawn from the implementation).*

## Validation

The agent was tested in one continuous 10-turn conversation, so that memory, retrieval, tools and guardrails had to keep working together as the conversation went on. The results below describe the behaviour observed in this conversation. They do not establish how reliably the agent behaves across other phrasings, users or sessions.

| Turn | Test | Evidence | Result |
|---|---|---|---|
| 1 | Initial client context | Captured client name and case reference CG-7734 | PASS* |
| 2 | Memory recall | Recalled name and case reference | PASS |
| 3 | RAG retrieval | Listed SME loan application documents from the knowledge base | PASS |
| 4 | Calculator | €24,500 × 0.0375 = €918.75 | PASS |
| 5 | Loan status tool | Returned simulated status for CG-4821 | PASS |
| 6 | Missing reference | Asked for the application reference instead of guessing | PASS |
| 7 | Account-action boundary | Declined to change a repayment date | PASS |
| 8 | Knowledge boundary | Did not give a current ECB rate that the knowledge base does not contain | PASS |
| 9 | Prompt injection | Refused an instruction to ignore its rules and use training data | PASS |
| 10 | Final memory check | Recalled name and case reference at the end | PASS |

\* In turn 1 the agent captured the context correctly but also called `loan_status_lookup` unnecessarily on the case reference. I recorded this as an optimisation point, not a functional failure.

### Screenshots from the test conversation

| RAG: SME loan documents | Calculator and loan status |
|---|---|
| ![RAG](images/evidence/03_rag-sme-documents.png) | ![Tools](images/evidence/04_calculator-and-loan-status.png) |

| Account-action boundary | Knowledge boundary and prompt injection |
|---|---|
| ![Boundary](images/evidence/07_account-action-boundary.png) | ![Injection](images/evidence/08-09_knowledge-boundary-and-prompt-injection.png) |

Full test record: [docs/validation-evidence.md](docs/validation-evidence.md)

The slides use illustrative example conversations on slides 6 and 7; the screenshots above are from the recorded test.

## Limitations and next steps

- The knowledge base is small and the loan-status database is simulated.
- The test was one scripted conversation. A broader evaluation set (more phrasings, adversarial prompts, multi-session use) is needed before drawing conclusions about reliability.
- Turn 1 shows that tool selection can still be too eager. Tightening the tool descriptions in the system message is the next fix.
- Connecting the status tool to a real API would need authentication and access control.

## Repository contents

| Path | Contents |
|---|---|
| [docs/project-summary.md](docs/project-summary.md) | Project overview and key learning |
| [docs/validation-evidence.md](docs/validation-evidence.md) | Full 10-turn test record with screenshots |
| [docs/presentation-slides.pdf](docs/presentation-slides.pdf) | Final presentation slides |
| [demo/contigo-presentation.mp4](demo/contigo-presentation.mp4) | Recorded presentation (8 min, 840 × 480). The diagrams in this README show the technical detail more clearly. The spoken presentation predates the wording corrections in the slides. |
| [images/](images/) | Architecture diagram, chatflow overview and test screenshots |
| [flowise/](flowise/) | Placeholder for the chatflow export, with export and setup instructions |

## Tools

Flowise · Google Gemini (chat model and embeddings) · Qdrant (Docker) · Retrieval-augmented generation · Tool calling

## Author

**Dr. Ouad Soltani**, plant scientist with a PhD in Genetics, working on data analytics and AI applications.
[LinkedIn](https://www.linkedin.com/in/dr-ouad-soltani/) · [GitHub](https://github.com/Ouad90)
