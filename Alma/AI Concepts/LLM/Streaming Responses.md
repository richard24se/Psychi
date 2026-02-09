# Streaming Responses 🌊

> Respuestas en tiempo real de LLMs.

---

## OpenAI

```python
import openai


stream = openai.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Tell me a story"}],
    stream=True
)

for chunk in stream:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

---

## Async

```python
async def stream_response(prompt: str):
    async with openai.AsyncOpenAI() as client:
        stream = await client.chat.completions.create(
            model="gpt-4o",
            messages=[{"role": "user", "content": prompt}],
            stream=True
        )
        
        async for chunk in stream:
            if content := chunk.choices[0].delta.content:
                yield content
```

---

## FastAPI SSE

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse


@app.post("/chat/stream")
async def chat_stream(request: ChatRequest):
    async def generate():
        async for chunk in stream_response(request.prompt):
            yield f"data: {chunk}\n\n"
        yield "data: [DONE]\n\n"
    
    return StreamingResponse(
        generate(),
        media_type="text/event-stream"
    )
```

---

## Frontend

```javascript
const response = await fetch('/chat/stream', {
    method: 'POST',
    body: JSON.stringify({ prompt: 'Hello' })
});

const reader = response.body.getReader();
const decoder = new TextDecoder();

while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    
    const text = decoder.decode(value);
    console.log(text);
}
```

---

## Conceptos Relacionados

- [[OpenAI SDK]] - SDK
- [[FastAPI Zero to Hero]] - SSE
- [[WebSockets FastAPI]] - WebSockets
- [[AI Concepts]] - Índice

---

*"Stream for better UX."*
