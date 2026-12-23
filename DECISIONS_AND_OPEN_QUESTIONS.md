# Decisions and Open Questions

**Last updated:** 24 December 2026

This register separates user-approved decisions from assistant proposals and unanswered questions. If a decision changes, preserve the earlier decision in the history and state the new current rule.

## A. Approved / hardlocked decisions

| ID | Decision | Current rule |
|---|---|---|
| D-001 | Product identity | be.eaze.ness is the umbrella AI business platform. |
| D-002 | Separate marketing product | AI Social Media & Marketing Platform is a standalone, independently operable product that may integrate later. |
| D-003 | Product priority | Prioritise the core business-management product before returning to social-media features. |
| D-004 | Owner-first interaction | Onboarding is a normal conversation, not a long form. |
| D-005 | Language first | Select preferred interaction language before the first AI greeting. |
| D-006 | Language flexibility | Do not assume the country's dominant language is the owner's preferred language. |
| D-007 | Confirmation | Never assume; always confirm unclear or material information. |
| D-008 | Adaptive conversation | Use information already supplied; ask only relevant follow-ups and clarify ambiguity. |
| D-009 | Progress and pause | Show onboarding progress; allow pause, resume, skip/defer, and "I don't know yet". |
| D-010 | Incomplete setup | Do not block unrelated platform use because onboarding is incomplete. |
| D-011 | Country settings | Use owner-specified country to research relevant settings; show and confirm currency, taxation, etc. before applying. |
| D-012 | Multiple operating models | One business can operate through multiple models simultaneously; models can change without erasing history. |
| D-013 | Business size | Ask approximate size where useful; optional and editable; never restrict features due to small size. |
| D-014 | Branches | Ask explicitly about branches of the same business and explain what that means. |
| D-015 | Separate businesses | Ask about other separate businesses only after the first business and its branches are handled. |
| D-016 | Multiple businesses | One owner can manage multiple businesses; each has separate workspace/records and an owner-level overview. |
| D-017 | Offerings | A business may offer products, services, or both. |
| D-018 | Import | Existing information import is optional during onboarding and later; extracted data requires review/confirmation. |
| D-019 | Dashboard | Dashboard is personalised; navigation/settings/options remain uniform across business types. |
| D-020 | Persistent AI | AI assistant accessible throughout the platform, with context-aware help. |
| D-021 | Notifications | Important operational alerts are distinct from improvement recommendations. |
| D-022 | Recommendations | Business-improvement recommendations are in-app only, not push notifications. |
| D-023 | Insights | Dedicated Business Insights section. |
| D-024 | Reports | Conversational reports use confirmed records and deterministic calculations; clearly disclose financial categories, pending/disputed/reversed items, date range, currency, filters, and calculation basis; view/export supported. |
| D-025 | Marketing language | Marketing product must support native fluency in English, Urdu, Roman Urdu, Sindhi, Pashto, and Punjabi; interaction and content languages independently configurable. |
| D-026 | Marketing voice | Voice is a definite/core requirement for the separate marketing product. |
| D-027 | Competitor-post alerts | Initial marketing competitor feature only notifies about posts relevant to the client's business and competitor set. |
| D-028 | Deferred competitor analysis | Strategy analysis, online price comparison, and competitor product-performance analysis are later possibilities, not initial commitments. |
| D-029 | Marketing cost planning | Costs/pricing intentionally deferred; do not add a cost model yet. |
| D-030 | Research status | OnePost Cloud, Postsiva, SocialPlus, and DigiCard are a research shortlist, not verified recommendations or findings. |

## B. Proposed by assistant, not yet approved

| Item | Proposal | Status |
|---|---|---|
| Scheduled reports | Let owners schedule recurring weekly/monthly reports and control frequency/content. | Asked as next question; user has not answered. |
| Report delivery | In-app delivery was suggested as a possibility, but no final delivery method approved. | Open. |

## C. Open product questions

1. Should owners schedule recurring reports? If yes, which frequencies, delivery channels, permissions, and controls?
2. What is the detailed report catalogue, beyond conversational custom reports?
3. What should the first usable MVP include beyond the requirements already approved?
4. What is the detailed business setup data model and confirmation workflow?
5. How should variations, packages, bundles, custom work, and changing product/service offerings be represented? This was previously identified as unresolved.
6. What are the detailed branch-specific capabilities and consolidated owner-level views?
7. What roles, permissions, audit logs, and approval levels are required for owners, partners, and employees?
8. What are the detailed alert severity levels, channels, quiet hours, and owner controls?
9. What should be included in the Business Insights section at launch, and what minimum data thresholds prevent misleading conclusions?
10. What are the technology stack, database, architecture, AI provider/model, hosting, security, deployment, and integration choices? None are finalised in the currently available approved record.
11. What exact first-release scope and publishing workflow are required for the separate social/marketing product?
12. Which social platforms and official APIs/integrations are in scope, and what permissions are required?
13. What competitor discovery/confirmation workflow and matching criteria should the marketing product use?
14. Complete the competitor research for OnePost Cloud, Postsiva, SocialPlus, and DigiCard using verified sources.
15. How should the two products expose their future integration interfaces without creating runtime dependency?

## D. Deferred ideas / not first-release commitments

- Competitor strategy analysis.
- Online competitor price comparison.
- Competitor product sales/performance inference.
- Detailed marketing-product cost model and pricing.
- Website, domain, hosting, e-commerce, catalogue, online ordering, customer chat, and payments were described as broad later directions in earlier planning; their exact release status is not finalised.
- Recurring report scheduling remains undecided.

## E. Next discussion point

The last assistant question asked whether owners should schedule recurring reports (for example weekly sales summaries or monthly financial reports). Await the owner's answer before marking it approved.


## F. Brand identity decisions and current direction

| ID | Decision | Current rule / status |
|---|---|---|
| D-031 | Premium global-tech positioning | **Approved.** The brand's look and feel must consistently communicate premium global technology. Ease and accessibility must not dilute visual sophistication. |
| D-032 | Apple as reference | **Approved as a reference, not a template.** Apple is the closest reference selected by the user. Do not copy its identity or assets. |
| D-033 | Combined brand expression | **Approved.** Combine understated, minimal elegance for everyday identity with bold, high-impact presentation where appropriate (such as launches and showcases). The product interface remains clean, intuitive, and exceptionally easy to use. |
| D-034 | Blue/orange palette exploration | **Exploratory only.** Darker royal blue with fire orange was discussed. No exact palette, hex values, colour roles, or final orange intensity is approved. |
| D-035 | Beige/copper alternatives | **Exploratory only.** Deep royal blue with beige or brushed copper was considered. Neither is approved as the final palette. |

| D-036 | Retain two luxury palette candidates | **Exploratory options retained; neither approved.** Deep Green Luxury: #123524 / #C6B58B / #F1EEE5. Deep Blue Luxury: #0B1740 / #C5AD80 / #000000. User explicitly wants both kept for now and finalised later. Compare both in the same product interface before selecting. |

### Brand questions still open

1. Confirm the final colour palette and exact colour roles.
2. Decide whether orange should be vivid/fire-like or more restrained.
3. Define typography, iconography, spacing, motion, and visual-system rules.
4. Translate the brand direction into product UI principles without compromising effortless usability.


## G. Mobile platform and store-release requirement

| ID | Decision | Current rule / status |
|---|---|---|
| D-037 | iOS and Android release | **Approved, 24 Dec 2026.** be.eaze.ness is intended for release through both the Apple App Store and Google Play Store. Cross-platform compatibility, platform-specific requirements, privacy/security/accessibility, testing, and store-review readiness are constraints from architecture through release—not a later port. This does not yet approve a specific framework, stack, minimum OS version, or device matrix. |

### Mobile engineering questions to resolve before stack approval

1. Which cross-platform framework and native integration approach best satisfy the product requirements and both stores' current policies/toolchains?
2. What minimum iOS and Android versions, phone/tablet sizes, and device capabilities will be supported?
3. Which device capabilities are genuinely needed (camera, microphone, photo/library access, notifications, file access, background tasks), and what is the least-privilege permission design for each?
4. What are the app's privacy/data lifecycle requirements, including account creation/deletion, user data export/deletion, consent, retention, and disclosures?
5. What accessibility, localisation, right-to-left layout, offline/network recovery, security, and performance test matrices are required?
6. What device/emulator coverage, automated tests, manual release checks, store metadata, screenshots, declarations, and reviewer access are needed for each release?

These are design questions, not reasons to claim implementation or store compliance already exists. Recheck Apple's and Google's current requirements at relevant milestones.


## H. Logo concept direction

| ID | Decision | Current rule / status |
|---|---|---|
| D-038 | Preferred logo concept | **Preferred for refinement, 24 Dec 2026; not final approval.** User prefers the dragon sigil from the first side-by-side concept comparison: a standalone, symmetrical mark using the dragon face, neck, and outward/rising wings, with Eastern elegance and Western strength. The abstract alternative was not preferred. Refine the symbol and test recognisability at app-icon size before treating any artwork as final. The mockup's colours, wordmark, tagline, effects, and exact geometry are not approved. |

### Logo work still open

1. Refine the dragon silhouette, proportions, geometry, and detail level.
2. Ensure the standalone mark remains distinctive and legible at small app-icon sizes and in monochrome.
3. Decide the wordmark typography and symbol/wordmark lockups.
4. Revisit final palette independently; the concept mockup does not approve its colours.
5. Produce clean, scalable production artwork only after the concept is approved.


## I. Refined logo iteration feedback — 24 December 2026

| ID | Decision | Current rule / status |
|---|---|---|
| D-039 | First refined dragon-sigil iteration | **User likes the generated iteration.** Continue refining from this visual direction; do not restart from the abstract option. This is positive approval of the current concept iteration, not final approval of production artwork, wordmark, colours, or complete identity. |

### Remaining logo checks

1. Refine only where needed while preserving the qualities the user liked.
2. Validate the standalone mark in monochrome and at app-icon sizes.
3. Resolve wordmark/lockups and final palette separately.
4. Prepare production vector artwork only after explicit final approval.


## J. Logo refinement comparison — 24 December 2026

| ID | Decision | Current rule / status |
|---|---|---|
| D-040 | Preserve first refined dragon; borrow bold/minimal restraint | **User-approved direction for further exploration, not final artwork approval.** User said Bold & Minimal was the closest of the three new variations, but still preferred the first refined dragon concept over all three. Keep the first refined concept as the baseline and make it cleaner, sharper, and less cluttered without changing its recognisable character or overall design. The frightening crest iteration was rejected and must not be used as a reference. |

### Current logo refinement rule

The first refined dragon-sigil remains the preferred concept. "Bold & Minimal" describes a quality to borrow—not a replacement design. Preserve the original face, neck, wings, proportions, personality, and silhouette. Further generation still requires a proposal followed by explicit user approval.


## K. Logo direction closed; typography is next — 24 December 2026

| ID | Decision | Current rule / status |
|---|---|---|
| D-041 | Keep the first refined dragon logo; stop further iterations | **User decision.** Keep the first refined dragon-sigil concept exactly as created. The user said it looks good and does not need flattening. Do not generate additional logo versions or edit the logo unless the user explicitly reopens the subject. Later variations and cleanup attempts do not replace the first refined concept. |

### Typography workstream

Typography is now the active brand-design topic. The wordmark typeface and wider product typography system remain undecided. Evaluate options against the premium global-tech positioning, understated everyday elegance, confident character, approachability, legibility, and multilingual needs. Do not treat any assistant recommendation or visual sample as approved until the user selects it.
