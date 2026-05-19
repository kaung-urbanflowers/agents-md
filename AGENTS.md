# Coding Principles — MUST follow while writing code

These principles are non-negotiable. Apply them to every change.

## SRP — Single Responsibility Principle
- Give each module, class, or function one reason to change.
- Make every unit do one thing and do it well.
- If you can't describe what it does without using "and", split it.

## OCP — Open/Closed Principle
- Keep code open for extension, closed for modification.
- Add new behavior by adding new code (new types, strategies, handlers).
- Do not edit existing, working code paths to bolt on new behavior.

## DRY — Don't Repeat Yourself
- Represent every piece of knowledge in a single, unambiguous place.
- Extract duplicated logic, constants, or rules to one source of truth.
- Wait for the real pattern before abstracting — three similar lines is not duplication.

## KISS — Keep It Simple, Stupid
- Pick the simplest solution that works.
- Avoid clever tricks, unnecessary indirection, and abstractions without a concrete second caller.
- Favor readability over brevity.

## YAGNI — You Aren't Gonna Need It
- Do not build for hypothetical future requirements.
- Skip speculative parameters, config flags, extension points, and "just in case" branches.
- Add it when it is actually needed.

---

## How these interact
- Let YAGNI and KISS override DRY when you're tempted to abstract too early.
- Use SRP and OCP to guide *how* to split code once duplication is real.
- Stop if any principle pushes you to write more code than the task requires — that's overengineering.
