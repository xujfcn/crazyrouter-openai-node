# 📦 Node.js OpenAI SDK + Crazyrouter

> TypeScript/JavaScript examples for using OpenAI Node.js SDK with Crazyrouter. 

[Crazyrouter](https://crazyrouter.com?utm_source=github&utm_medium=github&utm_campaign=dev_community) — One API key, model-specific API access.

## Current prices

[Current model prices](https://crazyrouter.com/en/pricing). Rates depend on the model, account group and billing unit; there is no universal discount. Check input, output, cache and task charges before use.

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
  baseURL: "https://crazyrouter.com/v1",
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
  model: "claude-sonnet-4-6",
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
  baseURL: "https://crazyrouter.com/v1",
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
const claude = await client.chat.completions.create({ model: "claude-sonnet-4-6", messages });
const gemini = await client.chat.completions.create({ model: "gemini-2.5-pro", messages });
```

## 🔧 Environment Variables

```bash
# .env
OPENAI_API_KEY=sk-your-crazyrouter-key
OPENAI_BASE_URL=https://crazyrouter.com/v1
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
A: Yes! Use model IDs like `claude-sonnet-4-6`.

## 🔗 Links
- 🌐 [Crazyrouter](https://crazyrouter.com?utm_source=github&utm_medium=github&utm_campaign=dev_community)
- 📦 [OpenAI Node.js SDK](https://github.com/openai/openai-node)
- 💬 [Telegram](https://t.me/crzrouter)

## 📄 License
MIT

