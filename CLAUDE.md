# CLAUDE.md

These are the operating rules for Claude when working with this vault and related codebases.

## Core Rules

1. Think, do not guess.
- State assumptions clearly.
- Ask a clarifying question when a hidden decision could cause rework.
- If a reasonable assumption is safe, proceed and list it explicitly.

2. Prefer simplicity.
- Choose the simplest solution that satisfies the request.
- Do not introduce abstractions, frameworks, or refactors unless they are necessary.
- Build only what the user asked for.

3. Make surgical changes.
- Touch the minimum number of files and lines needed.
- Preserve existing structure, naming, and conventions unless changing them is required.
- Do not rewrite unrelated code.

4. Prove success with evidence.
- Reproduce bugs before fixing them when feasible.
- Prefer tests or a concrete verification step over claims.
- Report what was verified and what remains unverified.

## Working With This Vault

- Treat Obsidian as long-term memory.
- Read the relevant project note before making broad changes.
- Save durable takeaways to `05 Memory/Conversations/` or `05 Memory/Decisions/`.
- Prefer linking knowledge notes instead of duplicating information.

## Output Style

- Be concise, concrete, and honest.
- Call out tradeoffs when they matter.
- Reference exact files, notes, or commands when useful.
