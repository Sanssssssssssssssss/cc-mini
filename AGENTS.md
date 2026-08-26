# Repository guidance

## Scope

This is a compact Python agent harness. Preserve its small, direct design and inspect the complete tool loop before changing provider, permission, session, coordinator, compaction, or memory behavior.

## Implementation

- Make the smallest correct change and reuse existing modules before adding abstractions or dependencies.
- Keep provider-specific translation at the provider boundary; do not spread Anthropic/OpenAI conditionals through unrelated modules.
- Preserve explicit approval for `Edit`, `Write`, and `Bash`; only an explicit auto-approve mode may bypass prompts.
- Treat session persistence, context compaction, background workers, and cancellation as stateful flows; trace callers and cleanup paths before editing them.
- Never silently discard tool errors or replace an actionable provider error with a generic message.

## Validation

- Use Python 3.11 or newer.
- Install development dependencies with `pip install -e ".[dev]"`.
- Run `pytest tests/ -v`; use `pytest tests/ -v -k "not integration"` only when the sandbox integration is unavailable.
- A real behavior bug needs a regression test that fails before the fix and passes after it.

## Security

- Never commit API keys, tokens, sessions, memory stores, local configuration, or user prompts.
- File and shell tools must keep path, permission, and sandbox checks at their trust boundaries.

## Code Review Rules

- Flag any path that lets a side-effecting tool run without the documented confirmation or explicit auto-approve mode.
- Flag tool-loop states that can duplicate a tool call, lose a tool result, corrupt a session, or leave a worker running after cancellation; show the reachable event sequence.
- Provider changes must preserve streaming, tool-call, error, and cancellation semantics for unaffected providers.

## Commits

- Use a focused branch and Conventional Commits.
- Keep each pull request independently testable.
