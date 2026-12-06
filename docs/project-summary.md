# Project Summary

## Overview

The Contigo Client Support Agent is an AI support assistant for a fictional financial-services company, built in Flowise. It combines conversational memory, retrieval-augmented generation (RAG) and specialised tools. It retrieves approved Contigo information from a Qdrant knowledge base, performs calculations with a Calculator tool, checks simulated loan-application statuses through a custom tool, keeps conversation context, and follows defined guardrails for unsupported questions, account actions and prompt-injection attempts.

## Business problem

A financial-services support assistant must give consistent information from approved sources, remember relevant context, use specialised functions when appropriate, avoid inventing information, and respect operational boundaries. The project builds a support workflow that is useful while staying grounded and predictable.

## Solution

**User → Tool Agent →** Memory / Contigo Knowledge Base / Calculator / Loan Status Lookup **→ Response**

- **Tool Agent:** selects the capability the client's request needs.
- **Buffer Window Memory:** keeps conversational context within the session.
- **Contigo Knowledge Base:** Gemini embeddings and Qdrant retrieval ground Contigo-specific answers in approved documents.
- **Calculator:** deterministic numerical calculations.
- **loan_status_lookup:** reads from a simulated application-status database (no live system); used when a valid application reference is given.
- **System message and guardrails:** define the agent's role, knowledge limits, tool-use rules, action limits, fallback behaviour and prompt-injection resistance.

## Outcome

The project shows an agentic support workflow in which the language model is not used as an unrestricted answer generator. The Tool Agent combines memory, retrieval, tools and explicit guardrails to decide how to respond. In the final 10-turn test conversation these parts worked together as intended, with one unnecessary tool call in the first turn. Testing on more conversations would be needed to assess reliability.

## Key learning

Building a reliable agent is not only about the language model. Memory provides continuity, RAG provides grounded knowledge, tools provide specialised capabilities, and the system prompt sets behavioural and operational boundaries. The quality of the knowledge base, the tool descriptions and the guardrails matters as much as the model.
