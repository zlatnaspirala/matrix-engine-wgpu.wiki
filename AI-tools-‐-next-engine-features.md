
## First LLM - ollama platform


Define flow of implemetation:

<pre>
❌ Wrong way (don’t do this)
Game Engine  ──► ollama API


This leaks keys, breaks security, and is unsafe.

✅ Correct way
Editor UI / Engine
        │
        ▼
Your Backend (Node.js / Python)
        │
        ▼
Ollama API
</pre>


Backend:

- Holds API key
- Validates prompts
- Sanitizes outputs
- Enforces schemas



