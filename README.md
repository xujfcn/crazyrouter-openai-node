# 📦 Node.js OpenAI SDK + Crazyrouter

> TypeScript/JavaScript examples for using OpenAI Node.js SDK with Crazyrouter. Save 45%.

[Crazyrouter](https://crazyrouter.com?utm_source=github&utm_medium=github&utm_campaign=dev_community?ref=github) — One API key, 300+ models, 45% cheaper.

## 💰 Price Comparison

| Model | Official (In/Out per 1M tokens) | Crazyrouter | Savings |
|-------|--------------------------------|-------------|---------|
| GPT-4o | $2.50 / $10 | $1.38 / $5.50 | **45%** |
| Claude Sonnet 4 | $3 / $15 | $1.65 / $8.25 | **45%** |
| Claude Opus 4 | $15 / $75 | $8.25 / $41.25 | **45%** |

## ⚡ Quick Start

### Installation
```bash
npm install openai
```

### Basic Chat
```typescript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: "sk-your-crazyrouter-key",
  baseURL: "https://crazyrouter.com?utm_source=github&utm_medium=github&utm_campaign=dev_community/v1",
});

const response = await client.chat.completions.create({
  model: "gpt-4o",
  messages: [{ role: "user", content: "Hello!" }],
});

console.log(response.choices[0].message.content);
```

### Streaming
```typescript
const stream = await client.chat.completions.create({
  model: "claude-sonnet-4-20250514",
  messages: [{ role: "user", content: "Write a haiku about APIs" }],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content || "");
}
```

### Function Calling
```typescript
const response = await client.chat.completions.create({
  model: "gpt-4o",
  messages: [{ role: "user", content: "What is the weather in Tokyo?" }],
  tools: [{
    type: "function",
    function: {
      name: "get_weather",
      description: "Get weather for a location",
      parameters: {
        type: "object",
        properties: { location: { type: "string" } },
        required: ["location"]
      }
    }
  }]
});
```

### Express.js API
```typescript
import express from "express";
import OpenAI from "openai";

const app = express();
const client = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
  baseURL: "https://crazyrouter.com?utm_source=github&utm_medium=github&utm_campaign=dev_community/v1",
});

app.post("/api/chat", express.json(), async (req, res) => {
  const { messages } = req.body;
  const response = await client.chat.completions.create({
    model: "gpt-4o",
    messages,
  });
  res.json(response.choices[0].message);
});

app.listen(3000);
```

### Switch Models
```typescript
// Same client, different models
const gpt = await client.chat.completions.create({ model: "gpt-4o", messages });
const claude = await client.chat.completions.create({ model: "claude-sonnet-4-20250514", messages });
const gemini = await client.chat.completions.create({ model: "gemini-2.5-pro", messages });
```

## 🔧 Environment Variables

```bash
# .env
OPENAI_API_KEY=sk-your-crazyrouter-key
OPENAI_BASE_URL=https://crazyrouter.com?utm_source=github&utm_medium=github&utm_campaign=dev_community/v1
```

```typescript
// Auto-reads from env
const client = new OpenAI(); // Uses OPENAI_API_KEY and OPENAI_BASE_URL
```

## ❓ FAQ

**Q: Does the OpenAI Node.js SDK work with Crazyrouter?**
A: Yes, just set `baseURL` to Crazyrouter.

**Q: Does streaming work?**
A: Yes, full streaming support.

**Q: Can I use Claude/Gemini models?**
A: Yes! Use model IDs like `claude-sonnet-4-20250514`.

## 🔗 Links
- 🌐 [Crazyrouter](https://crazyrouter.com?utm_source=github&utm_medium=github&utm_campaign=dev_community?ref=github)
- 📦 [OpenAI Node.js SDK](https://github.com/openai/openai-node)
- 💬 [Telegram](https://t.me/crzrouter)

## 📄 License
MIT

