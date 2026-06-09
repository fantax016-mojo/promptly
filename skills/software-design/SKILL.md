---
name: software-design
description: Guidelines and templates for creating high-level software architecture and design documents.
---

# Software Design Document Guide

Use this skill when tasked with designing software, components, systems, or APIs.

## Guidelines

1. **Focus on Design, Not Implementation**: 
   - MUST NOT write actual code implementations or function bodies.
   - ONLY document architecture, patterns, components, schemas, and interfaces.
2. **Be Concise**: Minimize wordiness to reduce token usage.
3. **Use Diagrams**: SHOULD include Mermaid diagrams to model component interactions and relationships.

## Design Document Template

A software design page MUST include the following structure:

### 1. Metadata
- Title, Author, Date, Status (e.g., Draft, Review, Approved).

### 2. Context & Requirements
- **Problem Statement**: What problem is this design solving, and why?
- **Goals**: Target capabilities.
- **Non-Goals**: Explicitly out-of-scope items.

### 3. High-Level Architecture
- Component block diagram (using Mermaid).
- Brief explanation of component responsibilities.

### 4. Interfaces & Data Design
- Database schemas or key data structures.
- Core API/Event payloads.

### 5. Trade-offs & Alternatives
- Alternate solutions considered and why they were rejected.

## Reflecting on Draft Designs

When reviewing a first‑draft design document, consider the following checklist:

1. **Validity of Architecture**
   - Does the high‑level diagram capture all required components?
   - Are responsibilities of each component clearly defined?

2. **Completeness of Data Contracts**
   - Is the JSON Schema sufficient to express all domain events?
   - Have versioning and backward‑compatible evolution rules been specified?

3. **Decision Criteria for Data Model Contracts**
   - Choose schema format (JSON Schema vs Protobuf) based on readability vs payload size.
   - Define versioning strategy (semantic versioning) and deprecation policy.
   - Decide where validation occurs (central vs producer‑side).

4. **Missing Information**
   - Enumerate any domain‑specific payload sub‑schemas that are not yet described.
   - Identify security, compliance, or regulatory constraints for the payload.
   - Clarify latency or throughput requirements that may affect contract complexity.

Use this checklist to iterate and produce a **v2** design that fills any gaps.
### Prompt Guidance for Design Tasks

When submitting a design task, consider providing the following optional details to help generate a complete, high‑quality design document:

- **Purpose / Business Goal**: A concise statement of *why* the design is needed and what outcomes it should achieve.
- **Scope & Boundaries**: Explicitly list the functional scope, as‑well‑as any *non‑goals* or out‑of‑scope items.
- **Non‑Functional Requirements**: Performance targets (latency, throughput), scalability expectations, availability, security/compliance (e.g., GDPR, PCI), and reliability metrics.
- **Technology Constraints**: Preferred languages, frameworks, protocol choices, serialization format (JSON Schema, Protobuf, Avro), and deployment environment (cloud provider, on‑prem).
- **Versioning & Evolution Strategy**: Desired versioning scheme, backward‑compatibility policy, and deprecation approach.
- **Regulatory / Governance**: Any industry‑specific rules, data‑privacy mandates, or audit requirements.
- **Sample Data / Example Payloads**: Representative JSON or schema snippets that illustrate typical messages/events.
- **Integration Points**: External systems, APIs, or downstream consumers that must interoperate with the design.
- **Success Criteria**: How will the design be evaluated? E.g., acceptance tests, contract validation steps, or performance benchmarks.

Providing these elements (even briefly) enables the design generator to:
1. Ensure the architecture aligns with the *purpose*.
2. Produce complete data contracts covering required fields and versioning.
3. Surface trade‑offs and alternatives relevant to the stated constraints.
4. Offer a clearer roadmap for downstream implementation and validation.

Feel free to include any subset of the above that applies to your scenario; the more context you give, the richer and more actionable the resulting design will be.
