# Advanced AI Chatbot with OpenRouter Models + Gemini Fallback, Web Search &amp; Node Flows

A modern, responsive AI chatbot with **OpenRouter model support** (100+ LLMs), Gemini fallback, Google web search, node/graph flows (xyFlow), and advanced AI UI elements. Built with Next.js 16, React 19, AI SDK 6. Mobile-first glassmorphism design.

## 🚀 Features

### Core Functionality

- **Real-time Streaming**: Instant AI responses streamed from Gemini 2.5 Flash
- **Model Selector**: Switch 100+ OpenRouter models or Gemini via dropdown
- **Web Search**: Auto Google search on user queries (top 5 results)
- **Node Flows**: Visual graphs w/ nodes, edges, panels (xyflow)
- **Rich AI UI**: Chain-of-thought, artifacts, tools, citations, code blocks
- **Voice & Retry**: Speech input + copy/retry

### User Experience

- **Responsive Design**: Mobile-first approach with adaptive layouts
- **Voice Input**: Integrated voice-to-text functionality for mobile devices
- **Smooth Animations**: Framer Motion-powered transitions and interactions
- **Glassmorphism Theme**: Modern UI with neon effects and glass-like elements
- **Input Validation**: Prevents empty messages with user-friendly alerts
- **Welcome Messages**: Contextual greetings for new conversations

### Technical Highlights

- **Streaming API**: Efficient backend-to-frontend data streaming
- **Component Architecture**: Modular, reusable React components
- **TypeScript**: Full type safety throughout the application
- **Tailwind CSS**: Utility-first styling with custom animations
- **AI SDK Integration**: Seamless connection to Google's AI services

## 🛠️ Tech Stack

### Frontend

- **Next.js 16.1.1**: React framework with App Router
- **React 19.2.3**: UI library with modern hooks
- **TypeScript**: Type-safe JavaScript
- **Tailwind CSS v4**: Utility-first CSS framework
- **Framer Motion**: Animation library for smooth transitions
- **Radix UI**: Accessible UI primitives
- **Lucide Icons**: Beautiful, consistent icon set

### Backend & AI

- **AI SDK 6**: Streaming/text/rag w/ sources/reasoning
- **OpenRouter**: 100+ models via OpenAI-compatible API (openrouter.ai)
- **Google Gemini 2.5 Flash**: Fallback + Custom Search for web results
- **@xyflow/react**: Node/graph workflows & AI elements
- **Next.js API**: /api/chat/route.ts w/ model switching

### Development Tools

- **ESLint**: Code linting and formatting
- **PostCSS**: CSS processing
- **TypeScript Compiler**: Type checking

## 📋 Prerequisites

- Node.js (v18 or higher)
- npm or yarn package manager
- API keys (OpenRouter recommended, Google Search required for web search)

## ⚡ Quick Start

### 1. Clone the Repository

# Ready in c:/Users/HP/OneDrive/Desktop/ai-chatbot/

# (Or your project dir)

### 2. Install Dependencies

```bash
npm install
# or
yarn install
```

### 3. Environment Setup

Create a `.env.local` file in the root directory:

```env
OPENROUTER_API_KEY=sk-or-...  # From https://openrouter.ai/keys (pay-as-you-go/free credits)
GOOGLE_SEARCH_API_KEY=...     # Google Custom Search JSON API
GOOGLE_SEARCH_CX=...          # Programmable Search Engine ID
# Optional Gemini fallback:
GOOGLE_GENERATIVE_AI_API_KEY=...
```

**Keys:**

- [OpenRouter](https://openrouter.ai/keys)
- [Google Custom Search](https://programmablesearchengine.google.com) (enable API)
- [Gemini](https://aistudio.google.com/app/apikey)

### 4. Run the Development Server

```bash
npm run dev
# or
yarn dev
```

### 5. Open in Browser

Navigate to [http://localhost:3000](http://localhost:3000) and start chatting!

## 📁 Project Structure

```
ai-chatbot/
├── app/                    # Next.js App Router
│   ├── api/chat/          # Chat API endpoint
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout
│   └── page.tsx           # Main chat page
├── components/            # React components
│   ├── ai-elements/       # AI-specific UI components
│   ├── ui/               # Reusable UI components
│   └── ChatLayout.tsx    # Main layout component
├── lib/                   # Utility functions
├── public/               # Static assets
└── types/                # TypeScript definitions
```

## 🎯 Key Components

### ChatLayout

Responsive layout component with mobile drawer functionality.

### VoiceInputButton

Voice-to-text input with mobile-optimized UX.

### AI Elements

- **Message**: Handles text, sources, and reasoning display
- **Conversation**: Manages chat history and state
- **Loader**: Loading states and animations
- **PromptInput**: Enhanced input with validation

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## 📱 Mobile Responsiveness

The app is fully responsive with:

- Hidden sidebars on mobile (≤640px)
- Slide-in drawers for navigation
- Full-screen chat interface
- Touch-friendly buttons
- Sticky input bar

## 🎨 Design Philosophy

- **Mobile-First**: Optimized for mobile devices first
- **Glassmorphism**: Modern, translucent UI elements
- **Neon Accents**: Subtle glow effects for interactive elements
- **Smooth Animations**: 60fps animations with Framer Motion
- **Accessibility**: WCAG-compliant components via Radix UI

## 🚀 Deployment

### Vercel (Recommended)

1. Connect your GitHub repo to Vercel
2. Add env vars: OPENROUTER_API_KEY, GOOGLE_SEARCH_API_KEY, GOOGLE_SEARCH_CX
3. Deploy automatically on push

### Other Platforms

The app can be deployed to any platform supporting Next.js:

- Netlify
- Railway
- Self-hosted with Docker

## 🤝 Contributing

This is a learning project, but contributions are welcome! Areas for improvement:

- Additional AI model support
- Enhanced conversation persistence
- Advanced file upload handling
- Theme customization options

## 📚 Learning Outcomes

Through building this project, I explored:

- Real-time data streaming in web applications
- Advanced React patterns and hooks
- Mobile-first responsive design
- AI API integration and prompt engineering
- Modern CSS with Tailwind and animations
- TypeScript for scalable development

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- [Vercel AI SDK](https://sdk.vercel.ai/) for seamless AI integration
- [Google Gemini](https://ai.google.dev/) for powerful AI capabilities
- [Next.js](https://nextjs.org/) for the excellent React framework
- [Tailwind CSS](https://tailwindcss.com/) for utility-first styling

---

Built with ❤️ using Next.js, React, AI SDK, OpenRouter & Gemini
