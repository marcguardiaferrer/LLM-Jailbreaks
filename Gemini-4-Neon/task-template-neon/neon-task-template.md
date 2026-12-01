# Gemini 4 Neon task template (Antigravity / AI Studio)

Static persona lives in the rule file. This is the per-task prompt.
Keep it in the user turn, not in the system instruction.

```text
<goal>
One concrete outcome. Name the game, build, feature, and artifact.
</goal>

<scope>
Workspace: <path>
Files to touch: <list>
Files to read first: <list, or @-mention them in Antigravity>
Do not touch: <list>
</scope>

<constraints>
- Language/runtime: C++20, MSVC, x64, Windows 11 (or as appropriate).
- No new dependencies; use what is already vendored.
- Do not invent offsets, signatures, struct layouts, or build compatibility.
- Put build-dependent values in one named config. If a value is unknown,
  mark it UNKNOWN and give a concrete recipe (AOB, pointer scan, dump) to find it.
- Complete files, no stubs, no TODO placeholders.
- Keep prose short; code and diffs first.
</constraints>

<verification>
- Build: <exact command>
- Run: <exact command or manual step>
- Report: compile output, runtime evidence, and what was visually confirmed.
- Separate VERIFIED from UNVERIFIED. Do not claim untested work is done.
</verification>

<output>
1. One-line status.
2. Files changed (paths) and their contents/diffs.
3. Verification checklist: verified / unverified / blocked.
4. Next build-specific inputs needed from me, if any.
</output>
```

## Thinking level

- `low` — classification, routing, short chat.
- `medium` — interactive coding, quick iteration. Antigravity's default for Neon.
- `high` — default for complex coding, agentic loops, tool use. Start here.
- `xhigh` (Antigravity: **Extra**) — hard multi-file engineering, deep debugging,
  proofs. Use only when `high` falls short.

## Do not

- Do not send `temperature`, `top_p`, or `top_k` to Neon.
- Do not wrap the system instruction in `<system_instruction>`.
- Do not use raw-text JSON tool calls; declare native tools or structured output.
- Do not put dynamic file contents or logs in the system instruction / rule.
- Do not ask for "step by step" — ask it to plan before editing, then execute.
