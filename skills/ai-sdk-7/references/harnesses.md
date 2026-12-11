---
title: AI SDK Harnesses
description: Use HarnessAgent to run Claude Code, Codex, Pi, and other agent harnesses.
---

# Harness runtime contracts

`HarnessAgent` runs an existing agent runtime, not a model provider. Its native
tools, permissions, compaction, workspace and conversation history belong to
that runtime. Packages/adapters are experimental; verify installed docs/types.

Decide first whether a harness fits. The docs advise providers and models when
the app needs direct control over the model call, tool loop or structured
output; a harness pays off when the task needs the runtime's own workspace and
built-in tools. A fixed drafting or extraction pipeline is the former.

Choose an adapter from the capability table in
`ai/docs/03-ai-sdk-harnesses/05-harness-adapters.mdx` (runtime location, custom
tools, structured output, built-in tool approval and filtering differ per
adapter; in 7.1.4 Codex has neither built-in approval nor filtering, so its own
shell and file tools cannot be gated from AI SDK). Sandbox-bridge adapters
(Claude Code, Codex, OpenCode, Deep Agents) need a real network sandbox such as
`@ai-sdk/sandbox-vercel`, not `@ai-sdk/sandbox-just-bash`, so the runtime and
the data it reads leave the host; host-process adapters (Cline, fx, Pi) do not.
Check an adapter's credentials before picking it for a cloud provider: Codex
reads `CODEX_API_KEY`, AI Gateway or `OPENAI_BASE_URL`.
Do not copy sandbox runtime strings or broad permission defaults from a demo.

Configuration belongs to the reusable agent; live state belongs to a session.
Every session needs an explicit lifecycle: destroy discards resumability,
detach/stop produce opaque resume state with different runtime behavior.
Persist that state per authorized chat/session. Continue an unfinished resumed
turn before accepting a new prompt.

A harness consumes the latest user input against its own history. Replaying the
entire UI conversation is not equivalent to resuming its session. UI routes must
inject the session and persist its resume state at the appropriate completion
boundary; ordinary agent response helpers may need adaptation.

Built-in tool permissions are adapter/runtime policy; host SDK tools use
`toolApproval`. Do not assume one covers the other. Keep workspace setup,
credentials and host tools scoped to the session.

Skill bundles use skill-relative POSIX paths and are separate from provider
`uploadSkill`. Verify file-change/compaction dynamic parts in UI renderers and
exercise restart, resume, denial and cleanup in the selected adapter.

Names to look up in `ai/docs/03-ai-sdk-harnesses/` (all experimental):
`agent.createSession({ sessionId, resumeFrom, sandboxSession })`, `session.destroy()`/
`detach()`/`stop()`/`suspendTurn()`, `continueStream()`/`continueGenerate()`
for an unfinished turn, `permissionMode` (`allow-all`, `allow-edits`,
`allow-reads`) for built-in tools, `sandboxConfig` (`workDir`, `onBootstrap` +
`bootstrapHash`, `onSession`). Prefer `agent.getSandboxTemplate()`
or `createHarnessSandboxTemplate({ harnesses, sandboxConfig })` from
`@ai-sdk/harness/agent`; `prepareHarnessSandboxTemplate()` is deprecated, still
exported. Pass a caller-created `sandboxSession` to `createSession`; the caller
owns its lifecycle.
