# AGrox Chatbot

A modern, elegant chatbot application built with Next.js 15, React 19, TypeScript, and Tailwind CSS. Ready for deployment on Vercel.

## Features

- 🌙 Dark mode by default (comfortable for extended use)
- 💬 Real-time streaming responses
- 📝 Markdown & code block support with syntax highlighting
- 📋 Copy code blocks with one click
- ⚙️ Settings modal for API configuration (Base URL, API Key, Model)
- 💾 Local storage persistence for settings
- 🔄 New chat / Clear conversation
- ⌨️ Keyboard shortcuts (Enter to send, Shift+Enter for new line)
- 📱 Fully responsive design
- ♿ Accessible (ARIA labels, keyboard navigation)

## Tech Stack

- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Markdown**: react-markdown + rehype-highlight + remark-gfm
- **Runtime**: Node.js on Vercel Fluid Compute

## Getting Started

### Prerequisites

- Node.js 22+ installed
- npm, pnpm, yarn, or bun
- An API provider (OpenAI, Anthropic, or any OpenAI-compatible API)

### Local Development

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Configuration

1. Click the **Settings** (gear) icon in the top right
2. Enter your API configuration:
   - **Base URL**: Your API endpoint (e.g., `https://api.openai.com/v1`)
   - **API Key**: Your API key (stored locally in browser only)
   - **Model**: Model identifier (e.g., `gpt-4o-mini`, `gpt-4o`, `claude-3-sonnet`)
3. Click **Save Settings**

Settings are saved to `localStorage` and persist across browser sessions.

## Deployment to Vercel

### Option 1: Deploy via Vercel Dashboard (Recommended)

1. **Push to GitHub**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```

2. **Import to Vercel**:
   - Go to [vercel.com/new](https://vercel.com/new)
   - Click "Import Project" and select your GitHub repository
   - Vercel will auto-detect Next.js settings
   - Click **Deploy**

3. **Done!** Your app will be live at `https://your-project.vercel.app`

### Option 2: Deploy via Vercel CLI

```bash
# Install Vercel CLI globally
npm i -g vercel

# Login to Vercel
vercel login

# Deploy from project directory
vercel

# For production deployment
vercel --prod
```

### Environment Variables (Optional)

No environment variables are **required** for this app to work - all configuration is done client-side and stored in the user's browser localStorage.

However, if you want to pre-configure default values for all users, you can add these to Vercel Project Settings → Environment Variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `NEXT_PUBLIC_DEFAULT_BASE_URL` | Default API base URL | `https://api.openai.com/v1` |
| `NEXT_PUBLIC_DEFAULT_MODEL` | Default model name | `gpt-4o-mini` |

> **Note**: API Keys should NEVER be stored in environment variables for this application, as each user should provide their own.

## Project Structure

```
src/
├── app/
│   ├── api/
│   │   └── chat/
│   │       └── route.ts      # Serverless API route (proxies to external API)
│   ├── components/
│   │   ├── ChatInput.tsx     # Message input with auto-resize textarea
│   │   ├── ChatMessages.tsx  # Message list with markdown rendering
│   │   └── SettingsModal.tsx # Settings dialog with validation
│   ├── globals.css           # Global styles + Tailwind
│   ├── layout.tsx            # Root layout
│   ├── page.tsx              # Main page component
│   └── types.ts              # TypeScript types
├── vercel.json               # Vercel configuration
├── package.json
├── tsconfig.json
├── tailwind.config.ts
└── next.config.ts
```

## API Route Details

The `/api/chat` route acts as a proxy to avoid CORS issues when calling external APIs from the browser. It:

- Accepts streaming requests from the client
- Forwards to the configured Base URL with the API Key
- Streams the response back to the client
- Runs on Node.js runtime (not Edge) for full compatibility
- Has a 300-second max duration for long responses

## Customization

### Theming

Edit `src/app/globals.css` to customize the color scheme. The app uses CSS variables for all colors.

### Adding Models

Update the model input placeholder or add a dropdown in `SettingsModal.tsx` with your preferred models.

## License

MIT License - feel free to use this for your own projects!

---

**Built with ❤️ for Vercel deployment**