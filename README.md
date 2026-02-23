# 📦 Node.js OpenAI SDK + Crazyrouter

> TypeScript examples for using OpenAI Node.js SDK with Crazyrouter. Save 45%.

[Crazyrouter](https://crazyrouter.com?ref=github) — One API key, 300+ models.

## ⚡ Quick Start

```bash
npm install openai
```

```typescript
import OpenAI from 'openai';

const client = new OpenAI({
  apiKey: 'sk-your-crazyrouter-key',
  baseURL: 'https://crazyrouter.com/v1',
});

const response = await client.chat.completions.create({
  model: 'gpt-4o',
  messages: [{ role: 'user', content: 'Hello!' }],
});

console.log(response.choices[0].message.content);
```

## 🔗 [Crazyrouter](https://crazyrouter.com?ref=github) | [Telegram](https://t.me/crzrouter)
## 📄 License: MIT
