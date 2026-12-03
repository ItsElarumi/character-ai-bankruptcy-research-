# Consumer data transfer and asset-sale investigation

> **INDEPENDENCE DISCLAIMER:** Elarumi and this research project are independent and are not affiliated with, endorsed by, sponsored by, or acting on behalf of Character.AI, Character Technologies, Inc., Google, Disney, Smirks and Pangs Acquisition LLC, Immersive Holdings LLC, or any associated companies, platforms, products, or services. All names and trademarks belong to their respective owners. This is independent research, not legal advice.

**Snapshot:** 3 December 2026  
**Proceeding:** *In re Character Technologies, Inc.*, No. 26-11603 (BLS).

## What the company announced

On 2 December 2026, Character.AI announced that Smirks and Pangs Acquisition LLC was selected as successful bidder for the consumer platform, including the brand, website, mobile apps, AI models and certain other assets, with a bid described as more than $32 million in cash and other valuable consideration. The company said user information transfers with the platform so users can continue accessing accounts, Characters and chat histories. It said no under-18 accounts or associated data transfer to Smirks and Pangs. It identified Immersive Holdings LLC as backup bidder if the primary transaction does not close.

The company also announced Disney as successful bidder for specified assets, including a non-exclusive, perpetual licence to certain intellectual property and certain claims, for $20 million. Both transactions remain subject to court approval and customary closing conditions; the company anticipated closing around 31 December. [Primary company announcement](https://blog.character.ai/character-ai-announces-successful-completion-of-section-363-sales-auction/).

## What this investigation must establish

The question is not simply whether “user data is being sold”. The investigation must identify the precise legal and technical structure:

- Which datasets, accounts, chat histories, media, logs, metadata, moderation records and derived information are included in the platform asset package?
- Which categories are expressly excluded?
- Does the buyer receive raw records, de-identified records, backups, model weights, embeddings, training datasets or only operational access?
- Are the buyer's rights limited to continuing the service, or can information be repurposed for analytics, model training, advertising, profiling or other uses?
- Who is the controller/business responsible after closing?
- What happens to opt-outs, deletion requests, complaints, legal holds and data-subject rights?
- What safeguards apply to sensitive data, minors' data and information about vulnerable users?
- Can the buyer transfer, license, disclose or sell the data onward?
- What happens if the transaction fails and the backup bidder takes over?

## Competing positions

### Debtor/company representation
The company describes the platform deal as a going-concern transfer intended to continue the service, not a sale to a data broker. It says user information transfers with the platform for continuity and that under-18 accounts and associated data will not transfer to Smirks and Pangs. This is a company statement; independently verify definitions, scope, technical implementation and contractual enforceability.

### State and regulator objections
State filings raise concerns about transfer of chat histories and other user information, including minors' information, consent, deletion, vendors and possible personal-data exposure through models. Those are objections and legal arguments, not findings that the buyer will misuse data. See [Docket 219 PDF](https://www.ag.state.mn.us/Office/Communications/2026/docs/11603_Character-AI_Filing.pdf).

### Privacy ombudsman
The court appointed a consumer privacy ombudsman under 11 U.S.C. §332 because the proposed sale may involve personally identifiable and other sensitive user information. Appointment does not itself establish the ombudsman's conclusions. Obtain the report, recommendations, redactions and court treatment.

### Creditors' committee
The committee's public objection to the Disney transaction is a separate dispute about price, releases and transaction process. It should not be conflated with the platform data transfer. PPC Land reported on 3 December that the committee argues the Disney package is inadequately valued relative to the employee compensation/retention budget and challenges releases. These are the committee's arguments, not court findings. [Report](https://ppc.land/disneys-20m-character-ai-deal-faces-objection-from-the-companys-creditors/).

## Contract and order checklist

- [ ] Final platform asset purchase agreement, all schedules and amendments
- [ ] Final Disney stalking-horse agreement, TSA and exclusivity/prepayment agreement
- [ ] Definitions of “user data”, “personal information”, “customer data”, “platform assets” and excluded data
- [ ] Data-processing/controller allocation and permitted purposes
- [ ] Privacy notices, user communications and any consent/notice mechanism
- [ ] Retention, deletion, export and data-subject request obligations
- [ ] Security standards, incident notification and audit rights
- [ ] Subprocessor and onward-transfer controls
- [ ] Model, dataset, embedding and backup treatment
- [ ] Under-18 account identification, exclusion and technical verification
- [ ] Ombudsman report and recommendations
- [ ] Final sale orders and any privacy-specific findings
- [ ] Closing notice and post-closing controller identity

## Technical verification questions

A contractual promise not to transfer under-18 accounts is not equivalent to evidence that all related data has been identified and excluded. Verification should test:
1. Account classification logic and date of age determination.
2. Treatment of accounts with unknown, disputed or changed age.
3. Chat records copied into logs, backups, moderation systems and analytics stores.
4. Data associated with minor users inside shared Characters, public content or multi-user features.
5. Training/evaluation corpora and model artefacts derived from earlier content.
6. Vendor copies and disaster-recovery replicas.
7. Audit trail proving excluded records were not exported or made accessible.

Do not assume every item exists or was transferred; these are questions to resolve through evidence.

## Legal framework to research

- 11 U.S.C. §363(b) and §363(f): sale authority and free-and-clear issues.
- 11 U.S.C. §332: consumer privacy ombudsman.
- 11 U.S.C. §363(b)(1): restrictions and notice relevant to sale of personally identifiable information where applicable.
- Applicable U.S. state privacy and consumer-protection statutes.
- UK GDPR and Data Protection Act 2018 for relevant UK users, including international transfer and controller-change questions.
- EEA GDPR for relevant EEA users.
- Children's privacy laws and age-appropriate design obligations, where applicable.

This list is a research map, not a legal conclusion about which law applies or whether a transaction complies.

---

> **INDEPENDENCE DISCLAIMER:** Elarumi and this research project are independent and are not affiliated with, endorsed by, sponsored by, or acting on behalf of Character.AI, Character Technologies, Inc., Google, Disney, Smirks and Pangs Acquisition LLC, Immersive Holdings LLC, or any associated companies, platforms, products, or services. All names and trademarks belong to their respective owners. This is independent research, not legal advice.
