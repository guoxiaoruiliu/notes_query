# Project intention and use case

## Rephrased project intention

I want to build a searchable notebook of short, memorable explanations for unusual events that affect work during a monthly or period-end close. When a one-off situation forces a team to make a special journal entry—or another exceptional operational decision—we capture what happened, who was involved, why the action was needed, and what later confirmed or replaced it.

Months later, a person should be able to ask a natural-language question such as, "Why was there a special journal entry in March 2025?" and get a grounded answer that recalls the incident, the teams involved, the reason for the entry, and its follow-up.

## Core use case

At close, teams are busy and often record only a terse comment beside a non-routine entry. The entry may be clear to the preparer at the time but hard to interpret after staff changes, a quarter, or a year. This project preserves the missing business context in searchable notes, so users can understand the story behind a decision rather than infer it from an entry description or account codes alone.

The notebook is a memory aid and discovery tool. It complements—not replaces—accounting records, approval workflows, policy documentation, or professional judgment. Answers should point back to the source note and say when the record does not contain enough information.

## Lightweight prototype approach

For a small notes folder, keep the first version simple: find a few Markdown sections using the words in the question, then give those sections and the question to the already-installed local GPT-2 model. This avoids installing and maintaining a vector database, embedding model, and indexing pipeline. The notes and questions stay on the user's computer; there is no hosted API.

The sample notebook uses the GPT-2 model already present at its configured local path, so it does not download model files or make paid API calls. If the model folder is moved, update `MODEL_PATH` in the notebook. GPT-2 is a base text-generation model rather than a chat-trained assistant, so its generated answer may be inaccurate; the notebook shows the retrieved note excerpts beside the draft answer for verification.

For each session, run the **Setup** cell once to load GPT-2, then run the **Ask a question** cell for each query. Type at the notebook input prompt and press Enter; the draft answer and matching note excerpts appear below that cell.

This lightweight approach is suitable while the notes are small. If the notebook grows, improve the local search later rather than starting with a larger stack than the project needs.

## Accounting manager use case

An accounting manager may remember the approximate month, site, account, and size of an unexplained balance movement, but not the JE reference or the operational cause. She can ask a broad question such as, "What happened in February at the Aalen factory in the fixed-asset account? I remember a fluctuation of around two million." The notebook should retrieve the February Aalen incident even though the question does not use the exact JE number or amount.

For the fictional February example, the note says the Aalen Machinery & Equipment general-ledger activity was approximately €2.04 million higher than the fixed-asset subledger because an ERP timeout led to the same €2.04 million assembly-line invoice being posted twice to the general ledger. ERP Support confirmed the retry, AP matched the invoice, and Fixed Asset Accounting reversed only the duplicate posting and reconciled the balances. The intended answer should make clear that this is a fictional example and that the note attributes the variance to a duplicate posting—not a second asset or additional supplier cost.

This supports questions such as:

- What caused the roughly €2 million fixed-asset fluctuation at Aalen in February 2025?
- Was the Aalen Machinery & Equipment variance a real asset addition or an interface duplicate?
- Which teams investigated the Aalen fixed-asset variance, and what confirmed the cause?
- What was reversed, and what asset or invoice remained after the correction?
- Show unusual fixed-asset movements around €2 million by factory and month.

The last question points to a useful future capability: combine semantic retrieval with structured filters for period, site, account, currency, and amount range. Amount searches should use a defined comparison basis (for example, month-over-month account movement versus a JE amount); the note should state that basis so the system does not mistake one for the other.

## Expanded use cases for non-accountants

- **Operations and plant teams:** Recall why a production interruption, emergency repair, count variance, or delayed shipment affected a close-period decision.
- **HR and Payroll:** Understand why late time sheets, a shift change, bonus estimates, or unused-leave balances led to a temporary adjustment.
- **Procurement and suppliers:** Find the context behind a rebate estimate, missing invoice, price dispute, or supplier credit.
- **Sales, Customer Service, and Billing:** Explain why a customer claim, delayed delivery confirmation, credit, or invoice cutoff required special handling.
- **IT and ERP support:** Connect a failed interface, master-data issue, or rate-feed outage to the manual workaround and later system correction.
- **Legal, Tax, and Compliance:** Retrieve the business event and approved estimate behind a provision or reporting adjustment, while respecting access controls.
- **Accounting managers:** Investigate an unexplained balance movement using partial clues such as period, factory, account, and approximate amount; find the incident, teams, cause, correction, and reconciliation evidence without already knowing the JE number.
- **Managers and new team members:** Learn how an unusual decision came about, which teams contributed, what evidence supported it, and what follow-up was expected.
- **Auditors and reviewers:** Locate the recorded rationale and supporting-document references faster. The notebook should not be treated as evidence that an entry was approved or correct unless the source records establish that.

## Useful questions to test

- What happened in March 2025 that led to JE-2025-03-885?
- Which teams were involved when the February overtime was accrued, and what did they use to estimate it?
- Why was the April intercompany posting manual? What did IT do afterward?
- Which month involved damaged packaging, and what evidence supported the write-off?
- What was the October EDI problem, and how did it affect billing?
- Which entries were expected to reverse, and what actual document or system posting replaced them?
- Did the notes say whether the September legal estimate was final?
- Find the incident about a rate-feed outage. What was manually calculated and how was duplication checked?
- Explain the November adjustment in everyday language to someone outside Finance.
- What does the notebook not tell us about the approval or correctness of a particular JE?
- What happened in February at the Aalen factory in the fixed-asset account? I remember a fluctuation around two million.
- Was the roughly €2.04 million Aalen variance a new purchase or a duplicate posting? Which records support that conclusion?
- Find fixed-asset incidents by factory, account, period, and approximate amount.

## Suggested answer behavior for the project

1. Answer in plain language first, then include relevant accounting terms when useful.
2. Name the month, JE reference, event, involved teams, reason, and follow-up when present in the note.
3. Distinguish recorded facts from estimates, expectations, or later outcomes.
4. Cite or identify the source note so the user can verify the answer.
5. If a detail is missing—such as the final actual amount, approval, or accounting policy—say that it is not in the note instead of guessing.
6. Treat all entries in the 2025 sample as fictional test data, not real company records or posting advice.

## Suggestions to make the notebook more useful

- Keep a consistent set of searchable fields for every incident: period, event date, site/entity, account name and code, amount and currency, what the amount compares to, teams, JE reference, cause, action, status, and follow-up evidence.
- Keep the first prototype as a direct question over the small notes folder. If it becomes too large for the model context, add local semantic search and exact filters for fields such as month, factory, account, and amount range; embeddings alone are not reliable for exact numeric or account-code matching.
- Preserve the source filename and a link or reference to approved supporting records. Apply access controls and redact personal, supplier-confidential, or otherwise sensitive details.
- Record whether a JE is proposed, posted, reversed, or reconciled, plus who confirmed the follow-up. This prevents an old estimate from being presented as a final result.
- When a question could match multiple periods or sites, show the top matches or ask for clarification rather than silently choosing one.
- Once the workflow is useful, consider a simple launch button or small web page so teammates can ask questions without opening notebook code.

## data is not sent to gpt online for a prompt

GPT-2 generates responses strictly offline on your machine, and your Markdown notes and financial data are never sent to an online GPT service or external API.   Why It Stays Completely OfflineLocal model weights: Your notebook loads gpt2 from your local disk/cache (C:\Users\gliu3\.cache\huggingface\hub\models--gpt2) into memory via AutoModelForCausalLM and HuggingFacePipeline rather than calling an online endpoint.Local vector store: Your .md files are read from your local notes/ folder, embedded locally with sentence-transformers/all-MiniLM-L6-v2, and stored in your local chroma/ directory.No cloud API calls: answer_question builds the prompt in Python and calls your local llm.invoke(prompt), keeping both the retrieved notes and the generated output inside your local environment.