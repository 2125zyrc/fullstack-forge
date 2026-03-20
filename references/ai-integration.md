# AI Integration Reference — DeepSeek API

## Table of Contents
1. [Architecture Pattern](#architecture-pattern)
2. [AIService Interface](#aiservice-interface)
3. [DeepSeek Provider Implementation](#deepseek-provider)
4. [NestJS Module Wiring](#nestjs-wiring)
5. [Streaming Response Handler](#streaming)
6. [React Streaming Hook](#react-hook)
7. [Environment Config](#environment)

---

## Architecture Pattern

Follow OCP: define an interface, inject the DeepSeek implementation. Future providers (OpenAI, local LLM) only require a new implementation — zero changes to calling code.

```
AIModule
├── IAIService (interface)
├── DeepSeekProvider (implements IAIService)
├── AIController (streams responses to client)
└── AI_SERVICE token (DI binding)
```

---

## AIService Interface

```typescript
// interfaces/i-ai.service.ts
export interface IAIService {
  complete(prompt: string, systemPrompt?: string): Promise<string>;
  stream(prompt: string, systemPrompt?: string): AsyncIterable<string>;
}

export const AI_SERVICE = Symbol('IAIService');
```

---

## DeepSeek Provider Implementation

```typescript
// deepseek.provider.ts
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import OpenAI from 'openai';  // DeepSeek is OpenAI-compatible
import { IAIService } from './interfaces/i-ai.service';

@Injectable()
export class DeepSeekProvider implements IAIService {
  private readonly client: OpenAI;
  private readonly model: string;

  constructor(private readonly config: ConfigService) {
    this.client = new OpenAI({
      apiKey: this.config.get<string>('deepseek.apiKey'),
      baseURL: this.config.get<string>('deepseek.baseUrl'),
    });
    this.model = this.config.get<string>('deepseek.model') ?? 'deepseek-chat';
  }

  async complete(prompt: string, systemPrompt?: string): Promise<string> {
    const response = await this.client.chat.completions.create({
      model: this.model,
      messages: [
        ...(systemPrompt ? [{ role: 'system' as const, content: systemPrompt }] : []),
        { role: 'user', content: prompt },
      ],
    });
    return response.choices[0].message.content ?? '';
  }

  async *stream(prompt: string, systemPrompt?: string): AsyncIterable<string> {
    const stream = await this.client.chat.completions.create({
      model: this.model,
      stream: true,
      messages: [
        ...(systemPrompt ? [{ role: 'system' as const, content: systemPrompt }] : []),
        { role: 'user', content: prompt },
      ],
    });

    for await (const chunk of stream) {
      const content = chunk.choices[0]?.delta?.content;
      if (content) yield content;
    }
  }
}
```

**Required package**: `pnpm --filter api add openai`

---

## NestJS Module Wiring

```typescript
// ai.module.ts
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import deepseekConfig from '../config/deepseek.config';
import { AI_SERVICE } from './interfaces/i-ai.service';
import { DeepSeekProvider } from './deepseek.provider';
import { AIController } from './ai.controller';

@Module({
  imports: [ConfigModule.forFeature(deepseekConfig)],
  controllers: [AIController],
  providers: [
    { provide: AI_SERVICE, useClass: DeepSeekProvider },
  ],
  exports: [AI_SERVICE],
})
export class AIModule {}
```

---

## Streaming Response Handler

```typescript
// ai.controller.ts
import { Controller, Post, Body, Res, Inject } from '@nestjs/common';
import { Response } from 'express';
import { AI_SERVICE, IAIService } from './interfaces/i-ai.service';

@Controller('ai')
export class AIController {
  constructor(
    @Inject(AI_SERVICE) private readonly aiService: IAIService,
  ) {}

  @Post('complete')
  async complete(@Body() body: { prompt: string; systemPrompt?: string }): Promise<{ result: string }> {
    const result = await this.aiService.complete(body.prompt, body.systemPrompt);
    return { result };
  }

  @Post('stream')
  async stream(
    @Body() body: { prompt: string; systemPrompt?: string },
    @Res() res: Response,
  ): Promise<void> {
    res.setHeader('Content-Type', 'text/event-stream');
    res.setHeader('Cache-Control', 'no-cache');
    res.setHeader('Connection', 'keep-alive');

    try {
      for await (const chunk of this.aiService.stream(body.prompt, body.systemPrompt)) {
        res.write(`data: ${JSON.stringify({ chunk })}\n\n`);
      }
      res.write('data: [DONE]\n\n');
    } finally {
      res.end();
    }
  }
}
```

---

## React Streaming Hook

```typescript
// hooks/use-ai-stream.ts
import { useState, useCallback } from 'react';

interface UseAIStreamOptions {
  systemPrompt?: string;
  onComplete?: (fullText: string) => void;
}

export function useAIStream(options: UseAIStreamOptions = {}) {
  const [content, setContent] = useState('');
  const [isStreaming, setIsStreaming] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const stream = useCallback(async (prompt: string) => {
    setContent('');
    setIsStreaming(true);
    setError(null);

    try {
      const response = await fetch('/api/ai/stream', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ prompt, systemPrompt: options.systemPrompt }),
      });

      const reader = response.body!.getReader();
      const decoder = new TextDecoder();
      let fullText = '';

      while (true) {
        const { done, value } = await reader.read();
        if (done) break;

        const lines = decoder.decode(value).split('\n');
        for (const line of lines) {
          if (!line.startsWith('data: ')) continue;
          const data = line.slice(6);
          if (data === '[DONE]') break;

          const { chunk } = JSON.parse(data) as { chunk: string };
          fullText += chunk;
          setContent(prev => prev + chunk);
        }
      }

      options.onComplete?.(fullText);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Stream failed');
    } finally {
      setIsStreaming(false);
    }
  }, [options.systemPrompt]);

  return { content, isStreaming, error, stream };
}
```

```typescript
// Usage in component
export function AIChat() {
  const { content, isStreaming, stream } = useAIStream({
    systemPrompt: 'You are a helpful assistant.',
  });

  return (
    <div>
      <Button onClick={() => stream('Tell me about SOLID principles')} disabled={isStreaming}>
        {isStreaming ? 'Generating...' : 'Ask'}
      </Button>
      <div className="whitespace-pre-wrap">{content}</div>
    </div>
  );
}
```

---

## Environment Config

```typescript
// config/deepseek.config.ts
import { registerAs } from '@nestjs/config';

export default registerAs('deepseek', () => ({
  apiKey: process.env.DEEPSEEK_API_KEY,
  baseUrl: process.env.DEEPSEEK_BASE_URL ?? 'https://api.deepseek.com',
  model: process.env.DEEPSEEK_MODEL ?? 'deepseek-chat',
}));
```

```
# .env.example
DEEPSEEK_API_KEY=sk-...                    # Required
DEEPSEEK_BASE_URL=https://api.deepseek.com # Optional
DEEPSEEK_MODEL=deepseek-chat               # Optional, or deepseek-reasoner
```

**Available models**:
- `deepseek-chat` — fast, general purpose
- `deepseek-reasoner` — slow, complex reasoning (R1)
