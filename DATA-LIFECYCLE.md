# Character.AI data lifecycle: collection to transfer

> **INDEPENDENCE DISCLAIMER:** Elarumi and this research project are independent and are not affiliated with, endorsed by, sponsored by, or acting on behalf of Character.AI, Character Technologies, Inc., Google, Disney, or any associated companies, platforms, products, or services. All names and trademarks belong to their respective owners. This is independent research, not legal advice.

**Snapshot:** 3 December 2026  
**Purpose:** Explain the possible paths of user information without claiming access to Character.AI's internal systems.

## High-level lifecycle

```mermaid
flowchart TD
 A[User registration and device access] --> B[Directly supplied account/profile data]
 A --> C[Prompts, messages and uploaded media]
 C --> D[Conversation context and generated replies]
 B --> E[Service operations and account management]
 D --> F[Storage and conversation history]
 D --> G[Safety, moderation and reporting]
 B --> H[Analytics, security and usage records]
 C --> I[Potential model-development pipeline]
 I --> J[Filtering, de-identification or aggregation]
 J --> K[Training, fine-tuning or evaluation datasets]
 F --> L[Access, export or deletion request]
 G --> M[Retention for safety/legal purposes]
 H --> N[Service providers and infrastructure]
 F --> O[Bankruptcy transaction / buyer access question]
 K --> P[Models, weights, embeddings or derived artefacts]
 O --> Q[Post-sale controller and buyer use]
```

## Stage-by-stage explanation

| Stage | Examples | What is known | What remains unknown |
|---|---|---|---|
| 1. Collection | Registration, profile, device/network events, chat prompts, media | Company policy summary identifies account information, interaction data and IP addresses; features imply other input types | Exact field inventory, event taxonomy, device IDs, cookies and per-feature collection |
| 2. Generation | Character responses, conversation context, media outputs | Core function of platform | Whether generated outputs are retained indefinitely, used in analytics or selected for training |
| 3. Storage | Saved chat histories, Characters, account records, moderation/support logs | Chat history and user accounts are part of the product; bankruptcy dispute concerns chat records | Databases, backups, retention periods, deletion propagation |
| 4. Service processing | Search, recommendations, personalisation, customer support, security | Company privacy and training-setting summaries identify several purposes | Exact vendors, processors, internal access roles and data flows |
| 5. Safety processing | Input/output classifiers, moderation, reports, age assurance | Safety Center describes classifiers and moderation; age assurance announced | Inputs, scores, false-positive rates, retention, appeals and vendor access |
| 6. Model development | Public, user text/interaction, internal, synthetic, open-source, commercial datasets | March 2026 company documentation lists these source categories | Which user records, time periods, models, opt-outs, filters, provenance and memorisation risk |
| 7. Deletion/rights | Access, correction, objection, erasure, portability and training opt-out | July 2026 summary describes UK/EEA rights and training opt-out | Fulfilment times, exceptions, backup purge, downstream vendor deletion, model unlearning |
| 8. Sale/transfer | Account data, chats, models, business assets, transition services | Auction and state objections make this a live issue; company announced teen-account exclusion | Final asset scope, recipient roles, safeguards, onward transfer, user notice and technical transfer |
| 9. Post-sale use | Continued service, new policy, new processing | Buyer selected for platform; transaction subject to court approval/closing | Closing status, new controller, retention and actual practices |

## Critical distinctions

- **Collection is not training.** The existence of a stored chat does not prove it was used to train a model.
- **Training is not necessarily pre-training.** Fine-tuning, evaluation, safety classifier training and ranking systems may be different.
- **De-identification is not automatic anonymisation.** Re-identification risk depends on method, context and remaining identifiers.
- **Deletion from the app is not necessarily deletion everywhere.** Backups, logs, vendors and model artefacts require separate evidence.
- **Sale of the platform is not automatically sale of every dataset.** The executed transaction documents and sale order define scope.
- **A policy statement is not an audit.** Technical implementation requires evidence.

## Evidence needed to complete this lifecycle

1. Full policy versions and cookie notices.
2. Data protection impact assessments and records of processing.
3. Processor/subprocessor list and data-processing agreements.
4. Data retention and deletion schedules.
5. Model and dataset provenance manifests.
6. Opt-out implementation and audit logs.
7. Data subject request records and deletion propagation evidence.
8. Purchase agreement schedules, privacy covenants and transition-services terms.
9. Ombudsman report and court sale order.
10. Buyer's post-closing privacy notices and data map.

---

> **INDEPENDENCE DISCLAIMER:** Elarumi and this research project are independent and are not affiliated with, endorsed by, sponsored by, or acting on behalf of Character.AI, Character Technologies, Inc., Google, Disney, or any associated companies, platforms, products, or services. All names and trademarks belong to their respective owners. This is independent research, not legal advice.
