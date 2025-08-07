# AskUp Core

AskUp Core contains the foundational code, logic, and user interface for **AskUp** — an AI-powered vendor tool delivered through WhatsApp. AskUp aims to empower small businesses and vendors by automating routine tasks and providing seamless access to inventory, ordering, and customer support via a simple chat interface.

## Why AskUp?

Many street vendors and small shops rely on manual processes for orders, stock management, and customer communication. Existing POS systems are either too expensive or require hardware and internet connectivity they don't have. AskUp solves this by leveraging the ubiquity of WhatsApp to offer:

- 📦 **Inventory management** through chat commands.
- 📾 **Order processing** and simple checkout flows.
- 🤖 **AI‑driven responses** for FAQs and customer support.
- 🔔 **Notifications & reminders** for restocking and pending orders.

By meeting vendors where they already are — WhatsApp — AskUp reduces friction and accelerates adoption.

## Tech Stack

- **Backend:** Node.js, Express, Supabase (PostgreSQL), OpenAI GPT models.
- **Messaging:** Twilio WhatsApp API.
- **Frontend:** Next.js + Tailwind CSS admin dashboard for configuration.
- **Infrastructure:** Vercel, Netlify Functions for serverless endpoints.

## Planned Features

- ✅ Quick add/update of products via chat.
- ✅ Customer order summaries and receipts.
- 🔒 Role-based access for multiple staff.
- 🌐 Multilingual support (English, Telugu, Hindi).
- 📊 Analytics dashboard for sales and inventory trends.

## Roadmap

| Phase           | Focus                                      |
|-----------------|--------------------------------------------|
| **MVP**         | Basic inventory & order management via WhatsApp |
| **Beta Release**| Add AI FAQ bot + admin dashboard           |
| **v1.0**        | Payment gateway integration & analytics    |
| **v2.0**        | Offline mode & support for more messaging platforms |

## Contributing

Contributions are welcome! Please open an issue to discuss improvements or feature requests before submitting a pull request.
