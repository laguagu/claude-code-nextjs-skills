---
title: AI SDK 7 Telemetry
description: OpenTelemetry registration, tracing channel, context filtering, and lifecycle events.
---

# Telemetry boundaries

Register a telemetry integration once at app startup. For OpenTelemetry use
`@ai-sdk/otel` with `registerTelemetry`; a Next.js app may register from its
instrumentation entry point.

In v7 telemetry is opt-out once an integration is registered: every call then
emits events, and `telemetry: { isEnabled: false }` is the per-call off switch.
Without a global registration, per-call `telemetry.integrations` and Node.js
`ai:telemetry` tracing-channel subscribers still receive events. Verify input and
output capture settings for the app's data policy: `recordInputs` and
`recordOutputs` default to `true`.

Runtime/tool context is not included automatically; opt in per field with
`telemetry.includeRuntimeContext` / `includeToolsContext`. Filtering is
shallow and affects telemetry only; execution, callbacks and result objects
can still receive full values. Do not treat filtering as redaction everywhere.
Label operations with `telemetry.functionId`; pass additional labels in top-level
`runtimeContext` and explicitly include their fields with
`telemetry.includeRuntimeContext`.

Request/response bodies are excluded by default; opt in with
`include.requestBody` / `include.responseBody` only where needed and safe.
Callback sets differ by core function/agent type. Custom integrations can
subscribe to the `ai:telemetry` diagnostics channel
(`AI_SDK_TELEMETRY_TRACING_CHANNEL`) rather than wrapping each call.

A durable WorkflowAgent run spans processes; to report it as one trace, use
one `OpenTelemetryIdGenerator` as the tracer provider's `idGenerator` and
`sampler` and pass it as `new OpenTelemetry({ durable })` (section "Durable
WorkflowAgent runs" in the telemetry guide).

Read `ai/docs/03-ai-sdk-core/60-telemetry.mdx`, installed `@ai-sdk/otel` types and
[telemetry docs](https://ai-sdk.dev/docs/ai-sdk-core/telemetry) for exact capture
defaults and integration options.
