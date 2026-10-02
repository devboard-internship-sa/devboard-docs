# Flow: chat message → Gemini → tool calls → reply

The chat service is a thin bridge between the browser and Gemini. issue-tracker handles auth and access; chat handles the AI session; Gemini decides what data to fetch.

Diagram source: [chat-flow.mmd](../../diagrams/flows/chat-flow.mmd).

```mermaid
sequenceDiagram
    participant FE as Browser
    participant IT as issue-tracker
    participant CHAT as chat service
    participant GEMINI as Gemini API
    participant MCP as MCP tools
    participant IT2 as issue-tracker (tool calls)

    FE->>IT: POST /api/projects/{id}/chat/ (JWT)
    IT->>IT: CanViewProject check
    IT->>CHAT: POST /api/chat/projects/{id}/<br/>service key + Bearer JWT + X-User-Id

    alt first message for this (project, user) pair
        CHAT->>CHAT: create Gemini session<br/>with system prompt + tool catalogue
        CHAT->>CHAT: prepend project_id + user_id to message
    end

    CHAT->>GEMINI: send_message(text)
    GEMINI-->>CHAT: response with function_calls[]

    loop tool call round-trip (parallel per turn)
        CHAT->>MCP: call tool(name, args)
        MCP->>IT2: GET or POST /api/... (user JWT)
        IT2-->>MCP: data
        MCP-->>CHAT: tool result
    end

    CHAT->>GEMINI: send_message(tool results)
    GEMINI-->>CHAT: final text response (no more function_calls)

    CHAT-->>IT: {"reply": "..."}
    IT-->>FE: {"reply": "..."}
```

## Step by step

**1 — Browser sends a message**

`POST /api/projects/{id}/chat/` with the user's JWT. issue-tracker checks `CanViewProject`, then proxies to `POST /api/chat/projects/{id}/` with three headers: `X-Internal-Service-Key`, `Authorization: Bearer <jwt>`, `X-User-Id`.

**2 — Session lookup or creation**

chat looks up a Gemini session by `(project_id, user_id)`. On the first message it creates one — loading the system prompt and the full MCP tool catalogue into Gemini's config. It also injects the project ID and user ID at the start of the first message so Gemini always has them in context.

**3 — Gemini reasons and requests tools**

Gemini receives the message and returns either a final answer or a list of `function_calls` — one per tool it wants to run.

**4 — Parallel tool execution**

All tool calls in a single Gemini turn are executed in parallel. Each MCP tool calls issue-tracker using the forwarded user JWT, so Gemini only ever sees data the user is already allowed to see. Results are sent back to Gemini in a single batch.

This loop continues until Gemini returns a response with no more function calls.

**5 — Reply returned**

The final text response travels back: chat → issue-tracker → browser.

## What can go wrong

| Failure | Effect |
|---|---|
| `CanViewProject` fails | 403 from issue-tracker, chat is never reached |
| Gemini model unavailable | chat tries the next model in the fallback list; if all fail, 503 |
| A tool call fails | chat returns an error dict to Gemini. Gemini can try a different tool or tell the user it could not get the data |
| chat process restarts mid-session | Session is lost. Next message from the user starts a fresh session |
