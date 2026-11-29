# HabeshaDesk

HabeshaDesk is a multi-tenant omnichannel customer support and messaging platform built for businesses. It features a unified inbox for WhatsApp, Telegram, Messenger, Email, and Web Chat, AI agent bots, automation workflows, a multilingual help center, campaigns, and real-time analytics.

---

## Key Features

### 💬 Omnichannel Support Desk
- **Unified Inbox:** Manage customer conversations from Website Live Chat, Email, WhatsApp, Telegram, Facebook Messenger, Instagram, SMS, and custom API channels in one place.
- **Team Collaboration:** Private notes, `@mentions`, labels, teams, auto-assignment, canned responses, macros, and keyboard shortcuts.
- **Custom Views & Filters:** Organize conversations by status, channel, assignee, or saved filters.

### 🤖 AI & Bot Automation
- **Agent Bots (`Settings → Agent Bots`):** Connect any custom AI service (Gemini, OpenAI, Claude, or workflow tools like n8n) via outgoing webhooks and REST APIs for automated replies and seamless human handoff.
- **Dialogflow & OpenAI Integrations:** Built-in support for automated bot responses and AI-assisted agent replies.
- **Automation Rules & Webhooks:** Trigger custom workflows on conversation and message events.

### 👥 Contacts, Campaigns & Help Center
- **Contacts:** Customer profiles, interaction history, custom attributes, segments, and tags.
- **Campaigns:** Proactive outreach via Live Chat, SMS, and WhatsApp.
- **Help Center:** Built-in knowledge base portal with articles, categories, and multi-language locales (including English `en` and Amharic `am`).
- **Reports:** Real-time overview, conversation, agent, inbox, label, team, and CSAT reports.

---

## Tech Stack
- **Backend:** Ruby on Rails, Sidekiq, ActionCable (WebSockets)
- **Frontend:** Vue 3, Vite, Tailwind CSS
- **Database & Cache:** PostgreSQL, Redis

---

## Local Development Setup

### Prerequisites
- **Ruby:** `3.4.13` (via `rbenv`, see `.ruby-version`)
- **Node.js:** `v24.x` and **pnpm** (`10.x`)
- **PostgreSQL** and **Redis** running locally
- **Overmind** (for running `Procfile.dev`)

### 1. Install Dependencies
```bash
eval "$(rbenv init -)"
bundle install
pnpm install
```

### 2. Configure Environment
Update `.env` for local development:
```env
FRONTEND_URL=http://localhost:3000
RAILS_ENV=development
RAILS_MAX_THREADS=16
WEB_CONCURRENCY=2
REDIS_URL=redis://localhost:6379
POSTGRES_HOST=localhost
```

### 3. Prepare Database
```bash
eval "$(rbenv init -)"
bundle exec rails db:prepare
bundle exec rails db:seed
```

### 4. Start the Application
```bash
overmind start -f Procfile.dev
```
This starts:
- `backend` — Rails API & web server on `http://localhost:3000`
- `worker` — Sidekiq background job processor
- `vite` — Vite dev server for frontend assets

Open **http://localhost:3000** in your browser.

---

## Useful Commands

```bash
# Run Ruby tests
bundle exec rspec spec/path/to/file_spec.rb

# Lint Ruby
bundle exec rubocop

# Lint Frontend
pnpm eslint

# Run Frontend tests
pnpm test
```

---

## License

See [LICENSE](./LICENSE) for license details.
