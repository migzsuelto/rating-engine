# Choose Programming Language

* Status: accepted
* Deciders: Migz Suelto
* Date: 2025-08-01

## Context

Choosing the right programming language for a project's foundation is a critical decision that impacts the entire lifecycle, from initial development to long-term maintenance.

Typescript is a superset of Javascript that adds static typing. This feature is invaluable for building large, complex applications as it catches many common errors at compile time rather then runtime.

It leverages the massive Javascript ecosystem and a strong choice for both front-end and back-end development.

## Considered Decision

1. **Ruby** - renowned for its convetion-over-configuration philosphy, which allows rapid application development.
2. **Typescript** - a superset of Javascript that adds static typing.
3. **Go** - or Golang is a compiled language known for its concurrency support and exceptional performance.

## Decision Outcome

**Typescript** - as the primary programming language for this capstone project.

## Consequences

### Pros

* Static typing - improved code quality and reliability. Type definitions also serve as documentation, making the code easier to read and maintain.
* Large and active community support.
* LLMs thrive on structure and clarity. The explicit types and interfaces provide a detailed map of the codebase, making it easier for an LLM to understand and generate correct, type-safe code.
* Employability - Typescript skills are in high demand. Many modern front-end and full-stack developer roles require or highly value Typescript experience.

### Cons

* Learning curve and initial overhead - added complexity of the type system, which can slightly slow down initial development.
* Transpilation and build process - adds an extra step to the development workflow, which can slow down build times, especially for larger projects.

