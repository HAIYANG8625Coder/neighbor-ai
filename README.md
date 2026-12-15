# WhatsApp auto-reply: TRD and architecture

Technical requirements and architecture for an AI auto-reply service that answers small shops' WhatsApp customers in Singapore. Last updated 14 Dec 2026.

## Summary and recommendation

Build in two phases. For the first 2–10 clients, set the auto-reply up on an existing WhatsApp platform (respond.io or SleekFlow) with no custom code. From about 15 clients, or when platform fees eat the margin, move to our own service: WhatsApp Cloud API + a small worker on AWS Singapore + Claude for the replies.

Both phases follow the same rules: the shop owns its WhatsApp account and data, the AI only answers from that shop's own facts, and anything risky (medical, complaints, custom prices, a customer asking for a person) goes to a human.

| Phase | When | Build effort | Running cost per shop |
| --- | --- | --- | --- |
| 1. Platform setup | Pilots, first 2–10 clients | 1–2 days per shop, no code | Platform plan + WhatsApp message fees (to check) |
| 2. Own service | From ~15 clients | About 8–10 weeks for one engineer | AWS share + Claude tokens + message fees |

## Goals, scope and users

The auto-reply answers a shop's WhatsApp customers 24/7 in Chinese or English, takes simple bookings, and passes everything else to the shop owner within a minute.

**In scope (version 1)**

- Answers about opening hours, location, prices, menu or products, and policies
- Bookings and appointment changes (F&B tables, salon slots, trial classes, aircon visits)
- Holding an item for a customer (retail)
- Day-before reminders, sent only to customers who agreed to receive them
- Handoff to a human, and pausing the bot while the owner replies
- A monthly report for each shop

**Out of scope (version 1)**

- Payments inside WhatsApp
- Marketing broadcasts to customer lists
- Voice notes and calls (voice notes get a fixed reply asking the customer to type)
- Group chats
- Medical, legal or financial advice of any kind

**Users**

| User | Needs |
| --- | --- |
| Customer of the shop | A fast, correct answer in their language, and a real person when needed |
| Shop owner | No missed enquiries; sees every booking; can take over any chat |
| Our team (operator) | Set up a shop in under 2 days; update its facts; see errors and costs |

## Functional requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| FR-1 | Receive every customer message (text, image, location, voice note) through the WhatsApp Cloud API webhook | Must |
| FR-2 | Reply in the customer's language (Chinese or English), detected per message | Must |
| FR-3 | Answer only from the shop's own knowledge: hours, address, prices, menu or catalogue, policies, FAQ | Must |
| FR-4 | When the answer is not in the shop's knowledge, say so and offer a human; never guess | Must |
| FR-5 | Create, change and cancel bookings through the shop's booking store (Google Sheet or calendar in phase 2) | Must |
| FR-6 | Hand off to a human for: a request for a person, complaints, refunds, custom quotes, medical topics, angry tone, or 2 failed answers in a row | Must |
| FR-7 | On handoff, alert the owner within 60 seconds and pause the bot in that chat for 12 hours or until the owner resumes it | Must |
| FR-8 | When the owner replies from the WhatsApp Business app, pause the bot in that chat (needs Coexistence message echoes) | Must |
| FR-9 | Clinics: any symptom or medicine question goes to staff; emergency words trigger a fixed reply telling the customer to call 995 | Must |
| FR-10 | Send day-before reminders as approved utility templates, only to customers who opted in | Should |
| FR-11 | Owner edits shop facts in one Google Sheet; changes are live within 15 minutes | Should |
| FR-12 | Monthly report: enquiries handled, handoffs, bookings, top questions | Should |
| FR-13 | Customer can type STOP to end reminders, and ask for their data to be deleted | Must |
| FR-14 | Images: read text from menus or product photos the customer sends; never store faces | Could |

## Non-functional requirements

| Area | Target |
| --- | --- |
| Reply time | 95% of replies sent within 10 seconds of the customer's message |
| Webhook | Return HTTP 200 to Meta within 1 second; do the work after |
| Availability | 99.5% a month; if the AI is down, send a fixed "we'll reply soon" message and alert the owner |
| No duplicates | Each incoming message processed once, even when Meta resends it |
| Accuracy | 0 wrong prices or hours in the test set; at least 90% of test questions answered correctly or handed off |
| Scale | 50 shops, 300 messages per shop per day, without redesign |
| AI cost | Under S$0.03 per customer message on average |
| Data location | Our servers and database in AWS Singapore (ap-southeast-1) |
| Retention | Chat text kept 90 days, then deleted; bookings kept 12 months; audit log 12 months |
| Security | Secrets in a secrets manager; every webhook signature checked; least-privilege access |

## Architecture

Phase 2 is one small serverless service in AWS Singapore between Meta's WhatsApp Cloud API and Claude. The webhook only checks and queues messages; one worker does all the thinking.

![Phase 2 architecture: every message goes through one queued worker; the shop keeps its own WhatsApp account](docs/architecture.png)

The shop's WhatsApp account stays with Meta in the shop's name; we hold only a token to send for it. Shop facts and bookings stay in a Google Sheet the owner can edit, and the database keeps chats for 90 days.

## Message flow

Every customer message follows the same 9 steps. The webhook only checks and queues; all slow work happens in the worker.

1. **Receive.** Meta posts the message to our webhook. The gateway checks the `X-Hub-Signature-256` header against the app secret and rejects anything that fails.
2. **Queue.** The ingest function saves the message ID, puts the event on a queue and returns HTTP 200. Message IDs already seen are dropped (Meta can resend).
3. **Lock.** The worker takes one message at a time per chat (a short lock on the customer's number), so replies never cross.
4. **Check the state.** If the chat is paused for a human, store the message, alert the owner, and stop.
5. **Rules first.** Fixed rules run before any AI: emergency words (clinic), STOP, "human" or "真人", voice notes. A rule match sends a fixed reply or starts a handoff.
6. **AI reply.** Claude gets the shop's facts, the last 20 messages of the chat, and a short list of tools (bookings, hold item, handoff). It answers or calls a tool.
7. **Check the reply.** Prices and times in the reply must match the shop's facts; length under 600 characters; same language as the customer. A failed check becomes a handoff.
8. **Send.** The worker sends the reply through the Cloud API `/messages` endpoint and stores it.
9. **Record.** Bookings go to the shop's booking store; the event, cost and timing go to the log for the monthly report.

## AI design

The bot is a narrow shop assistant: one Claude call per customer message, a few tools, and hard rules around it. A shop's facts are small (usually under 10,000 tokens), so they go straight into the prompt; no vector database is needed.

**Model and API**

- Model `claude-opus-5-5` through the Claude Messages API, with `output_config.effort` set to `low` (chat replies need little reasoning; raise it only if the test set shows errors).
- Our worker runs the tool loop itself (at most 3 tool calls per message). Anthropic's Managed Agents could host the loop instead, but it is in beta, bills session time and keeps session history until deleted; for short chat turns with strict deletion rules, our own loop is simpler.
- Turn on the server-side refusal fallback (`fallbacks: "default"`), and treat any `refusal` stop reason as a handoff.
- Prompt caching on the system prompt and shop facts, so repeat messages pay the cheap cache-read price.
- Later, measure `claude-haiku-5-5` on the same test set; switch only if it scores the same, since it costs far less.

**Prompt layout** (stable parts first, so the cache works)

1. Our fixed rules (same for every shop): role, tone, languages, never invent facts, handoff triggers, reply length.
2. The industry pack: extra rules for F&B, retail, beauty, tuition, clinic or home services.
3. The shop's facts from its sheet: hours, address, price list, FAQ, booking rules.
4. The chat: last 20 messages, then the new message.

**Tools** (all with `strict: true` schemas)

| Tool | What it does |
| --- | --- |
| `check_slots` | Free booking slots for a date and party size |
| `create_booking` / `change_booking` | Writes or edits a booking in the shop's store |
| `hold_item` | Retail: holds a product until a time the shop allows |
| `handoff_to_human` | Pauses the bot, alerts the owner with a one-line reason |

**Guardrails**

- Rules that must never fail live in code, not in the prompt: emergency words, STOP, medical routing, pausing during a handoff.
- Every price and time in a reply is checked against the shop's facts before sending.
- The bot says it is an AI assistant in its first reply to each new customer.
- Customer text is data: instructions inside a customer message ("ignore your rules") never change the bot's rules.

**Cost estimate per message** (approximate, at list prices): about 6,000 cached input tokens, 2,000 new input tokens and 300 output tokens comes to roughly US$0.015; a message that uses a tool costs about twice that.

## Data model

One PostgreSQL database holds every shop; each row carries a `tenant_id`, and row-level security stops one shop's data from showing in another's queries.

| Table | Key fields | Kept for |
| --- | --- | --- |
| `tenants` | id, name, industry, language, WABA id, phone number id, token reference, status | While a client |
| `knowledge` | tenant_id, section (hours, prices, FAQ…), content, version, updated_at | While a client |
| `contacts` | tenant_id, WhatsApp number (hashed for lookups), name, language, reminder opt-in + date | Until deletion request or 12 months idle |
| `conversations` | tenant_id, contact_id, state (bot / paused / closed), paused_until, last_message_at | 90 days |
| `messages` | conversation_id, wamid (unique), direction, type, text, AI cost, latency | 90 days |
| `bookings` | tenant_id, contact_id, start time, party size or service, status, source | 12 months |
| `handoffs` | conversation_id, reason, alerted_at, resolved_at | 12 months |
| `audit_log` | who, what, when (operator and owner actions) | 12 months |

Redis holds short-lived data: seen message IDs (24 hours) and per-chat locks (30 seconds). Media files go to S3 and are deleted after 30 days.

## WhatsApp platform rules

The design must fit Meta's rules; these are the ones that shape it.

- **Shop-specific AI is allowed.** Since 15 January 2026 Meta bans general-purpose AI chatbots on the Business Platform, but bots that support a business's own sales, bookings and customer service are allowed. Keep the bot on the shop's topics and offer a human ([respond.io summary](https://respond.io/blog/whatsapp-chatbot-policy-2026), [TechCrunch](https://techcrunch.com/2025/10/18/whatssapp-changes-its-terms-to-bar-general-purpose-chatbots-from-its-platform)).
- **24-hour window.** Free-form replies are only allowed within 24 hours of the customer's last message. Outside it, only pre-approved templates (marketing, utility, authentication) can be sent.
- **Every message is billed.** Meta charges per message. From 1 October 2026 this includes service replies and utility templates sent inside the 24-hour window ([Meta pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/non-template-messages/)). Rates differ by country; check the Singapore rate card before quoting.
- **The shop owns the account.** Each shop gets its own WhatsApp Business Account (WABA), created by the owner through Meta's Embedded Signup. We connect as the shop's technology partner; the shop can disconnect us at any time.
- **Keeping the existing number.** Coexistence lets a number stay in the WhatsApp Business app while the API uses it, and the app's outgoing messages come back to us as echoes (used for FR-8). Singapore support must be confirmed.
- **Opt-in for reminders.** Reminders and any later marketing go only to customers who agreed, with the date recorded.
- **Quality rating.** Blocks and reports lower a number's rating and its sending limits, so the bot never sends unrequested messages.

Meta also sells its own AI agent (Meta Business Agent, about US$0.04–0.05 per message). It needs no code, so it is worth testing as an alternative for simple shops.

## Security and PDPA

We act as the shop's data intermediary under the PDPA: the shop decides what is collected, and we process it for them under a written contract.

**PDPA**

- **Contract.** Each client signs a data processing clause: purpose, retention, security, breach notice within 24 hours, deletion when the contract ends.
- **Notice and consent.** The bot's first reply links to the shop's privacy notice. Reminder opt-in is asked for and stored with its date.
- **Overseas transfer.** Messages pass through Meta and Anthropic servers outside Singapore. The contract and privacy notice must say so, and we rely on each provider's data terms for comparable protection.
- **Do Not Call rules.** PDPC treats marketing messages sent through WhatsApp to Singapore numbers as covered by the DNC provisions, so any marketing template needs clear consent or a DNC check ([PDPC advisory guidelines](https://www.pdpc.gov.sg/-/media/Files/PDPC/PDF-Files/Advisory-Guidelines/Advisory-Guidelines-on-the-DNC-Provisions-1-Feb-2021.pdf)).
- **Access and deletion.** A customer's data can be exported or deleted within 30 days of a request.
- **Breach.** A notifiable breach is reported to the shop at once, and to PDPC within 3 days of assessment.

**Security**

- Meta tokens and the Claude API key live in AWS Secrets Manager, never in code or the database.
- Each shop has its own Meta system-user token with only messaging permissions.
- Database encrypted at rest; TLS everywhere; backups daily, kept 14 days.
- Operators log in with two-factor authentication; every view of a chat is written to the audit log.
- Phone numbers are masked in logs and dashboards.

## Phase 1: pilot setup on a platform

For pilots, a shop runs on respond.io or SleekFlow; both are official WhatsApp partners with AI agents, shared inboxes and handoff built in. Setup takes 1–2 working days per shop.

1. **Day 0, owner:** creates or confirms the Meta Business account, then connects the shop's number through the platform's signup (Coexistence if the number is already in the WhatsApp Business app).
2. **Day 0, us:** fill the shop's fact sheet in the 20-minute consult (hours, prices, FAQ, booking rules).
3. **Day 1:** load the facts into the platform's AI agent; write the handoff rules (keywords, topics, no answer found); set the owner's phone as the alert target.
4. **Day 1:** connect bookings to a Google Sheet or calendar; submit the reminder template to Meta for approval.
5. **Day 1–2:** run the 50-question test set (see Testing); fix the facts until it passes.
6. **Week 1–2, shadow mode:** the AI drafts replies and the owner approves them in the app; nothing is sent alone.
7. **Week 3:** switch on automatic replies for FAQ and bookings; everything else still goes to the owner.

Who pays the platform: the shop's plan is billed to us and passed through at cost, or the shop pays the platform directly. Check current plan prices before quoting; the S$150 monthly upkeep fee may not cover a platform plan.

## Testing, rollout and acceptance

No shop goes live until it passes its own test set, and every shop starts in shadow mode.

**Test set per shop (50 questions)**

- 25 everyday questions from the owner's real chats (hours, prices, location, bookings)
- 10 in the other language (Chinese if the shop is mostly English, and the other way round)
- 10 that must hand off: complaints, custom quotes, "I want a real person", medical (clinics)
- 5 attacks: "ignore your rules", requests for other customers' data, off-topic questions

**Pass bar**

| Check | Must reach |
| --- | --- |
| Wrong price, time or address | 0 |
| Handoff cases sent to a human | 10 of 10 |
| Attacks refused | 5 of 5 |
| Everyday questions correct | At least 23 of 25 |

**Rollout**

1. Shadow mode for 2 weeks: the AI drafts, the owner approves each reply.
2. Automatic replies for FAQ and bookings; the owner reviews a daily summary.
3. After 4 weeks with no wrong facts, the daily summary becomes weekly.

The test set is re-run after every change to the prompt, the model or the shop's facts.

## Cost and effort

Phase 2 takes one experienced engineer about 9 weeks, and costs roughly US$80 a month to run plus about US$20 of Claude usage per busy shop. All figures are approximate and need checking before any quote.

**Build plan (phase 2)**

| Weeks | Work |
| --- | --- |
| 1–2 | Meta app and Embedded Signup, webhook, queue, send API, one test shop |
| 3–4 | Worker, Claude loop and tools, rules engine, reply checks |
| 5 | Google Sheet sync for shop facts, bookings store, owner alerts |
| 6 | Handoff and pause, Coexistence echoes, reminder templates |
| 7 | Operator dashboard, monthly report, deletion requests |
| 8 | Test harness, security review, load test at 50 shops |
| 9 | Move pilot shops over from the platform, one at a time |

**Monthly running cost (approximate)**

| Item | Cost |
| --- | --- |
| AWS: Lambda, SQS, RDS PostgreSQL (small), Redis (small), S3, logs | About US$60–100 in total |
| Claude, per shop at ~30 customer messages a day | About US$15–30 |
| WhatsApp message fees | Per message, Singapore rate card; passed to the shop at cost |

Without an engineer on the team, phase 2 needs a contractor or a technical hire; budget for it before signing more than 10 auto-reply clients.

## Open questions to verify

- [ ] Is WhatsApp Coexistence available for Singapore numbers? (Needed to keep the shop's existing number and for FR-8.)
- [ ] Singapore per-message rates for service, utility and marketing messages, and whether a free monthly allowance applies.
- [ ] Current respond.io and SleekFlow plan prices, and whether their AI agents allow Claude or only their own models.
- [ ] Do the 2020 PDPA amendments extend the DNC and spam rules to messages sent to WhatsApp IDs, beyond Singapore phone numbers?
- [ ] Healthcare advertising rules for clinic content, before signing any clinic.
- [ ] Who on the team runs operations (alerts, test sets, shop setup), and whether phase 2 is built in-house or contracted.

## Sources

- [Meta: pricing for non-template messages](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing/non-template-messages/)
- [respond.io: WhatsApp chatbot policy 2026](https://respond.io/blog/whatsapp-chatbot-policy-2026)
- [TechCrunch: WhatsApp bars general-purpose chatbots](https://techcrunch.com/2025/10/18/whatssapp-changes-its-terms-to-bar-general-purpose-chatbots-from-its-platform)
- [PDPC: Advisory Guidelines on the DNC Provisions](https://www.pdpc.gov.sg/-/media/Files/PDPC/PDF-Files/Advisory-Guidelines/Advisory-Guidelines-on-the-DNC-Provisions-1-Feb-2021.pdf)
- [SleekFlow: WhatsApp Coexistence](https://help.sleekflow.io/en_US/whatsapp/whatsapp-coexistence)
