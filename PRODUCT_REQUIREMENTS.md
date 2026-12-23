# be.eaze.ness — Product Requirements

**Version:** 1.0  
**Status:** Consolidated approved requirements from available project conversations through 21 December 2026.  
**Scope:** Core business-management platform. The separate AI Social Media & Marketing Platform is documented independently.

> These are product decisions and design requirements, not evidence that the features have been implemented.

## 1. Product vision

Build an AI-powered business platform that makes running a business understandable and accessible, including for owners who are older, unfamiliar with technology, or uncomfortable with complicated software.

**Core principle:** The owner has a natural conversation; the AI handles complexity behind the scenes.

The product should not be a conventional complicated business application with a chatbot attached. The AI is a primary way to understand, navigate, and operate the business, while a consistent underlying application provides reliable records, controls, and screens.

## 2. Absolute interaction rule

**NEVER ASSUME. ALWAYS CONFIRM.**

- Ask when meaning or material information is unclear.
- If the owner provides details early, use them rather than forcing a fixed question order.
- Do not treat an AI interpretation, extraction, prediction, or suggestion as confirmed fact.
- Summarise what the AI understood and ask the owner to confirm or correct it.
- Do not ask the same question again when it has already been clearly answered and confirmed.
- For country-specific settings (including currency, taxation, and other local requirements), first let the owner describe the business and location. If not specified, identify relevant information for the specified country, present it to the owner, and obtain confirmation. Never silently apply a default.

## 3. First-launch and conversational onboarding

### 3.1 Language first

The very first onboarding step is selecting the owner's preferred interaction language. This must happen before any AI greeting or conversation so the AI knows which language to use.

Do not assume that a person will choose the dominant language of the country where they live. A Russian speaker living in Armenia, for example, may prefer Russian, English, or another language. Preserve flexibility for an individual to choose a language that differs from their region.

### 3.2 Greeting and accessibility/technology comfort

After language selection, the AI greets the owner and begins a normal conversation. It should learn the owner's comfort with technology and preferred ways of interacting. It may gently identify accessibility or interaction needs such as:
- difficulty reading small text;
- difficulty hearing audio;
- difficulty speaking clearly;
- difficulty using a touchscreen;
- preference for voice, typing, or another interaction style.

Adapt the experience without making the owner feel tested or judged.

### 3.3 Conversation, not a form

- The owner describes their business in their own words.
- The AI asks one natural, relevant follow-up at a time, adapting to answers.
- Do not present a long registration questionnaire as the primary onboarding experience.
- Show an overall progress bar and progress for the current step.
- Clearly communicate completed, current, and remaining setup areas.
- Progress reflects confirmed setup, not an AI guess.
- The owner can pause and resume at any point; preserve progress.
- The owner can say "I don't know yet", "skip this for now", or "come back to this later".
- Track unanswered/deferred information without repeatedly asking.
- The owner can use available parts of the platform before onboarding is complete. Do not block unrelated functionality because a setup field is missing.
- If a particular feature requires missing information, explain why and ask for it when needed.

### 3.4 Adaptive sequence for the first business

Use this as a conversational guide, not a rigid script:

1. Owner selects preferred language.
2. AI greets the owner and understands technology/accessibility preferences.
3. Owner describes the first business.
4. AI establishes the business's identity, activity, offerings, operating model(s), country and local settings, and approximate size through conversation.
5. Ask about branches/locations of this same business if not already clearly described.
6. Configure the first business and its branches.
7. Only then ask whether the owner also has other separate businesses.
8. If yes, configure each additional business separately.
9. Offer optional import of existing business information.
10. Create a useful personalised dashboard once enough confirmed information exists.

If the owner has already clearly supplied an item, the AI should use it and confirm only if the meaning or implications remain unclear.

## 4. Business profile and configuration

### 4.1 Owner's description comes first

Let the owner describe what they do. Do not force them to choose a category before the AI understands their business.

If information is missing, the AI may research relevant details for the country the owner specified, show the relevant findings (for example currency, taxation, or local operating context), explain them in plain language, and ask the owner to confirm. Research does not replace confirmation.

### 4.2 Country and local settings

- The owner specifies the country or it is established from their own description and confirmed.
- Use the specified country to identify relevant local information.
- Show proposed settings and their basis to the owner.
- Confirm currency, taxation, and other relevant local settings before applying them.
- Never silently infer country, currency, tax treatment, or legal obligations from a language, location signal, or business category.

### 4.3 Business activities and operating models

A business can have multiple operating models simultaneously. Do not force one exclusive choice.

Examples include retail, wholesale, manufacturing, online sales, and service activity. The AI can identify likely models from the owner's description, explain what it understood, and ask for confirmation or correction.

- Add, change, or discontinue models over time.
- Changes must not erase historical records.
- Configure capabilities to match the confirmed models.
- Do not rebuild the business setup when a model changes.

### 4.4 Business size

The AI may ask approximately how large the business is, such as employee count, to adapt complexity and management tools.

- This information is optional and editable.
- A small business must not be denied functionality because of its size.
- Do not treat employee count as a permanent classification.

### 4.5 Branches versus separate businesses

The AI must clearly distinguish:

**Branches:** Additional locations belonging to the same business. Ask in plain language, for example: "Does this same business operate from more than one location—for example, another shop, office, or branch belonging to this business?"

**Other businesses:** Separate businesses owned or run by the same person. Only after the first business and its branches are addressed, ask: "Do you also own or run any other separate businesses, apart from this one?"

- Do not confuse a branch with a separate business.
- If the owner's description makes the distinction unclear, ask.
- One owner can manage multiple businesses.
- Each business has its own profile, workspace, and records.
- Provide an owner-level view across their businesses.
- Configure each additional business separately.
- The owner can pause and return to each setup.

### 4.6 Products and services

A business may offer physical products, services, or both.

- AI identifies likely offerings from the owner's description.
- AI explains its understanding and asks for confirmation.
- Configure the relevant product and/or service capabilities.
- Mixed businesses are supported.
- Owners can add or discontinue offerings later.
- Historical records remain intact when offerings change.

Examples: a clothing shop sells products; a barber provides services; a restaurant may offer products and services; a repair shop may provide repairs and sell spare parts.

## 5. Existing information and migration

Importing existing business information is optional during onboarding and remains available later.

Potential inputs include:
- photographs/scans of notebooks and paper records;
- PDFs and invoices;
- spreadsheets and tables;
- receipts and purchase documents;
- other digital records;
- voice descriptions.

AI workflow:
1. Extract information.
2. Organise it as proposed records.
3. Identify missing, unclear, inconsistent, or potentially duplicated information.
4. Show the owner what was understood.
5. Ask for confirmation before importing it as confirmed business records.

Extracted information is not automatically verified truth. Never silently overwrite existing records. Support gradual import; owners need not migrate everything at once.

## 6. Dashboard and consistent platform structure

### 6.1 Personalised dashboard

Create a dashboard adapted to confirmed business information, such as activities, products/services, operating models, branches, size, enabled capabilities, and owner preferences.

Prioritise the information and shortcuts most useful to that business. Examples:
- clothing retail: sales, stock, expenses, suppliers;
- barber: appointments, services, customers, income.

The dashboard can adapt as the business changes. Owners can customise it. Personalisation must not permanently hide or restrict platform functionality.

### 6.2 Uniform navigation and settings

Personalise the dashboard, **not the underlying location of platform controls**.

Keep the following consistent across business types:
- navigation structure;
- settings and option locations;
- account management;
- user permissions;
- core menus;
- help/support;
- AI assistant access.

This makes guidance, troubleshooting, training, support, and maintenance predictable.

## 7. Persistent AI assistant

The AI assistant must be accessible from every screen, not only the dashboard.

- It can help from dashboard, financial screens, inventory, customer records, settings, and other modules.
- It should understand the current screen/context when authorised and relevant.
- It should answer questions, guide the owner, and help prepare or perform supported tasks.
- Voice and text are important interaction modes; images and documents are supported where relevant.
- Consequential actions require appropriate confirmation and authorisation.
- The owner should not need to leave the current screen or search through menus to get help.

## 8. Alerts, recommendations, and insights

Keep operational alerts distinct from improvement recommendations.

### 8.1 Important business alerts

Examples: unusual expenses, overdue payments, cash-flow concerns, low stock, possible shortages, expiring stock, customer follow-ups, upcoming appointments/tasks, incomplete records, unresolved discrepancies, and relevant upcoming compliance deadlines.

Alerts should:
- be prioritised;
- explain why the owner is seeing them;
- offer a useful next step;
- avoid repeated duplicate notifications;
- distinguish confirmed problems from possible concerns;
- remain controllable by the owner.

Do not turn suspicion into a factual accusation. Do not silently change business records to resolve an alert.

### 8.2 Business-improvement recommendations

Recommendations are **in-app only**, not push notifications.

Examples: slow-moving products, rising expenses, pricing opportunities, possible restocking, and potential profitability improvements.

Every recommendation should explain:
- what the AI noticed;
- which business records support it;
- why it may matter;
- what the owner could consider doing.

Recommendations are optional. Distinguish observed facts from predictions and suggestions.

### 8.3 Business Insights section

Provide a dedicated section where owners can explore insights when convenient, including:
- sales/revenue trends;
- product and service performance;
- expense patterns;
- profitability;
- customer behaviour;
- inventory performance;
- pricing opportunities;
- possible business improvements.

Every insight must be traceable to relevant business data. Do not fabricate trends or make unsupported claims.

## 9. Conversational business reports

Owners can request reports naturally, for example:
- "How much did I earn this month?"
- "Show me this month's expenses."
- "Which products made the most profit?"
- "Compare this month with last month."
- "How much money do customers still owe me?"

Requirements:
- Reports use confirmed/posted records for confirmed totals.
- Calculations are performed by deterministic application services, not improvised by the language model.
- Clearly distinguish revenue, costs/expenses, gross profit, net profit, and cash flow.
- Pending, disputed, reversed, or otherwise unconfirmed items are separately identified and not silently included in confirmed totals.
- State date range, currency, filters, and calculation basis.
- Explain calculations in understandable language.
- Reports can be viewed and exported.
- Report language should be selectable/appropriate to the owner's preference.

**Responsibility split:** the financial system calculates; the AI explains.

Recurring/scheduled report delivery was raised as the next question but has not yet been approved or rejected.

## 10. Data integrity, permissions, and safety principles

- The database and validated business records are the source of truth.
- AI interprets, explains, summarises, and coordinates; it must not invent records, balances, or calculations.
- Deterministic services validate and execute financial calculations and record mutations.
- Preserve auditability and historical records when business configuration changes.
- Consequential actions require the appropriate owner/user confirmation and authorisation.
- Pending, disputed, reversed, and unverified data must remain distinguishable.
- An AI suggestion is not an instruction or an executed action.
- Do not claim a proposed feature is implemented until implementation and verification are recorded.

## 11. Current open product questions

See [DECISIONS_AND_OPEN_QUESTIONS.md](DECISIONS_AND_OPEN_QUESTIONS.md). The immediate unanswered question is whether recurring reports should be schedulable and how they should be delivered. Other architecture and product questions remain open; do not invent answers.

## 12. Implementation status

All requirements in this document are documented design decisions, not implemented functionality. As of 21 December 2026, the repository has no application source code or approved technical stack. Record implementation, tests, and verification separately in the development log.


## 13. Mobile platforms and app-store release

**Status: Approved standing product and engineering requirement — 24 December 2026.**

be.eaze.ness is intended to be released as an app on both:
- Apple's **App Store** for iOS/iPadOS as applicable.
- Google's **Google Play Store** for Android.

This requirement applies from product architecture and technology selection through implementation, QA, release preparation, and maintenance. Do not design a web-only product and treat mobile apps as a later afterthought.

Engineering and product work must therefore:
- Select a stack and architecture with credible support for both iOS and Android, and verify its current platform/toolchain requirements before committing to it.
- Design responsive, touch-first interfaces that behave correctly across supported phone and tablet sizes, orientations, safe areas, and platform conventions.
- Plan and test platform-specific capabilities and permissions deliberately (for example camera, microphone, photo/library access, notifications, files, and background behaviour only where needed).
- Build privacy, data protection, account/data deletion, security, accessibility, reliability, performance, and network-resilience requirements into the product rather than postponing them to submission.
- Review current Apple App Store Review Guidelines and Google Play policies, technical requirements, privacy declarations, and release requirements throughout development; policies and SDK/OS requirements can change.
- Test actual release builds on representative iOS and Android devices/emulators, including installation, upgrades, core workflows, permission denial/recovery, poor connectivity, and crash/performance behaviour.
- Prepare platform-specific store listings, screenshots, icons, age/content declarations, privacy disclosures, support/contact information, and review/demo access as applicable.

Store acceptance is an external review decision and cannot be guaranteed by design documentation or internal tests. Record the exact policy/toolchain versions checked and the evidence from release testing when those stages occur.

This requirement does not yet select a framework, programming language, backend, minimum OS version, device-support matrix, or release schedule. Those remain open technical decisions and must be evaluated against both stores before the stack is approved.
