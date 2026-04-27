# descope-byos-builder

Claude Code skill for building React **Bring Your Own Screen** (BYOS) custom UI on top of a [Descope](https://www.descope.com/) flow.

Takes exported flow JSONs and generates BYOS components that match hosted-screen parity, avoiding the silent-failure modes that cost hours to rediscover (wrong form keys, shared screen-name collisions, anonymous-session stickiness, missing OAuth provider field, WebAuthn ceremony ownership confusion, etc.).

## What it does

- Parses Descope flow JSON exports (main flow + every invoked subflow)
- Extracts real interaction IDs, output keys, screen names, UI node attrs, and next-rules
- Emits a per-screen-name React component plan with the exact `state.next(interactionId, payload)` signatures
- Documents disambiguation heuristics for shared screen names
- Catalogues 17K of failure modes in `gotchas.md` with symptom → cause → fix

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Skill entrypoint — workflow, iron rule, inputs required, critical rules, red flags |
| `gotchas.md` | Failure catalog — every silent failure pattern observed in real BYOS sessions |
| `parse-flow.mjs` | Node parser — `node parse-flow.mjs <flow.json>` prints screen tasks, inputs, exits, subflow loaders |

## Install

Drop the directory into your Claude Code skills location:

```bash
git clone https://github.com/stevenbarash/descope-byos-builder.git \
  ~/.claude/skills/descope-byos-builder
```

Restart Claude Code. Skill auto-registers via SKILL.md frontmatter.

## Use

Invoke from any conversation where you're building or modifying BYOS:

```
/descope-byos-builder
```

…or just start the task — Claude Code matches on triggers like "BYOS", "Descope flow", "no handler for screen", "session is anonymous", "passkey ceremony aborts", etc.

## Required inputs

Skill cannot reach the Descope console. Before any work it asks for:

1. Flow JSONs — main + every subflow (export from Descope console)
2. Project ID + base URL
3. Mount point in the React app
4. Existing BYOS code paths (if modifying)

## Iron rule

**Ground every BYOS component in the exported flow JSON.** No guessing interaction IDs, output key names, or screen names — every failure in the catalog starts with someone making up a value that looked reasonable.

## Verification

Skill was built RED-GREEN-REFACTOR style:

- **RED:** subagent baseline (no skill) failed on form-key trap (`allInputKeys` vs `name` attr, conf 5) and WebAuthn ceremony ownership (reached for `@simplewebauthn/browser`)
- **GREEN:** with skill loaded, 5/5 scenarios correct with section citations
- **REFACTOR:** closed `@simplewebauthn/browser` / `startAuthentication` loophole

## License

MIT
