# Setup Guide for Fancy Chat App

## What Was Built

A complete chat application with:
- ✅ Modern, responsive UI with TypeScript
- ✅ AI-powered responses via OpenRouter
- ✅ Backend API route for secure API key handling
- ✅ Full chat history and context awareness
- ✅ Submit button disabled during AI processing

## Project Structure

```
fancychatapp-interview/
├── src/
│   └── app/
│       ├── api/
│       │   └── chat/
│       │       └── route.ts          # Backend API endpoint
│       ├── page.tsx                  # Chat UI (client component)
│       ├── layout.tsx
│       └── globals.css
├── .env.local                        # API keys (DO NOT COMMIT)
├── .env.example                      # Template for environment variables
├── package.json
└── README.md
```

## Quick Start

### Step 1: Get Your OpenRouter API Key

1. Go to https://openrouter.ai/
2. Sign up or log in
3. Navigate to your dashboard and create an API key
4. Copy the key (starts with `sk-or-v1-...`)

### Step 2: Configure Environment Variables

Open `.env.local` and add your API key:

```env
OPENROUTER_API_KEY=sk-or-v1-your-actual-key-here
OPENROUTER_MODEL=openai/gpt-3.5-turbo
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### Step 3: Start the Dev Server

```bash
npm run dev
```

### Step 4: Test the Chat

1. Open http://localhost:3000
2. Type a message in the input field
3. Click the send button or press Enter
4. Watch the AI response appear!

## How It Works

### Frontend (`src/app/page.tsx`)
- User types a message and submits
- Submit button becomes disabled
- Message is sent to `/api/chat` endpoint
- Response is received and displayed
- Button re-enables when complete

### Backend (`src/app/api/chat/route.ts`)
- Receives chat messages from frontend
- Calls OpenRouter API with OpenAI client
- Returns the complete response as JSON
- Handles errors gracefully

### Security
- API key is stored in `.env.local` (not committed to git)
- Backend makes the API call (key never exposed to browser)
- Secure API route with error handling

## Available AI Models

Change the model in `.env.local`:

**Fast & Affordable:**
- `openai/gpt-3.5-turbo` (default)
- `meta-llama/llama-3-8b-instruct`

**High Quality:**
- `openai/gpt-4`
- `openai/gpt-4-turbo`
- `anthropic/claude-3-opus`
- `anthropic/claude-3-sonnet`

**Specialized:**
- `google/gemini-pro` (multimodal)
- `mistralai/mistral-medium` (European alternative)

Full list: https://openrouter.ai/models

## Troubleshooting

### Error: "OpenRouter API key not configured"
- Make sure `.env.local` exists in the project root
- Check that your API key is correct (starts with `sk-or-v1-`)
- Restart the dev server after changing `.env.local`

### Error: "HTTP error! status: 401"
- Your API key is invalid or expired
- Get a new key from https://openrouter.ai/

### Messages not appearing
- Check browser console for errors
- Verify your internet connection
- Make sure you have credits in your OpenRouter account
- Verify the API key is correctly set in `.env.local`

### Submit button stays disabled
- Check if there's a JavaScript error in the console
- Verify the API endpoint is responding

## Next Steps

Ideas to extend the app:
- Add user authentication
- Save chat history to a database
- Add message editing/deletion
- Support file uploads/images
- Add typing indicators
- Support multiple chat sessions
- Add markdown rendering for responses
- Add copy-to-clipboard for messages

## Support

For issues with:
- **Next.js**: https://nextjs.org/docs
- **OpenRouter**: https://openrouter.ai/docs
- **This app**: Check the console logs for error messages

