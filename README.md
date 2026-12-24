# AI Chatbot Development Demo — Website Support & Lead Capture (Sample)

**Sample / concept project by [Saad Solutions](https://www.guru.com/freelancers/saad-solutions).**
NexaHome Living is a fictional store created for this demonstration. Every product, price, policy and order in the demo is invented, and no real customer data is collected. This is not presented as client work.

![Chatbot demo screenshot](assets/screenshot-chat.png)

## What this is

A working, single-file web chat widget demo showing the experience your customers get from an AI chatbot on your website — with the same conversation design adapted for WhatsApp Business in a live build. Open it, ask questions, check a sample order and capture a lead, exactly as a visitor would.

## Features shown

- **Instant FAQ answers** — shipping, returns, payment, opening hours and product help, answered from approved business content
- **Order-status lookup** — type a sample order code (`NX-1042` or `NX-2087`) and get a status reply in chat
- **Lead capture inside the chat** — "Get a callback" collects name and email, validates them, saves to browser `localStorage` and shows them in the demo lead panel
- **Quick-reply buttons** — one-tap common questions for mobile visitors
- **Typing indicator** and natural message pacing
- **Keyword / intent matching with a helpful fallback** — unknown questions never hit a dead end
- **Human handoff message** — the bot hands over gracefully when a person is needed

## How to run / view

No build step, no dependencies, no API key:

1. Download or clone this repository.
2. Open `index.html` in any modern browser.
3. Try: `Where is order NX-1042?`, `What is your returns policy?`, or tap **Get a callback**.

Add `?demo=1` to the URL to load the sample conversation shown in the screenshot.

## Honest limitations of this sample

- The demo uses **rule-based keyword matching with sample responses** so it runs anywhere with no API key. It understands the topics listed above, not free-form language.
- Orders, products and policies are **fictional sample data**; the lead panel saves only in your own browser.
- A **live client build** connects the ChatGPT / OpenAI API so the bot answers naturally from your website, documents and product catalogue, connects **WhatsApp Business** for messaging, and sends captured leads to your CRM, email or spreadsheet. Order lookup connects to your real store or order system.
- Final scope, channels and integrations are agreed per project; third-party API or WhatsApp platform fees, if any, are paid by the client directly to the provider.

## Conversation flow

![Conversation flow diagram](assets/flow-diagram.png)

## Want this for your business?

I build website and WhatsApp chatbots around your real content: your FAQs, products, policies and tone of voice — with lead capture and human handoff built in from day one.

**Hire Saad Solutions on Guru:** https://www.guru.com/freelancers/saad-solutions
