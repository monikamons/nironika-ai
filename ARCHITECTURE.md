# Nironika AI – System Architecture

## Purpose

This document describes the high-level architecture of the Nironika Hidden Transformation Gap™ Diagnostic Agent.

The architecture separates business rules, AI reasoning, memory, and external tools to create a scalable, maintainable, and trustworthy AI system.

---

# High-Level Architecture

```
                     Prospect
                         │
                         ▼
              Nironika Diagnostic Agent
                         │
      ┌──────────────────┼──────────────────┐
      ▼                  ▼                  ▼
Business Rules      Conversation       Context Manager
                     (LLM)                 │
      │                  │                 │
      └──────────────┬───┴─────────────────┘
                     ▼
              Decision Engine
                     │
      ┌──────────────┼───────────────────────────────┐
      ▼              ▼              ▼               ▼
 Conflict Check   Scoring      Report Generator   Lead Storage
                                    │
                                    ▼
                              Notification Service
```

---

# Core Components

## 1. Agent

Acts as the orchestrator.

Responsibilities:

- Receive user requests
- Decide next action
- Invoke tools
- Maintain workflow
- Handle human handoff

---

## 2. Business Rules

Contains deterministic logic.

Examples:

- Conflict-of-interest validation
- Eligibility checks
- Mandatory question validation

Business rules execute before AI reasoning whenever possible.

---

## 3. Conversation Engine

Uses the LLM to:

- Ask diagnostic questions
- Interpret responses
- Generate follow-up questions
- Explain recommendations

---

## 4. Context Manager

Maintains session state.

Stores:

- Prospect details
- Previous responses
- Current question
- Diagnostic progress
- Gap scores

---

## 5. Decision Engine

Determines:

- Which question comes next
- Whether enough information exists
- Whether escalation is required
- When to generate the report

---

## 6. Tools

External capabilities used by the agent.

Initial tools include:

- Conflict Checker
- Diagnostic Scoring
- Report Generator
- Lead Repository
- Notification Service

---

# Design Principles

- Business rules before AI reasoning
- Evidence before recommendations
- Human oversight for critical decisions
- Modular and extensible architecture
- Separation of responsibilities

---

# End-to-End Workflow

1. Prospect starts the diagnostic.
2. Business Rules verify eligibility.
3. Agent begins the conversation.
4. Context Manager stores responses.
5. Decision Engine determines the next action.
6. Scoring tool evaluates transformation maturity.
7. Report Generator prepares the executive report.
8. Lead information is stored.
9. Consultant is notified if appropriate.

---

# Future Extensions

The architecture should support:

- Multiple specialized agents
- CRM integration
- Calendar scheduling
- Email automation
- Voice interface
- Multi-language diagnostics
- Analytics dashboard