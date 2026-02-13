# Natiq SaaS Platform - ERD Documentation
## Full Entity & Attribute Description with Justification

---

# TIER 0: SaaS Billing & Plans

---

## 1. Plan

**Why this entity?**
Natiq is a SaaS platform (mentioned in the Business Model document under "Revenue Streams: Monthly/Annual subscriptions"). Every SaaS needs pricing tiers so companies can choose a plan that fits their size and budget. Without this entity, there's no way to differentiate between a small company with 3 agents and a telecom giant with 200 agents.

**Business Reference:** Business Model Resources - Revenue Streams section: "Monthly/annual subscriptions, pay-per-use, setup/customization fees"

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | MongoDB primary key — unique identifier for each plan |
| `name` | String | Human-readable plan name displayed to customers (e.g. "Starter", "Enterprise"). Needed for marketing and UI display |
| `tier` | String (enum) | Machine-readable tier level (free/starter/professional/enterprise). Used in code to check feature access — e.g. `if (tier === 'enterprise') allowVoiceAnalytics()`. Easier than comparing strings like plan names |
| `price` | Number | The cost per billing cycle in the base currency. Required for invoice generation and subscription management. Set to 0 for free tier |
| `billingCycle` | String (enum) | Whether the plan charges monthly or annually. Annual plans typically offer a discount — common SaaS pattern. Determines when invoices are generated |
| `maxAgents` | Number | The maximum number of agent-role users allowed under this plan. This is the primary scaling dimension for a call center SaaS — more agents = higher plan. Enforced when company tries to create new agent users |
| `maxSessionsPerMonth` | Number | Rate limit on chat sessions per month. Prevents free-tier abuse and provides upsell path. A small company may need 500/month, an enterprise needs unlimited |
| `maxKnowledgeItems` | Number | Limit on knowledge base entries (FAQs, packages, policies). Larger knowledge bases = better AI responses, so this is a natural upsell lever |
| `features` | String[] | Array of feature flags enabled for this plan (e.g. "ai_chat", "voice_analytics", "qa_review", "sentiment", "custom_branding"). Flexible array instead of boolean columns — easy to add new features without schema migration |
| `channels` | String[] | Which communication channels are available (e.g. ["web", "telegram", "whatsapp"]). Basic plans may only get web chat, premium gets all channels. Matches the proposal's "omnichannel" positioning |
| `aiEnabled` | Boolean | Whether AI-powered responses are included. Some plans might be manual-only (agents handle everything). Core differentiator from competitors (Proposal: "AI-powered omnichannel contact center") |
| `isActive` | Boolean | Soft delete flag. When a plan is retired, we set this to false instead of deleting — existing subscribers keep their plan, but new companies can't select it |
| `createdAt` | DateTime | Mongoose timestamp — when the plan was created. Useful for auditing pricing changes over time |
| `updatedAt` | DateTime | Mongoose timestamp — last modification date |

---

## 2. Subscription

**Why this entity?**
Links a Company to a Plan with temporal data (when it started, when it expires, trial period). A company can upgrade/downgrade plans over time, so we need a separate entity rather than just putting `planId` on Company. This also enables subscription lifecycle management (trials, renewals, cancellations).

**Business Reference:** Business Model Resources - Revenue Streams: "Monthly/annual subscriptions" + Customer Relationships: "loyalty plans"

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company) | Which company owns this subscription. Every query includes companyId for multi-tenant isolation |
| `planId` | ObjectId (ref: Plan) | Which plan the company is subscribed to. Referenced to get feature limits (maxAgents, channels, etc.) |
| `status` | String (enum) | Current subscription state: **trial** (new signup, limited time), **active** (paying), **past_due** (payment failed, grace period), **expired** (grace period ended), **cancelled** (company chose to leave). Controls platform access — expired/cancelled blocks login for non-essential roles |
| `startDate` | DateTime | When the subscription period began. Used to calculate billing periods and renewal dates |
| `endDate` | DateTime | When the current billing period ends. Null for open-ended active subscriptions. Checked by a cron job to trigger renewal or expiration |
| `trialEndsAt` | DateTime | When the free trial expires. Separate from endDate because a trial converts to active (with new startDate) rather than expiring. Standard SaaS pattern for onboarding |
| `autoRenew` | Boolean | Whether to automatically renew at endDate. Customers can disable this before cancelling — gives them control and reduces churn through "save" flows |
| `cancelledAt` | DateTime | When the company requested cancellation. Null if active. Needed for churn analytics — "when do companies typically cancel?" |
| `createdAt` | DateTime | Record creation timestamp |
| `updatedAt` | DateTime | Last modification timestamp |

---

## 3. Invoice

**Why this entity?**
Every SaaS needs financial records. The Business Model document lists multiple revenue streams (subscriptions, setup fees, add-ons, usage-based). Invoices track what was charged, when, and whether it was paid. Required for accounting, customer billing history, and revenue analytics.

**Business Reference:** Business Model Resources - Revenue Streams: "Setup/customization fees, paid training, advanced analytics reports, API integration fees"

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company) | Tenant isolation — each company sees only their invoices |
| `subscriptionId` | ObjectId (ref: Subscription) | Links to the subscription that generated this invoice. Null for one-time charges (setup fees, training). Enables "show invoices for this subscription" queries |
| `invoiceNumber` | String (unique) | Human-readable invoice number (e.g. "INV-2026-0001"). Required for accounting/legal compliance. Unique across the platform, not just per company |
| `type` | String (enum) | What generated this invoice: **subscription** (recurring plan fee), **setup** (one-time onboarding), **addon** (extra features), **usage** (pay-per-use overage). Different types may have different tax treatments |
| `amount` | Number | Total amount due in the specified currency. Calculated from items array. Stored separately for fast queries ("total revenue this month") without recalculating |
| `currency` | String | Currency code (default "EGP" for Egyptian market, the primary target). Supports future multi-currency when expanding beyond Egypt |
| `status` | String (enum) | Payment state: **draft** (being prepared), **pending** (sent to customer), **paid** (payment received), **overdue** (past due date), **refunded** (money returned). Drives dunning emails and access restrictions |
| `items` | JSON | Array of line items: `[{description, qty, unitPrice, total}]`. Flexible structure supports mixed invoices (e.g. subscription + extra agent seats + training). Embedded because items don't exist independently |
| `dueDate` | DateTime | When payment is expected. Typically 15-30 days after issue. Used to transition status from pending to overdue |
| `paidAt` | DateTime | When payment was actually received. Null if unpaid. Used to calculate "days to pay" metrics and revenue recognition |
| `createdAt` | DateTime | When the invoice was generated |
| `updatedAt` | DateTime | Last modification (e.g. status change) |

---

# TIER 1: Core Multi-Tenant

---

## 4. Company

**Why this entity?**
The root of multi-tenancy. Every piece of data in Natiq belongs to a company. This is the SaaS tenant — when a call center signs up, a Company record is created and all their agents, tickets, sessions, and knowledge base items are scoped under it. Without this, there's no data isolation between customers.

**Business Reference:** Proposal - Architecture: "Multi-tenant SaaS platform" + Customer Segments: "Large enterprises, SMEs, BPO companies, government institutions"

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key — referenced as `companyId` across ALL other entities for tenant isolation |
| `name` | String | Company display name (e.g. "Vodafone Egypt", "National Telecom"). Shown in dashboards, reports, and customer-facing chat widgets |
| `slug` | String (unique) | URL-safe identifier (e.g. "vodafone-egypt"). Used in API routes, webhook URLs (`/webhook/telegram/vodafone-egypt`), and login flows. Must be globally unique |
| `industry` | String (enum) | Business sector: telecom, banking, ecommerce, healthcare, other. Determines default AI knowledge, system prompts, and ticket categories. From Proposal: industry-specific solutions |
| `channelsConfig` | JSON | Per-channel configuration. **telegram**: botToken (each company has their own Telegram bot), webhookSecret, isActive. **whatsapp**: isActive. **webChat**: isActive. Nested object because each channel has different config needs. This is what makes Natiq "omnichannel" — companies enable channels they need |
| `settings` | JSON | Company-level operational settings: **aiEnabled** (can disable AI entirely), **escalationThreshold** (0-1 confidence below which AI escalates to human), **maxSessionMessages** (prevents infinite sessions), **workingHours** (start/end/timezone — AI handles outside hours). These differ per company |
| `isActive` | Boolean | Soft delete / suspension flag. When a subscription expires or company is suspended, set to false. All API calls check this — deactivated companies can't access the platform |
| `createdAt` | DateTime | When the company was onboarded |
| `updatedAt` | DateTime | Last configuration change |

---

## 5. Department

**Why this entity?**
Call centers are organized into departments/teams (Technical Support, Billing, Sales). The Business Model mentions "team structure" and the RBAC has a team_leader role. Without departments, there's no way to route tickets to the right team, assign team leaders to their groups, or generate per-department performance reports.

**Business Reference:** Proposal - Change Management: "Role redefinition" + RBAC roles: team_leader needs a team to lead

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company) | Tenant isolation — each company defines their own departments |
| `name` | String | Department name (e.g. "Technical Support", "Billing & Payments", "VIP Customers"). Used for ticket routing and reporting |
| `description` | String | Optional longer description of the department's responsibilities. Helpful for managers setting up the system |
| `managerId` | ObjectId (ref: User) | The team_leader or manager who oversees this department. Used for: auto-assigning QA reviews, sending performance reports, escalation chain. A department without a manager is unmanaged |
| `isActive` | Boolean | Soft delete. When a department is dissolved, existing tickets remain but no new routing occurs |
| `createdAt` | DateTime | When department was created |
| `updatedAt` | DateTime | Last modification |

---

## 6. User

**Why this entity?**
Represents every human in the system — from platform admins to end customers. The 5-role RBAC model (platform_super_admin, company_manager, team_leader, agent, customer) means all users share a schema but behave differently based on `role`. Single User table avoids data duplication and simplifies authentication.

**Business Reference:** Proposal - all stakeholders + Constants: ROLES with 5 levels + RBAC_MATRIX

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key — referenced as userId, agentId, customerId, assignedTo across the system |
| `companyId` | ObjectId (ref: Company) | Tenant isolation. Even platform_super_admin has a companyId (the platform company). Indexed for fast per-company queries |
| `departmentId` | ObjectId (ref: Department) | Which department this user belongs to. Applies to agents and team_leaders. Null for customers and platform admins. Enables department-based ticket routing and per-team reporting |
| `name` | String | Full name. Displayed in chat ("Agent Omar is helping you"), tickets, and reports. Required for all roles |
| `email` | String | Login identifier + contact. Unique per company (not globally — omar@company1 and omar@company2 are different users). Lowercased and trimmed for consistency |
| `phone` | String | Optional phone number. Collected during Telegram onboarding (step 2). Used for SMS notifications or WhatsApp linking in future |
| `role` | String (enum) | Determines permissions via RBAC_MATRIX. Controls which API routes are accessible, what dashboard they see, and what actions they can perform. The most critical field for authorization |
| `passwordHash` | String | Bcrypt-hashed password (12 rounds). Never stored in plain text, never returned in API responses (stripped by toJSON). Only relevant for staff roles — customers may authenticate via channel (Telegram chatId) |
| `profileImage` | String | URL/path to avatar image. Uploaded via multer for agents. Shown in chat widget so customers see who they're talking to — builds trust |
| `isActive` | Boolean | Account status. Deactivated users can't log in but their historical data (tickets handled, chats) remains for reporting. Better than deletion for audit trails |
| `lastLogin` | DateTime | Tracks engagement. Used for: security alerts ("login from new location"), analytics ("active agents this week"), and idle detection. Updated on each successful authentication |
| `telegramChatId` | String | Links this user to their Telegram chat. When a customer messages the bot, we find/create a user by telegramChatId. Sparse index because only Telegram customers have this |
| `onboardingStep` | Number | Tracks Telegram onboarding progress: 0 = complete, 1 = need name, 2 = need phone. Allows the bot to resume onboarding if interrupted. Only applies to customers |
| `createdAt` | DateTime | Account creation date |
| `updatedAt` | DateTime | Last profile modification |

---

# TIER 2: Chat & Messaging

---

## 7. ChatSession

**Why this entity?**
The core of the product — every customer conversation is a ChatSession. It stores the entire message history, tracks which channel it came from, whether AI or an agent is handling it, and links to any resulting ticket. This is where the AI magic happens — messages flow in, AI responds, and escalation decisions are made.

**Business Reference:** Proposal - Solution: "Reduced call pressure via AI" + Architecture: "AI Layer (NLP + sentiment)"

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company) | Tenant isolation |
| `sessionId` | String (unique) | Human-readable session identifier (e.g. "CHAT-1803-9682"). Easier to reference in logs and debugging than ObjectId. Used in socket rooms (`session:CHAT-1803-9682`) |
| `userId` | ObjectId (ref: User) | The customer who initiated this conversation. Links to their profile for name, contact info, and conversation history |
| `channel` | String (enum) | Where this conversation originated: web, telegram, whatsapp_mock, messenger_mock. Determines how responses are delivered (Telegram API vs Socket.IO vs WhatsApp API). Core to the "omnichannel" value proposition |
| `messages` | [Message] | Embedded array of all messages in chronological order. Embedded (not separate collection) because messages are always loaded with the session and never queried independently. Each message has role, content, timestamp, and meta |
| `status` | String (enum) | active or closed. Active sessions receive AI responses; closed sessions are archived. `/start` and `/reset` close the old session and create a new one |
| `messageCount` | Number | Denormalized count of messages. Faster than `messages.length` for queries and checked against `company.settings.maxSessionMessages` to prevent infinite conversations |
| `startedAt` | DateTime | When the customer sent their first message. Used for session duration metrics |
| `endedAt` | DateTime | When the session was closed. Null while active. Duration = endedAt - startedAt = average handle time |
| `lastActivity` | DateTime | Last message timestamp. Used for idle detection (5-min agent idle fallback to AI) and sorting active sessions by recency |
| `assignedAgent` | ObjectId (ref: User) | Which agent is handling this session. Set when agent claims the linked ticket. Null when AI is handling. Used to route customer messages to the right agent's socket room |
| `isAgentHandling` | Boolean | Quick flag — is a human agent currently in control? When true, customer messages bypass AI and go to agent. When false (or agent idle >5min), AI pipeline handles them. Separate from assignedAgent because an agent can be assigned but temporarily idle |
| `summary` | JSON | AI-generated session intelligence: **overview** (text summary), **detectedIntent** (billing/complaint/etc.), **confidence** (0-1), **linkedTicketId** (if escalated), **relatedKnowledgeIds** (which KB articles were used). This is the AI's "understanding" of the conversation |
| `createdAt` | DateTime | Record creation |
| `updatedAt` | DateTime | Last modification |

---

## 8. Message (Embedded Subdocument)

**Why this entity?**
Each message within a ChatSession. Embedded as subdocument rather than separate collection because messages are never queried outside their session context — you always load "messages for session X", never "all messages across all sessions". Embedding is more performant (single read) and maintains ordering naturally.

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Unique ID per message. Needed to reference specific messages (e.g. for sentiment analysis on message #5) |
| `role` | String (enum) | Who sent this message: **user** (customer), **assistant** (AI), **agent** (human agent), **system** (automated notifications like "agent joined"). Maps to Groq API roles (agent/system mapped to "assistant" for LLM calls) |
| `content` | String | The actual message text. Can be customer question, AI response, agent reply, or system notification |
| `timestamp` | DateTime | When the message was sent. Used for ordering, idle detection, and throttling (30-min agent acknowledgment cooldown) |
| `meta` | JSON | Flexible metadata: **type** (e.g. "agent_ack", "agent_claimed"), **agentId**, **agentName**, **source** (which tool/API generated it). Extensible without schema changes — different message types carry different metadata |

---

## 9. CannedResponse

**Why this entity?**
Agents need quick pre-built replies for common scenarios ("Thank you for contacting us", "Your issue has been escalated", "Can you provide your account number?"). Reduces average handle time (AHT) — a key KPI from the Proposal (target: 25% reduction). Agents type a shortcut like `/hello` and the full response is inserted.

**Business Reference:** Proposal - KPIs: "AHT 25% reduction in 6 months" + Competitors: "automation" advantage

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company) | Tenant isolation — each company creates their own responses matching their tone and policies |
| `title` | String | Descriptive name shown in the agent's quick-reply menu (e.g. "Greeting - Arabic", "Billing Escalation"). Helps agents find the right response fast |
| `content` | String | The actual response text that gets sent to the customer. Can include placeholders like `{{customerName}}` for personalization |
| `category` | String | Groups responses: greeting, closing, billing, technical, general. Enables filtering — when handling a billing ticket, agent sees billing responses first |
| `shortcut` | String | Quick-type trigger (e.g. "/hello", "/thanks", "/escalate"). Agent types this in chat and it expands to full content. Unique per company to avoid conflicts |
| `createdBy` | ObjectId (ref: User) | Who created this response. Managers/leaders create shared responses; audit trail for who added what |
| `isActive` | Boolean | Soft delete. Deactivated responses don't appear in the quick-reply menu but remain for audit |
| `createdAt` | DateTime | Creation date |
| `updatedAt` | DateTime | Last edit date |

---

# TIER 3: Tickets & Support

---

## 10. Ticket

**Why this entity?**
When AI can't resolve a customer's issue or the customer requests a human, a Ticket is created. Tickets are the unit of work for agents — they claim tickets, respond, and resolve them. Every call center runs on tickets. This entity tracks the full lifecycle: open -> in_progress -> resolved -> closed.

**Business Reference:** Proposal - Solution + Business Model: customer complaint handling is core value

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company) | Tenant isolation |
| `ticketNumber` | String | Human-readable ticket ID (e.g. "NQ-20260209-0001"). Customers reference this in follow-ups ("my ticket number is..."). Unique per company, generated with date prefix for easy sorting |
| `userId` | ObjectId (ref: User) | The customer who raised this ticket. Links to their profile and chat history |
| `channel` | String (enum) | Which channel generated this ticket. Important because the agent's reply must be delivered back through the same channel (Telegram reply goes to Telegram, not web) |
| `category` | String (enum) | Issue classification: billing, network, packages, complaint, payment, refund, other. Auto-detected by AI from conversation context. Used for routing (billing tickets go to billing department) and analytics ("top 3 complaint categories this month") |
| `priority` | String (enum) | Urgency: low, medium, high, urgent. Determines SLA expectations and queue ordering. High/urgent tickets appear at the top of the agent's queue. Can be auto-set by AI based on sentiment |
| `status` | String (enum) | Lifecycle state: **open** (waiting for agent), **in_progress** (agent claimed it), **resolved** (agent fixed the issue), **closed** (confirmed done, archived). Status transitions trigger socket events for real-time UI updates |
| `assignedTo` | ObjectId (ref: User) | Which agent is handling this ticket. Null when open (unassigned). Set atomically via `findOneAndUpdate({assignedTo: null})` to prevent two agents claiming the same ticket |
| `agentNotes` | [AgentNote] | Embedded internal notes between agents/managers. Not visible to customers. Used for handoffs ("I tried X, didn't work, try Y"), QA reviews, and audit trails |
| `context` | JSON | AI-gathered context at ticket creation: **sessionId** (links to the ChatSession), **lastUserMessage** (what triggered escalation), **aiSummary** (AI's understanding of the issue), **attachments** (any files). Gives the agent full context without reading the entire chat |
| `resolvedAt` | DateTime | When the agent marked it resolved. Used to calculate resolution time = resolvedAt - createdAt. Key metric for SLA compliance |
| `firstResponseAt` | DateTime | When the agent first replied. First response time is a critical KPI — customers hate waiting. Measured from ticket creation to first agent message |
| `createdAt` | DateTime | Ticket creation timestamp |
| `updatedAt` | DateTime | Last status change or update |

---

## 11. Tag

**Why this entity?**
Tags provide flexible, user-defined classification beyond the fixed category enum. A ticket might be categorized as "billing" but also tagged "VIP", "recurring-issue", "needs-followup". Tags enable custom workflows, filtering, and reporting that differ per company. Much more flexible than adding more enum values.

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company) | Tenant isolation — each company defines their own tags |
| `name` | String | Tag label (e.g. "VIP", "Urgent-Escalation", "Recurring", "First-Contact"). Displayed as colored badges on tickets/sessions |
| `color` | String | Hex color code for visual distinction (e.g. "#EF4444" for red, "#10B981" for green). Makes tags instantly recognizable in the UI |
| `entityType` | String (enum) | Whether this tag applies to tickets or sessions. Different entity types may need different tags. A "needs-followup" tag makes sense on tickets, while "long-session" makes sense on chat sessions |
| `createdAt` | DateTime | When tag was created |
| `updatedAt` | DateTime | Last modification |

---

## 12. TicketTag (Junction Table)

**Why this entity?**
Many-to-many relationship between Tickets and Tags. A ticket can have multiple tags ("VIP" + "recurring"), and a tag can be on multiple tickets. A junction table is the standard way to model this in MongoDB when you need to query both directions efficiently.

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `ticketId` | ObjectId (ref: Ticket) | Which ticket is tagged |
| `tagId` | ObjectId (ref: Tag) | Which tag is applied |

---

## 13. Attachment

**Why this entity?**
Customers send screenshots, documents, and images to support their issues. Agents may attach resolution docs. Currently files are scattered (multer uploads for profile images, ticket context.attachments as strings). A dedicated entity centralizes file management with metadata — who uploaded, when, how big, what type. Enables file size limits per plan and storage analytics.

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company) | Tenant isolation and per-company storage quota tracking |
| `entityType` | String (enum) | What this file is attached to: ticket, session, or profile. Polymorphic reference pattern — one Attachment collection serves all entity types |
| `entityId` | ObjectId | The ID of the ticket/session/user this file belongs to. Combined with entityType, uniquely identifies the parent |
| `fileName` | String | Original file name (e.g. "screenshot.png", "invoice-2026.pdf"). Displayed to users when downloading |
| `fileUrl` | String | Storage path or URL (e.g. "/uploads/a3f2b1c4.png" or S3 URL in production). Where the file actually lives |
| `mimeType` | String | File type (e.g. "image/jpeg", "application/pdf"). Used for validation (block .exe), display (render images inline vs download link), and security |
| `size` | Number | File size in bytes. Enforced against plan limits. Shown to users ("2.3 MB"). Tracked for storage billing |
| `uploadedBy` | ObjectId (ref: User) | Who uploaded this file. Audit trail — important for security and accountability |
| `createdAt` | DateTime | Upload timestamp |

---

# TIER 4: Knowledge Base & AI

---

## 14. KnowledgeItem

**Why this entity?**
The AI's brain. Contains FAQs, package details, policies, and complaint flows that the AI uses to answer customer questions. Without this, the AI can only give generic responses. RAG (Retrieval-Augmented Generation) uses the embedding vectors to find the most relevant knowledge items for each customer question.

**Business Reference:** Proposal - Architecture: "AI Layer (NLP + sentiment)" + Competitors: Widebot's RAG advantage — Natiq matches it

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company) | Tenant isolation — each company has their own knowledge base. A telecom's packages are different from a bank's products |
| `type` | String (enum) | Content classification: **package** (product offerings), **faq** (common questions), **policy** (terms/rules), **complaint_flow** (how to handle specific complaints). Determines how AI uses the content — FAQs are matched directly, policies provide rules, complaint flows guide resolution |
| `title` | String | Primary heading (e.g. "Premium 100GB Package", "How to pay my bill"). Used in search results and admin management UI |
| `subtitle` | String | Secondary description (e.g. "Best value for heavy users"). Provides additional context in search results |
| `content` | String | The full knowledge text that gets sent to the AI as context. This is what the AI reads to formulate answers. Must be comprehensive but not too long (token limits) |
| `features` | String[] | Bullet-point features for packages (e.g. ["100GB data", "Unlimited calls", "5G access"]). Structured data the AI can list clearly instead of extracting from prose |
| `slug` | String | URL-safe identifier (e.g. "premium-100gb"). Unique per company. Used in API routes and admin links |
| `isActive` | Boolean | Soft delete. Deactivated items are excluded from AI context — useful when a package is discontinued but historical references should remain |
| `embeddingVector` | Number[] | Vector representation of the content for semantic search (RAG). When a customer asks a question, we compute the question's embedding and find the nearest knowledge items by cosine similarity. This is how the AI "knows" which articles are relevant |
| `embeddingModel` | String | Which model generated the embedding (e.g. "text-embedding-3-small"). Important because embeddings from different models aren't compatible — if we switch models, we need to re-embed |
| `lastEmbeddedAt` | DateTime | When the embedding was last generated. If content is updated but embedding is stale, we know to re-embed. Prevents serving answers based on outdated vectors |
| `createdAt` | DateTime | Creation date |
| `updatedAt` | DateTime | Last content edit |

---

## 15. AIConfig

**Why this entity?**
Each company may want different AI behavior — different LLM providers, custom system prompts (tone of voice, language), different temperature (creative vs precise), supported languages. Currently these are hardcoded or in Company.settings. A dedicated entity provides a clean, extensible structure for all AI-related configuration.

**Business Reference:** Proposal - Solution: "multilingual support" + Competitors: advantage over CloudTalk (no Arabic) — per-company language config is essential

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company, unique) | One AI config per company. Unique constraint ensures no duplicates |
| `provider` | String | LLM provider: groq, openai, anthropic. Enterprise customers may require specific providers for compliance or performance. Default groq (current implementation) |
| `model` | String | Specific model ID (e.g. "llama-3.3-70b-versatile", "gpt-4o"). Different models have different strengths — Arabic-heavy companies might prefer a model with better Arabic support |
| `systemPrompt` | String | The system message sent to the LLM. Defines the AI's personality, rules, and knowledge scope. Companies customize this: "You are a Vodafone customer service assistant who speaks Egyptian Arabic..." |
| `temperature` | Number | LLM creativity parameter (0.0 = deterministic, 1.0 = creative). Lower for factual support (billing queries), higher for conversational engagement. Default 0.4 balances accuracy with naturalness |
| `maxTokens` | Number | Maximum response length. Prevents the AI from writing essays when a short answer suffices. Lower values = faster responses = lower cost |
| `languages` | String[] | Supported languages (e.g. ["en", "ar"]). The AI should respond in the customer's language. From Proposal: "language barriers" is a key problem being solved |
| `fallbackBehavior` | String | What to do when AI fails or confidence is low: **escalate** (create ticket), **retry** (try again with different prompt), **default_response** (send a canned fallback message). Different companies have different risk tolerance |
| `isActive` | Boolean | Whether AI is enabled for this company. Quick kill switch without changing the main Company.settings |
| `createdAt` | DateTime | Creation date |
| `updatedAt` | DateTime | Last configuration change |

---

## 16. SentimentLog

**Why this entity?**
Real-time sentiment analysis is a key differentiator (Proposal: "real-time sentiment analysis"). Tracking sentiment per message enables: detecting angry customers before they escalate, measuring conversation quality trends, scoring agent performance (did sentiment improve after agent joined?), and dashboard visualizations.

**Business Reference:** Proposal - Solution: "real-time sentiment analysis" + Competitors: advantage over Ziwo and CloudTalk (no sentiment analysis)

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company) | Tenant isolation and per-company sentiment analytics |
| `sessionId` | String (ref: ChatSession.sessionId) | Which conversation this sentiment belongs to. Using sessionId (not ObjectId) for consistency with ChatSession's unique identifier |
| `messageIndex` | Number | Which message in the session's messages array was analyzed. Avoids duplicating the message content — reference by index. Enables "sentiment timeline" visualization per session |
| `sentiment` | String (enum) | Classification: positive, neutral, negative. The primary output of sentiment analysis. Used for real-time alerts ("customer turned negative"), filtering ("show me all negative sessions"), and KPIs |
| `score` | Number | Granular sentiment score (-1.0 to 1.0). More nuanced than the enum — "slightly negative" (-0.2) vs "very angry" (-0.9). Enables trend charts and weighted averages |
| `language` | String | Detected language of the message. Useful for: routing to language-specific agents, analytics ("80% of our Arabic sessions are negative — training needed"), and model selection |
| `analyzedAt` | DateTime | When the analysis was performed. May differ from message timestamp if analysis is async/batched |
| `createdAt` | DateTime | Record creation |

---

# TIER 5: Agent Performance & QA

---

## 17. AgentPerformance

**Why this entity?**
The Proposal defines specific KPIs: AHT (25% reduction), CSAT (+15%), FCR (85%+). To track these, we need daily performance snapshots per agent. This entity is a denormalized daily rollup — instead of calculating metrics from raw data every time (expensive aggregation), we pre-compute daily snapshots that power dashboards instantly.

**Business Reference:** Proposal - KPI Table: AHT, CSAT, FCR targets + Competitors: advantage — "deep agent performance management"

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company) | Tenant isolation |
| `agentId` | ObjectId (ref: User) | Which agent this snapshot is for. Combined with period, forms a unique daily record |
| `period` | String | Date string "YYYY-MM-DD" representing the day. String (not Date) for easy grouping and querying. Daily granularity balances detail vs storage — can aggregate to weekly/monthly in queries |
| `ticketsAssigned` | Number | How many tickets were assigned to this agent today. Measures workload distribution — are tickets evenly spread? |
| `ticketsResolved` | Number | How many tickets the agent resolved today. Primary productivity metric. Target: consistent resolution rate |
| `ticketsClosed` | Number | How many were fully closed (customer confirmed). Resolved != closed — customer may reopen. Tracks follow-through |
| `avgHandleTimeMs` | Number | Average time from ticket claim to resolution in milliseconds. The AHT KPI. Stored in ms for precision, displayed as minutes. Target: 25% reduction over 6 months |
| `avgFirstResponseMs` | Number | Average time from ticket creation to agent's first reply. Customers' #1 complaint is waiting. This metric drives SLA compliance |
| `firstCallResolutionRate` | Number | Percentage (0.0-1.0) of tickets resolved without reopening or escalation. FCR KPI target: 85%+. Higher FCR = happier customers = lower costs |
| `csatAvg` | Number | Average customer satisfaction rating (1-5) for this agent today. The CSAT KPI. Calculated from Rating entities |
| `csatCount` | Number | Number of ratings received. Low count means csatAvg is unreliable — "5.0 from 1 rating" vs "4.2 from 50 ratings". Used to weight averages |
| `messagesHandled` | Number | Total messages the agent sent today. Measures engagement level — too few might mean idle, too many might mean inefficient |
| `createdAt` | DateTime | When this daily snapshot was created (typically by end-of-day cron job) |
| `updatedAt` | DateTime | Last recalculation |

---

## 18. Rating

**Why this entity?**
CSAT (Customer Satisfaction) measurement. After a ticket is resolved, the customer rates the experience (1-5 stars + optional comment). This is the direct voice of the customer — feeds into AgentPerformance.csatAvg, company-wide CSAT dashboards, and identifies agents who need coaching.

**Business Reference:** Proposal - KPIs: "CSAT +15% in 3 months" + Business Model: "satisfaction surveys"

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company) | Tenant isolation |
| `ticketId` | ObjectId (ref: Ticket) | Which ticket was rated. Unique per company — one rating per ticket prevents manipulation. Links feedback to the specific issue |
| `sessionId` | String (ref: ChatSession.sessionId) | The chat session associated with the rated ticket. Enables "view the conversation that led to this rating" for QA purposes |
| `customerId` | ObjectId (ref: User) | Who gave the rating. Tracks rating patterns — is this customer always negative? Are VIP customers happier? |
| `agentId` | ObjectId (ref: User) | Which agent handled the ticket. Null if AI-only resolution. Enables per-agent CSAT tracking and leaderboards |
| `score` | Number | 1 to 5 stars. Industry standard for CSAT. 1-2 = negative, 3 = neutral, 4-5 = positive. Simple enough for customers to complete quickly (higher response rates) |
| `comment` | String | Optional free-text feedback. The qualitative "why" behind the score. "Agent was very helpful" or "Waited too long for response". Gold mine for training insights |
| `createdAt` | DateTime | When the rating was submitted. Used for time-based analytics ("CSAT trend over last 6 months") |

---

## 19. QAReview

**Why this entity?**
Quality Assurance is a major competitive advantage (Competitors doc: "AI voice analytics improves QA efficiency by 5x — Natiq reviews 100% of interactions vs competitors' 2-5% manual sampling"). Team leaders/managers review agent conversations and score them on multiple dimensions. This structured review process drives agent improvement and identifies training needs.

**Business Reference:** Competitors Analysis - Advantage over Ziwo: "automated QA (100% call review)" + Proposal - Change Management: "continuous feedback via AI simulations"

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company) | Tenant isolation |
| `sessionId` | String (ref: ChatSession.sessionId) | The conversation being reviewed. Reviewer reads the full chat transcript and scores the agent's performance |
| `ticketId` | ObjectId (ref: Ticket) | The associated ticket, if any. Some sessions don't result in tickets (AI resolved). Links review to the business outcome |
| `agentId` | ObjectId (ref: User) | The agent being reviewed. Enables "show me all reviews for Agent Omar" and aggregate scoring |
| `reviewerId` | ObjectId (ref: User) | Who conducted the review (team_leader or manager). Accountability — we track who evaluated whom. Different reviewers may have different standards, so this enables calibration |
| `status` | String (enum) | Review state: **pending** (auto-created, waiting for reviewer), **reviewed** (scores submitted), **disputed** (agent disagrees with the score — escalated to manager). Dispute mechanism ensures fairness |
| `scores` | JSON | Multi-dimensional scoring: **communication** (1-10), **accuracy** (1-10), **empathy** (1-10), **resolution** (1-10), **compliance** (1-10). JSON rather than separate fields because score categories may differ per company. Each dimension targets a specific skill |
| `overallScore` | Number | Weighted average of all scores. Pre-calculated for fast leaderboard queries. Used in AgentPerformance snapshots |
| `strengths` | String | What the agent did well. Positive reinforcement — managers document good behaviors to encourage repetition |
| `improvements` | String | What needs improvement. Specific, actionable feedback — "Empathy was low when customer expressed frustration at message #12" |
| `notes` | String | Additional reviewer comments. General observations, training recommendations, or context |
| `reviewedAt` | DateTime | When the review was completed. Separate from createdAt because reviews may be created automatically (pending) but completed later |
| `createdAt` | DateTime | When the review record was created |
| `updatedAt` | DateTime | Last modification (e.g. dispute resolution) |

---

# TIER 6: System & Audit

---

## 20. EventLog

**Why this entity?**
System-wide audit trail. Every significant action (ticket created, agent replied, AI escalated, session started) is logged as an event. Essential for: analytics dashboards ("events per hour"), debugging ("what happened before this ticket was created?"), compliance (audit trails), and the real-time activity feed in the admin panel.

**Business Reference:** Proposal - Data Management: "encrypted logs" + Architecture: all system events tracked

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company) | Tenant isolation — events are scoped per company |
| `eventType` | String (enum) | What happened: chat_message, chat_session_created, ticket_created, ticket_updated, ticket_resolved, ai_escalated, agent_replied, channel_inbound, ticket_claimed, ticket_closed. Specific enough to filter, general enough to be manageable |
| `entityType` | String (enum) | What entity was affected: chat_session, ticket, user, knowledge_item. Combined with entityId, creates a polymorphic reference. Enables "show me all events for this ticket" |
| `entityId` | ObjectId | The specific entity's ID. With entityType, uniquely identifies the subject of the event |
| `timestamp` | DateTime | When the event occurred. Primary sorting field. Indexed for fast time-range queries ("events in the last hour") |
| `metadata` | JSON | Event-specific context: **amount** (for billing events), **category** (ticket category), **channel** (which channel), **agentId** (who did it), **intent** (AI-detected intent), **confidence** (AI confidence score), **message** (human-readable description). Flexible structure accommodates all event types without schema changes |

---

## 21. Notification

**Why this entity?**
In-app notifications keep staff informed without requiring them to constantly poll. When a ticket is assigned, agent gets a notification. When QA review is completed, agent gets a notification. When a VIP customer sends a message, manager gets a notification. Reduces response times and ensures nothing falls through the cracks.

**Business Reference:** Business Model - Customer Relationships: "24/7 support, regular updates, engagement through reports"

| Attribute | Type | Why |
|-----------|------|-----|
| `_id` | ObjectId | Primary key |
| `companyId` | ObjectId (ref: Company) | Tenant isolation |
| `userId` | ObjectId (ref: User) | Who should see this notification. Indexed for fast "my notifications" queries. Combined with isRead for unread count badge |
| `type` | String (enum) | Classification: ticket_assigned, ticket_updated, ticket_resolved, new_message, system, qa_review, performance. Determines icon, color, and click behavior in the UI. Enables "mute ticket_assigned notifications" preferences |
| `title` | String | Short headline (e.g. "New Ticket Assigned", "QA Review Complete"). Shown in notification dropdown and push notifications |
| `message` | String | Longer description (e.g. "Ticket #NQ-20260209-0001 has been assigned to you by the system"). Provides enough context to decide whether to act immediately |
| `data` | JSON | Action context: **ticketId**, **sessionId**, **agentId**, **reviewId**, etc. When user clicks the notification, the frontend uses this data to navigate to the right page/entity. Flexible JSON accommodates all notification types |
| `isRead` | Boolean | Whether the user has seen this notification. Default false. Drives the unread badge count. Toggled when user opens notification panel or clicks the notification |
| `readAt` | DateTime | When it was marked as read. Null if unread. Analytics: "average time to read notifications" indicates engagement and responsiveness |
| `createdAt` | DateTime | When the notification was generated. Used for ordering (newest first) and cleanup (delete notifications older than 90 days) |

---

# Relationship Summary

| Relationship | Type | Description |
|---|---|---|
| Plan → Subscription | 1:N | One plan can have many subscribers |
| Company → Subscription | 1:N | A company has subscription history (upgrades/downgrades) |
| Company → Invoice | 1:N | A company receives multiple invoices over time |
| Subscription → Invoice | 1:N | Each billing cycle generates an invoice |
| Company → Department | 1:N | A company has multiple departments |
| Company → User | 1:N | A company has many users (staff + customers) |
| Department → User | 1:N | A department has many agents/leaders |
| User → ChatSession | 1:N | A customer has many conversations over time |
| User → ChatSession (assignedAgent) | 1:N | An agent handles many sessions |
| ChatSession → Message | 1:N | A session has many messages (embedded) |
| User → Ticket (userId) | 1:N | A customer creates many tickets |
| User → Ticket (assignedTo) | 1:N | An agent handles many tickets |
| ChatSession → Ticket | 1:1 | A session may link to one ticket (via context.sessionId / summary.linkedTicketId) |
| Ticket ↔ Tag | N:N | Tickets can have many tags, tags apply to many tickets (via TicketTag) |
| Ticket → Rating | 1:1 | One rating per ticket |
| ChatSession → SentimentLog | 1:N | Many sentiment scores per session (one per message) |
| ChatSession → QAReview | 1:N | A session may be reviewed multiple times |
| User → AgentPerformance | 1:N | Daily snapshots per agent |
| User → Notification | 1:N | A user receives many notifications |
| User → Attachment | 1:N | A user uploads many files |
| Company → AIConfig | 1:1 | One AI config per company |
| Company → KnowledgeItem | 1:N | A company has many knowledge base entries |
| Company → EventLog | 1:N | A company generates many events |
| Company → CannedResponse | 1:N | A company has many quick replies |
| Company → Tag | 1:N | A company defines their own tags |
