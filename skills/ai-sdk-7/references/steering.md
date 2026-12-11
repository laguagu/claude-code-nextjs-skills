---
title: Steering a running agent loop
description: Add user messages to a running generateText, streamText, ToolLoopAgent or HarnessAgent turn, and the chat route contract around it.
---

# Steering a running loop

Contents: [Core contract](#core-contract) · [Chat route pair](#chat-route-pair) · [HarnessAgent](#harnessagent)

Experimental: `steer()` from `ai` 7.0.154, `queue()` and `interrupt` later in 7.0.x,
all in 7.1.0. The installed `ai/docs/03-agents/04-loop-control.mdx` has the details.

## Core contract

- `experimental_createSteering()` per call, passed as `experimental_steering`
  to `generateText`, `streamText`, a `ToolLoopAgent` call or
  `createAgentUIStreamResponse`. One object serves one call; reuse throws.
  `WorkflowAgent` does not accept it (return `messages` from `prepareStep`).
- `steer(message, { id })` (a string or a `UserModelMessage`) lands at the next
  step boundary, after the running tools finish; tools are never interrupted.
  `queue(message, { id })` waits until the model gives a final answer without
  tool calls, one queued message per task.
- Stop conditions still apply: `generateText`/`streamText` default to one step,
  tools or not, so without `stopWhen` a steer comes back `stop-condition`.
- Both promises never reject. The outcome is `{ type: 'delivered', id, message,
  stepNumber }` or `{ type: 'not-delivered', id, message, reason }`, `reason`
  one of `finished`, `removed-by-prepare-step`, `stop-condition`,
  `waiting-for-tool-results`, `aborted`, `error`; resend that text as a normal
  message. The `id` is yours (e.g. `generateId()`), becomes the
  `steering-message` part's id, and a reused `id` returns the first outcome.
- A `prepareStep` that rebuilds `messages` from `initialMessages` and
  `responseMessages` drops steering messages (`removed-by-prepare-step`); build
  from `messages` or re-add each step's `experimental_steeringMessages`.
  Changing a message's text there also counts as removed.
- Steering messages are not in `responseMessages`. Persist from the steps
  (`step.experimental_steeringMessages` before `step.response.messages`) or
  from UI messages: `toUIMessageStream` sends a `steering-message` part
  `{ type, id, parts }` that `useChat` adds to the assistant message (render its
  text `parts` as a user message), and `convertToModelMessages` turns it back
  into a user message. With `streamText`, the usual `toUIMessageStream` route
  carries it; nothing else changes in the route.
- `interrupt: true` cancels the current model call only before any output; the
  redo is not counted by stop conditions and the cancelled call can be billed
  without appearing in `usage`. Cap interrupts per call and set a `timeout`.

Checked with `ai@7.1.4` and a mock model (`tsc --noEmit`, run): a steer during
a tool call landed at step 1 (`steering-message` before the next `start-step`),
the one-step default gave `stop-condition`, a queued message ran after the final
answer and a reused steering object threw.

## Chat route pair

`useChat` has no steer method. The official example
(`examples/ai-e2e-next/app/api/chat/steering` in `vercel/ai`) posts steers to a
second route. Run as above with a mock `ToolLoopAgent`:

```ts
import { createAgentUIStreamResponse, experimental_createSteering, validateUIMessages,
  type Experimental_Steering } from 'ai';

// shared module: one server process only
const running = new Map<string, Experimental_Steering>();

// app/api/chat/route.ts
export async function POST(req: Request) {
  const { id, messages } = await req.json(); // authorize `id` for this user
  const uiMessages = await validateUIMessages({ messages, tools });
  const steering = experimental_createSteering();
  running.set(id, steering);
  const done = () => { if (running.get(id) === steering) running.delete(id); };
  try {
    return await createAgentUIStreamResponse({
      agent, uiMessages, experimental_steering: steering, abortSignal: req.signal, onEnd: done,
    });
  } catch (error) { done(); throw error; } // onEnd runs only after the stream starts
}

// app/api/chat/steer/route.ts
export async function POST(req: Request) {
  const { chatId, id, text, mode } = await req.json(); // same authorization as the chat
  const steering = running.get(chatId);
  if (!steering) return Response.json({ error: 'No running response' }, { status: 404 });
  return Response.json(mode === 'queue' ? await steering.queue(text, { id }) : await steering.steer(text, { id }));
}
```

- The client keeps the input enabled while `status` is `submitted` or
  `streaming`, posts `{ chatId: chat id, id: generateId(), text, mode }`, and on
  404 or `not-delivered` sends the text with `sendMessage` once `status` is
  `ready` or `error`.
- The in-memory map works only when the steer request reaches the process that
  runs the loop. Serverless or several instances need sticky routing or a
  pub/sub channel to the owning instance (the Quintui demo names Redis pub/sub).
- Awaiting the outcome holds the steer request open: `steer()` until the next
  step boundary, `queue()` until the task finishes. On serverless give the
  route a long enough `maxDuration`, or reply at once and report the outcome
  another way.
- The steer route injects user input into a running agent: check that the
  caller owns `chatId`, and validate `text` like any chat message.
- `useChat({ experimental_queue: true })` is different: a client-side queue
  that sends each message after the response finishes, held in memory and lost
  on reload. Use it for follow-ups, steering for corrections.

A third-party benchmark (Quintui demo, Opus 5.5, 5 runs per arm) found a late
correction by steering about 7 s faster than abort-and-restart but about 26%
more expensive, as stale tool output stays in context. Re-measure on the app's model.

## HarnessAgent

`agent.experimental_steer({ session, text })` (or
`session.experimental_steerTurn(text)`) sends a message to the session's
running turn; output stays in that turn's stream. It throws when nothing is
running and `HarnessCapabilityUnsupportedError` when the adapter cannot steer
(Codex can in 7.1). Checked in `@ai-sdk/harness@1.0.208` types and source.

Claude Code behaves the same way and is a familiar model for the UI: a message
typed mid-turn reaches the model once the running tool calls finish, Esc stops
the turn, and Ctrl+Enter sends the queued messages at once, interrupting a
reply in progress ([interactive mode](https://code.claude.com/docs/en/interactive-mode)).
