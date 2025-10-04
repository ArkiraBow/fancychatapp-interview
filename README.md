# Fancy Chat App

A beautiful, modern chat application built with Next.js 15, TypeScript, and Tailwind CSS. Features AI-powered responses from multiple models via OpenRouter.

## Features

- 🎨 Beautiful, responsive UI with dark mode support
- 💬 AI-powered responses via OpenRouter
- 📝 Full chat history
- 🚫 Disabled submit button during message processing
- ⚡ Fast and smooth user experience with Turbopack
- 🔒 Secure API key handling

## Getting Started

### 1. Configure OpenRouter API

Get your API key from [OpenRouter](https://openrouter.ai/):
1. Sign up at https://openrouter.ai/
2. Get your API key from the dashboard
3. Open `.env.local` file in the root directory
4. Replace `your_openrouter_api_key_here` with your actual API key:

```env
OPENROUTER_API_KEY=sk-or-v1-xxxxxxxxxxxxx
OPENROUTER_MODEL=openai/gpt-3.5-turbo
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### 2. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to start chatting!

## Available Models

You can change the model in `.env.local`. Some popular options:
- `openai/gpt-3.5-turbo` (default, fast and affordable)
- `openai/gpt-4` (more capable, higher quality)
- `anthropic/claude-3-opus` (excellent for creative tasks)
- `meta-llama/llama-3-70b-instruct` (open-source alternative)

See all available models at https://openrouter.ai/models

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
