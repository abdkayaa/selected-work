# Tool-calling bridge

**Problem.** A web chat model had no native tool calling. An OpenAI-compatible client needed `tool_calls` and a loop that executes them.

**Constraints.** Streaming responses; tool schemas; parsing model text without a native protocol; executing tools; feeding results back.

**What I built.**

- An OpenAI-compatible `/v1/chat/completions` facade.
- A converter from tool definitions to a compact prompt menu.
- A streaming parser that extracts `<tool_call>` blocks from the response.
- A tool loop: execute, append the result, continue until `stop`.
- 37 unit tests and a live Read/Write/Bash loop that wrote real files.

```mermaid
sequenceDiagram
  participant C as OpenAI client
  participant B as Bridge
  participant M as Model
  C->>B: chat + tools
  B->>M: prompt + tool menu
  M-->>B: text / tool call
  B-->>C: text / tool_calls
  C->>B: tool result
  B->>M: result + continue
```

**Result.** The client could drive tools end to end through the bridge; files were written and command results returned to the model.

**Stack.** Python, FastAPI, SSE.

**Withheld.** Target, auth/session details, endpoints and the challenge/response layer.
