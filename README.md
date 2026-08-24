# Streaming ChatGPT Clone

A full-stack **ChatGPT-style streaming application** built with **Next.js 16, React 19, TypeScript, Clerk, Prisma, PostgreSQL, and the Vercel AI SDK**.

The project focuses on the core engineering behind a modern AI chat application: authenticated users, persistent conversations, database-backed message history, real-time token streaming, conversation management, and a responsive chat interface.

> **Project name:** ChaiGPT / Streaming ChatGPT Clone

---

## 🚀 Why This Project?

This project is more than a static ChatGPT UI. It demonstrates how an AI chat product can be structured from the browser to the AI model and database.

The main flow is:

**User → Chat UI → AI SDK → Next.js API Route → OpenAI → Streaming Response → UI → PostgreSQL**

At the same time, conversations and messages are persisted so users can leave and return to previous chats.

---

## ✨ Features

- 🔐 **Authentication with Clerk**
- 👤 Automatic user onboarding/synchronization into PostgreSQL
- 💬 Create and manage multiple conversations
- ⚡ **Streaming AI responses** instead of waiting for the complete answer
- 🤖 OpenAI model integration through the Vercel AI SDK
- 💾 Persistent conversations and messages with Prisma + PostgreSQL
- 📝 Automatic conversation title generation from the first user message
- 📌 Pin conversations
- ✏️ Rename conversations
- 🗑️ Delete conversations
- 📚 Load previous chat history
- 🌓 Light/Dark theme support
- 📱 Responsive sidebar/chat layout
- ⌨️ Enter to send and Shift+Enter for a new line
- 🔄 React Query for conversation data fetching and cache invalidation
- 🧩 Modular feature-based project structure
- 🛡️ Conversation ownership checks to prevent users from accessing another user's chats

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **Next.js 16** | Full-stack React framework |
| **React 19** | UI |
| **TypeScript** | Type safety |
| **Vercel AI SDK** | AI chat state and streaming |
| **OpenAI** | LLM provider |
| **Clerk** | Authentication and user identity |
| **Prisma 7** | ORM and database access |
| **PostgreSQL** | Persistent data storage |
| **@prisma/adapter-pg** | PostgreSQL driver adapter |
| **TanStack React Query** | Client-side server-state management |
| **Tailwind CSS 4** | Styling |
| **shadcn/ui / Base UI** | UI components |
| **next-themes** | Theme management |
| **Bun** | Package manager/runtime |

---

# 🏗️ Architecture

```text
                         ┌─────────────────────┐
                         │       User          │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │  Next.js Chat UI    │
                         │  React + AI SDK     │
                         └──────────┬──────────┘
                                    │
                         POST /api/chat
                                    │
                                    ▼
                    ┌────────────────────────────┐
                    │     Next.js API Route       │
                    │       /api/chat             │
                    │                            │
                    │ • Authenticate user        │
                    │ • Validate conversation    │
                    │ • Load previous messages   │
                    │ • Call AI model             │
                    └─────────────┬──────────────┘
                                  │
                     ┌────────────┴────────────┐
                     │                         │
                     ▼                         ▼
            ┌─────────────────┐       ┌─────────────────┐
            │    PostgreSQL   │       │     OpenAI      │
            │                 │       │                 │
            │ Users           │       │ GPT-4o-mini    │
            │ Conversations   │       │                 │
            │ Messages        │       │ Streaming       │
            └─────────────────┘       └────────┬────────┘
                                               │
                                      Streaming response
                                               │
                                               ▼
                                    ┌─────────────────────┐
                                    │     AI SDK Stream   │
                                    │ createUIMessage...  │
                                    └──────────┬──────────┘
                                               │
                                               ▼
                                    ┌─────────────────────┐
                                    │   Chat Interface    │
                                    │   Live response     │
                                    └─────────────────────┘
```

---

# 🔄 How the Chat Works

When a user sends a message:

### 1. User enters a message

The `ChatComposer` component collects the message.

```text
User types:
"Explain blockchain in simple words"
```

Pressing **Enter** sends the message. **Shift + Enter** creates a new line.

### 2. AI SDK sends the request

`ConversationView` uses `useChat()` with `DefaultChatTransport`.

The request is sent to:

```text
POST /api/chat
```

The conversation ID and latest message are included in the request body.

### 3. Server authenticates the request

The API route uses Clerk authentication and then verifies that the conversation belongs to the authenticated user.

This prevents a user from requesting another user's conversation.

### 4. Previous messages are loaded

The application loads the existing conversation history from PostgreSQL using Prisma.

```text
PostgreSQL
   ↓
Prisma
   ↓
loadChatMessages()
   ↓
AI SDK UIMessage[]
```

### 5. The AI model is called

The application uses the Vercel AI SDK:

```text
streamText()
```

The default model configured in the project is:

```text
gpt-4o-mini
```

A conversation can also store an optional model override.

### 6. Response is streamed

Instead of waiting for the complete AI response, the server streams the response back to the browser.

Conceptually:

```text
OpenAI
  │
  ├── token
  ├── token
  ├── token
  ├── token
  └── ...
        ↓
   Browser updates
   message progressively
```

This is what makes the application feel like a real-time ChatGPT experience.

### 7. Final messages are persisted

When the stream finishes, the final UI messages are saved to PostgreSQL.

The application stores both:

- plain text content
- structured AI SDK message parts

This makes the stored messages easier to reconstruct when the conversation is opened again.

---

# 🔐 Authentication & User Onboarding

Authentication is handled by **Clerk**.

The application protects routes through `proxy.ts` and the root layout.

After authentication, `onBoard()` synchronizes the Clerk user with the local Prisma `User` table.

```text
Clerk User
    │
    ▼
onBoard()
    │
    ▼
Prisma User
```

The local user record contains:

- Clerk user ID
- Email
- First name
- Last name
- Profile image
- Created/updated timestamps

This gives the application its own database-level user relationship while Clerk remains responsible for authentication.

---

# 🗄️ Database Design

The application uses PostgreSQL with Prisma.

### User

```text
User
 ├── id
 ├── clerkId
 ├── email
 ├── firstName
 ├── lastName
 └── imageUrl
```

### Conversation

```text
Conversation
 ├── id
 ├── userId
 ├── title
 ├── model
 ├── systemPrompt
 ├── isPinned
 ├── isArchived
 └── lastMessageAt
```

### Message

```text
Message
 ├── id
 ├── conversationId
 ├── role
 ├── status
 ├── content
 ├── parts
 └── metadata
```

Relationship:

```text
User
 │
 └───< Conversation
          │
          └───< Message
```

Deleting a conversation also removes its related messages through the configured cascade relationship.

---

# 📁 Project Structure

```text
Streaming-ChatGPT-Clone/
│
├── app/
│   ├── (auth)/
│   │   └── sign-in/
│   │
│   ├── (root)/
│   │   ├── c/[id]/
│   │   │   └── page.tsx
│   │   ├── layout.tsx
│   │   └── page.tsx
│   │
│   ├── api/
│   │   └── chat/
│   │       └── route.ts
│   │
│   └── layout.tsx
│
├── components/
│   ├── ai-elements/
│   │   ├── conversation.tsx
│   │   ├── loader.tsx
│   │   └── message.tsx
│   │
│   ├── providers/
│   │   ├── query-provider.tsx
│   │   └── theme-provider.tsx
│   │
│   └── ui/
│
├── features/
│   ├── ai/
│   │   ├── actions/
│   │   │   └── chat-store.ts
│   │   └── utils/
│   │       └── model.ts
│   │
│   ├── auth/
│   │   ├── action/
│   │   │   └── onboard.ts
│   │   └── require-user.ts
│   │
│   ├── conversation/
│   │   ├── actions/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── utils/
│   │
│   ├── home/
│   │   └── actions/
│   │
│   └── messages/
│       ├── actions/
│       └── hooks/
│
├── lib/
│   ├── db.ts
│   ├── utils.ts
│   └── generated/
│       └── prisma/
│
├── prisma/
│   ├── migrations/
│   └── schema.prisma
│
├── proxy.ts
├── prisma.config.ts
├── next.config.ts
├── package.json
└── bun.lock
```

---

# 🧠 Important Engineering Decisions

## Feature-based architecture

Business functionality is grouped under `features/` rather than putting everything inside one large `app` directory.

For example:

```text
features/
├── ai/
├── auth/
├── conversation/
├── home/
└── messages/
```


---

# ⚙️ Environment Variables

Create a `.env` file in the project root:

```env
DATABASE_URL="your_postgresql_connection_string"

OPENAI_API_KEY="your_openai_api_key"

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="your_clerk_publishable_key"
CLERK_SECRET_KEY="your_clerk_secret_key"
```

> Never commit `.env` files or API keys to GitHub.

The project `.gitignore` already excludes environment files.

---

# 📦 Installation

This project uses **Bun 1.3.14**.

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Streaming-ChatGPT-Clone.git
cd Streaming-ChatGPT-Clone
```

### 2. Install dependencies

```bash
bun install
```

### 3. Configure environment variables

Create:

```text
.env
```

and add the required credentials.

### 4. Generate Prisma Client

```bash
bunx prisma generate
```

### 5. Run database migrations

For local development:

```bash
bunx prisma migrate dev
```

### 6. Start the development server

```bash
bun run dev
```

Open:

```text
http://localhost:3000
```

---

# 🧪 Useful Commands

### Development

```bash
bun run dev
```

### Production build

```bash
bun run build
```

### Start production server

```bash
bun run start
```

### Lint

```bash
bun run lint
```

### Prisma

```bash
bunx prisma generate
bunx prisma migrate dev
bunx prisma studio
```

### Processing

```text
Authenticate
    ↓
Validate request
    ↓
Verify conversation ownership
    ↓
Load previous messages
    ↓
Save user message
    ↓
Convert UI messages → model messages
    ↓
streamText()
    ↓
Stream response
    ↓
Persist final messages
```

# 🎨 UI & UX

The UI is built with reusable components and supports:

- Responsive sidebar
- Dark/light mode
- Loading states
- Streaming assistant responses
- Markdown-style AI response rendering
- Auto-scroll conversation experience
- Keyboard-friendly message composition
- Toast-based error feedback

---

# 🔒 Security Considerations

The project follows several important security practices:

- Authentication through Clerk
- Protected application routes
- Server-side authorization
- Conversation ownership validation
- Environment variables for secrets
- API keys kept outside source control
- Database relationships with cascade handling

The AI assistant also displays a warning that generated information may contain mistakes and should be verified when important.

---

# 🚀 Deployment

The application can be deployed to a Next.js-compatible hosting platform such as Vercel.

Before deployment:

1. Create a production PostgreSQL database.
2. Configure Clerk production credentials.
3. Configure the OpenAI API key.
4. Add environment variables to the hosting platform.
5. Run the production build.
6. Apply production Prisma migrations.

Example:

```bash
bun run build
bun run start
```

For production database migration workflows, use the appropriate Prisma deployment command rather than development migrations.

---

# 📈 Possible Future Improvements

The current architecture can be extended with:

- Model selector in the UI
- Multiple AI providers
- File/document uploads
- RAG with vector search
- Tool calling
- Web search
- Voice input/output
- Message regeneration
- Edit-and-resend messages
- Conversation search
- Usage/token tracking
- Rate limiting
- AI response feedback
- Observability and logging
- Production streaming/error recovery
- Automated tests
- CI/CD pipeline

---

# 🎯 What This Project Demonstrates

This project demonstrates practical experience with:

- Full-stack Next.js development
- TypeScript
- AI/LLM application development
- Streaming AI responses
- OpenAI integration
- Vercel AI SDK
- Authentication and authorization
- PostgreSQL database design
- Prisma ORM
- Server Actions
- Next.js API routes
- React Query
- Modular feature architecture
- State management
- Responsive UI development
- Secure environment configuration

