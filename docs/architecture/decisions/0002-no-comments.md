# 0002: No comments in authored code

Status: accepted, 2026-12-22

## Context

Comments are not executed or tested, so they drift from the code. Generated code tends to add comments that repeat it, which costs reading time and agent context.

## Decision

New code carries no comments. The exceptions are in the `code-style` rule. Reasoning that code cannot show goes into a test name, a decision record or a commit message.

Enforcement must understand the language. A text search confuses comments with strings, URLs and regular expressions.

## Consequences

- Projects that publish a library need an exception for their public API documentation.
- Existing comments stay. The policy applies to new and changed code.
- Languages without a suitable lint rule rely on review.
