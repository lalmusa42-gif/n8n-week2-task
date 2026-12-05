# 🤖 Customer Inquiry Workflow with AI Categorization & Human Review (n8n + Gemini + Google Sheets + Gmail)

> **Task 26 (Intermediate) – Week 2 Submission | CODIORA HOUSE (PRIVATE) LIMITED**
> An improved version of the Week 1 customer inquiry system. It receives customer questions through a form, categorizes them (**Pricing, Services, Support, General**), drafts a reply with AI, logs everything in Google Sheets, and then **asks a human to approve or reject the draft by email before anything is sent externally.**

---

## 📑 Table of Contents

1. [Project Overview](#1--project-overview)
2. [Task Requirements & How They Were Met](#2--task-requirements--how-they-were-met)
3. [What Changed Since Week 1](#3--what-changed-since-week-1)
4. [Tech Stack](#4--tech-stack)
5. [Workflow Architecture](#5--workflow-architecture)
6. [Node-by-Node Explanation](#6--node-by-node-explanation)
7. [How Data Flows Between Nodes](#7--how-data-flows-between-nodes)
8. [Google Sheet Structure](#8--google-sheet-structure)
9. [Sample Inputs and Outputs (5 Inquiries)](#9--sample-inputs-and-outputs-5-inquiries)
10. [Screenshots Walkthrough](#10--screenshots-walkthrough)
11. [Setup Guide (A to Z)](#11--setup-guide-a-to-z)
12. [Known Issues & Recommended Fixes](#12--known-issues--recommended-fixes)
13. [Troubleshooting & Lessons Learned](#13--troubleshooting--lessons-learned)
14. [Possible Future Improvements](#14--possible-future-improvements)
15. [Repository Structure](#15--repository-structure)
16. [Author](#16--author)

---

## 1. 📌 Project Overview

In Week 1 the workflow could classify an inquiry, write an AI reply and save it to Google Sheets. The reply, however, was produced and stored **without anyone checking it**. AI can make mistakes (wrong prices, wrong tone, made-up facts), so a business should never send AI text to a customer without a person reviewing it.

**Week 2 solves this.** The workflow now works like this:

1. A customer submits the **Contact Us** form (Name, Email, Message).
2. **Google Gemini** classifies the message into **Pricing, Services, Support or General**.
3. A second Gemini call **drafts a reply**.
4. The inquiry, category, AI draft and a status of **"Pending Review"** are saved in **Google Sheets**.
5. A **Gmail "Send and Wait" email** is sent to the reviewer containing the customer details, the category, the AI draft, and two buttons: **Approve and Send** and **Reject**. **The workflow pauses until the reviewer clicks one.**
6. After the click, an **If node** checks the decision and splits the workflow into a **true** branch (approved) and a **false** branch (rejected).

**Workflow name in n8n:** `Customer Inquiry Automation`

---

## 2. ✅ Task Requirements & How They Were Met

The task brief is in [`screenshots/01-task-brief.png`](screenshots/01-task-brief.png).

> **Objective:** Improve your existing customer inquiry system so that it can receive sample questions and prepare suitable responses.

| # | Requirement from the task | How it was implemented |
|---|---------------------------|------------------------|
| 1 | Create at least five fictional customer inquiries | 5 fictional customers submitted through the form: Haseeb, Noor, Fareeha, Muhammad Mus…, Faheem (see [Section 9](#9--sample-inputs-and-outputs-5-inquiries)) |
| 2 | Organize them into categories such as pricing, services, support and general questions | `Classify Inquiry` assigns one of **Pricing / Services / Support / General** |
| 3 | Use an AI tool to generate suitable responses | `Generate Reply` + **Google Gemini** writes a draft reply |
| 4 | Connect the steps using n8n or another free workflow tool | Everything is connected in **n8n Cloud** |
| 5 | Test the workflow with different sample inquiries | 5 different inquiries across all 4 categories were tested |
| 6 | Add a step for human review before any response is sent externally | `Human Review` (Gmail *Send and Wait for Response*) + `If` node. Nothing can go out until a person approves. |

**Submit:** *workflow screenshots or export, sample inputs and outputs, and a short explanation of how it works.* ✔️ All included in this repository (screenshots folder, workflow JSON, Section 9, and Sections 1/7).

---

## 3. 🔄 What Changed Since Week 1

| Area | Week 1 | Week 2 |
|------|--------|--------|
| Categories | Sales, Support, General | **Pricing, Services, Support, General** (matches the Week 2 brief) |
| Sheet columns | Timestamp, Name, Email, Message, Category, AI Response | Added **Inquiry ID** and **Status** (`Pending Review`) |
| Human review | ❌ None | ✅ Gmail approval email with **Approve and Send / Reject** buttons |
| Decision handling | ❌ None | ✅ **If** node with `true` / `false` branches |
| Nodes in main flow | 4 | **6** (+ 2 Gemini model sub-nodes) |

---

## 4. 🧰 Tech Stack

| Tool | Purpose |
|------|---------|
| **n8n Cloud** | Workflow automation platform |
| **n8n Form Trigger** | Public "Contact Us" form that starts the workflow |
| **Basic LLM Chain (LangChain nodes)** | Sends prompts to the AI model and returns text |
| **Google Gemini Chat Model** | The AI used for categorizing and drafting replies |
| **Google Sheets** | Log of all inquiries and their review status |
| **Gmail (Send and Wait for Response)** | Sends the approval email and pauses the workflow until a human responds |
| **If node** | Routes the workflow based on the reviewer's decision |

---

## 5. 🏗️ Workflow Architecture

```mermaid
flowchart LR
    A["📝 On form submission<br/>(Form Trigger)"] --> B["🧠 Classify Inquiry<br/>(Basic LLM Chain)"]
    B --> C["✉️ Generate Reply<br/>(Basic LLM Chain)"]
    C --> D["📊 Append row in sheet<br/>(Google Sheets)"]
    D --> E["👤 Human Review<br/>(Gmail: Send and Wait)"]
    E --> F{"If<br/>approved?"}
    F -->|true| G["✅ Approved branch<br/>(send reply here)"]
    F -->|false| H["❌ Rejected branch"]
    M1["Gemini Chat Model"] -.-> B
    M2["Gemini Chat Model1"] -.-> C
```

**In plain words:**

```
Customer submits form
        │
        ▼
 [On form submission]   captures Name, Email, Message, submittedAt, formMode
        │
        ▼
 [Classify Inquiry]  ◄─ Gemini   → "Pricing" / "Services" / "Support" / "General"
        │
        ▼
 [Generate Reply]    ◄─ Gemini   → AI draft reply
        │
        ▼
 [Append row in sheet]           → saves the row with Status = "Pending Review"
        │
        ▼
 [Human Review]  (Gmail)         → emails reviewer, WAITS for Approve / Reject
        │
        ▼
 [If]  ──► true  (approved)
       └─► false (rejected)
```

Solid arrows = main data flow. Dotted lines = AI model connections (sub-nodes).

---

## 6. 🔍 Node-by-Node Explanation

The workflow has **6 main nodes + 2 AI model sub-nodes**.

### Node 1 – `On form submission` (Form Trigger)

| | |
|---|---|
| **Node type** | n8n Form Trigger |
| **Role** | The **starting point**. It hosts a web form and starts the workflow whenever someone submits it. |
| **Screenshots** | [`02`](screenshots/02-contact-form-filled.png), [`03`](screenshots/03-form-submitted.png) |

**Why this node:** The task needs a way to *receive* sample questions. The Form Trigger gives a ready, professional form without building any website.

**Configuration / fields explained:**

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Form Title** | `Contact Us` | Heading of the form |
| **Form Description** | *Have a question? Send us a message and our team will get back to you shortly.* | Helper text under the title |
| **Field – Name** | Text, **Required** | Customer's name, used in the greeting and in the sheet |
| **Field – Email** | Email, **Required** | Customer's address, validated for email format |
| **Field – Message** | Textarea, **Required** | The actual inquiry, the main input for the AI |
| **Submit button** | `Submit` | Sends the data into the workflow |
| **Completion message** | *Form Submitted – Thank you! We have received your message and will reply to you soon.* | What the customer sees after submitting |

The red `*` beside each label means the field is mandatory.

**Output (one item per submission):**

| Field | Example | Meaning |
|-------|---------|---------|
| `Name` | `Faheem` | Typed name |
| `Email` | `faheem3@gmail.com` | Typed email |
| `Message` | `Can you send me a quote for 20 employees? We want to start next month.` | The inquiry |
| `submittedAt` | ISO date-time | Added automatically by n8n |
| `formMode` | `test` | `test` when the test URL is used, `production` when the published URL is used |

> The banner *"This is a test version of your form"* (screenshot 03) appears because the **test URL** (`/form-test/...`) was used. In the Week 2 screenshots the workflow shows a **Publish** button (not yet published), which is why the test URL was used.

---

### Node 2 – `Classify Inquiry` (Basic LLM Chain)

| | |
|---|---|
| **Node type** | Basic LLM Chain |
| **Role** | Reads the customer message and returns **one category word**. |
| **Model** | `Google Gemini Chat Model` |

**Why this node:** Categorizing is a single question with a single short answer, so a simple LLM Chain is faster and cheaper than a full AI Agent.

**Configuration / fields explained:**

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Source for Prompt (User Message)** | `Define below` | The prompt is typed inside the node |
| **Prompt (User Message)** | See below | Instruction + customer message |
| **Require Specific Output Format** | OFF | Only plain text is needed |
| **Model** (sub-node) | `Google Gemini Chat Model` | Supplies the AI |

**Prompt (as used in the workflow):**

```text
You are a customer inquiry classifier for a business. Read the customer
message below and classify it into exactly ONE of these categories:

- Pricing: questions about prices, packages, quotes, plans or discounts.
- Services: questions about what services/products the business offers.
- Support: problems, complaints, billing mistakes, delays or technical help.
- General: feedback, thanks, office timings, location or general info.

Customer message: {{ $('On form submission').item.json.Message }}

Reply with one word only.
```

- `{{ $('On form submission').item.json.Message }}` is an **n8n expression**: *go to the node "On form submission", take the matching item, read its `Message` field*. At run time the real customer text is inserted.
- *"Reply with one word only."* keeps the output clean (e.g. `Pricing`) so it can be saved directly.

**Output:** `{ "text": "Pricing" }`. The AI answer is always in a field called **`text`**.

---

### Node 3 – `Google Gemini Chat Model` (for Classify Inquiry)

| | |
|---|---|
| **Node type** | Google Gemini Chat Model (AI sub-node) |
| **Role** | Provides the language model used by `Classify Inquiry` |

LLM Chain nodes have no AI inside them. They need a model sub-node plugged into the **Model** socket (the red `*` on the chain means this connection is mandatory). Gemini was chosen because it is fast, capable and has a free tier.

| Setting | Explanation |
|---------|-------------|
| **Credential** | Google Gemini (PaLM) API credential with an API key from Google AI Studio |
| **Model** | A Gemini chat model chosen from the dropdown |

---

### Node 4 – `Generate Reply` (Basic LLM Chain)

| | |
|---|---|
| **Node type** | Basic LLM Chain |
| **Role** | Writes a **short, polite draft reply** based on the customer's name, message and category. |
| **Model** | `Google Gemini Chat Model1` |

**Why this node:** The task asks to "use an AI tool to generate suitable responses". Keeping reply-writing in its **own** chain (separate from classification) makes each step simple and easy to debug.

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Source for Prompt (User Message)** | `Define below` | Prompt typed in the node |
| **Prompt (User Message)** | See below | Instructions + customer data |
| **Require Specific Output Format** | OFF | Free text reply |
| **Model** (sub-node) | `Google Gemini Chat Model1` | Supplies the AI |

**Recommended prompt:**

```text
You are a friendly customer service assistant for a business.
Write a short, polite reply (3 to 5 sentences) to the customer below.
Match the reply to the category. Do not invent prices or promises.
Sign off as "Customer Care Team".

Customer name: {{ $('On form submission').item.json.Name }}
Category: {{ $('Classify Inquiry').item.json.text }}
Customer message: {{ $('On form submission').item.json.Message }}
```

> ⚠️ See [Section 12](#12--known-issues--recommended-fixes). In the Week 2 test run, several AI drafts did **not** use the customer's data correctly. The prompt above (with all three values inserted through expressions) is the recommended fix.

**Output:** `{ "text": "Hi Faheem, ... Best regards, Customer Care Team" }`

---

### Node 5 – `Google Gemini Chat Model1` (for Generate Reply)

Same node type as Node 3, attached to the **Model** socket of `Generate Reply`. It uses the same Gemini credential, but it is a separate node so the two steps can use different models later (for example a cheaper model to classify and a stronger one to write). The `1` is added automatically by n8n to avoid duplicate names.

---

### Node 6 – `Append row in sheet` (Google Sheets)

| | |
|---|---|
| **Node type** | Google Sheets |
| **Role** | Saves every inquiry, category and AI draft as a **new row** with status **Pending Review**. |
| **Screenshot** | [`07-google-sheet-results.png`](screenshots/07-google-sheet-results.png) |

**Why this node:** It acts as a simple database and an audit trail. Every inquiry is recorded **before** the human review, so nothing is lost even if the reviewer takes time to respond.

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Credential** | `Google Sheets account` | OAuth2 connection to Google Sheets |
| **Resource** | `Sheet Within Document` | Work with a tab inside a spreadsheet |
| **Operation** | `Append Row` | Adds a new row at the bottom, never overwrites |
| **Document** | chosen `From list` | The spreadsheet file |
| **Sheet** | `Sheet1` | The tab |
| **Mapping Column Mode** | `Map Each Column Manually` | Each column is linked to a specific value |

**Column mapping (typical expressions):**

| Column | Value | Source |
|--------|-------|--------|
| **Inquiry ID** | unique number (e.g. `47`) | Appears to be the n8n execution ID (`{{ $execution.id }}`) |
| **Timestamp** | date-time | `{{ $now }}` |
| **Name** | `Faheem` | `{{ $('On form submission').item.json.Name }}` |
| **Email** | `faheem3@gmail.com` | `{{ $('On form submission').item.json.Email }}` |
| **Message** | the inquiry | `{{ $('On form submission').item.json.Message }}` |
| **Category** | `Pricing` | `{{ $('Classify Inquiry').item.json.text }}` |
| **AI Response** | draft reply | `{{ $json.text }}` (output of `Generate Reply`) |
| **Status** | `Pending Review` | fixed text typed in the field |

---

### Node 7 – `Human Review` (Gmail – Send and Wait for Response)

| | |
|---|---|
| **Node type** | Gmail → operation **Send and Wait for Response** (shown on the canvas as `sendAndWait: message`) |
| **Role** | Emails the reviewer and **pauses the whole workflow** until the reviewer clicks a button. |
| **Screenshots** | [`04`](screenshots/04-workflow-waiting-for-human-review.png), [`05`](screenshots/05-human-review-email.png), [`06`](screenshots/06-review-response-confirmation.png) |

**Why this node:** This is the **human-in-the-loop** step required by the task: *"Add a step for human review before any response is sent externally."* Because the node waits, the AI draft physically cannot continue to the customer until a human decides.

**Configuration / fields explained:**

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Credential** | Gmail OAuth2 account | Lets n8n send email from the reviewer's Gmail |
| **Resource / Operation** | Message → **Send and Wait for Response** | Sends an email and waits for a reply link click |
| **To** | Reviewer's email address | The person who approves drafts (the company's staff member) |
| **Subject** | e.g. *Review needed: new customer inquiry* | Email subject (set by the author) |
| **Message (email body)** | See below | Shows all details the reviewer needs |
| **Response Type** | **Approval** | Gives the reviewer buttons instead of a form |
| **Type of Approval** | **Approve and Disapprove** | Two buttons |
| **Approve button label** | `Approve and Send` | Text on the red button |
| **Disapprove button label** | `Reject` | Text on the white button |

**Email body (as seen in screenshot 05):**

```text
New customer inquiry needs your review.

Name: {{ $('On form submission').item.json.Name }}
Email: {{ $('On form submission').item.json.Email }}
Category: {{ $('Classify Inquiry').item.json.text }}

Customer message:
{{ $('On form submission').item.json.Message }}

AI draft reply:
{{ $('Generate Reply').item.json.text }}
```

**What happens when the reviewer clicks:**
1. The reviewer opens the email and presses **Approve and Send** or **Reject**.
2. n8n shows the page **"Got it, thanks – This page can be closed now"** (screenshot 06).
3. The workflow **resumes** and passes the decision to the `If` node.

**Output (typical):** `{ "data": { "approved": true } }` for Approve, `{ "data": { "approved": false } }` for Reject.

While waiting, the node is highlighted and the Execute button shows a spinner (screenshot 04). No timeout means the run simply stays "waiting" until a response arrives.

---

### Node 8 – `If` (decision node)

| | |
|---|---|
| **Node type** | If |
| **Role** | Checks the reviewer's decision and routes the workflow to one of two paths. |
| **Screenshot** | [`08-workflow-full-execution.png`](screenshots/08-workflow-full-execution.png) |

**Why this node:** Approve and Reject must lead to different actions. The If node is the standard n8n tool for a yes/no split.

| Setting | Value | Explanation |
|---------|-------|-------------|
| **Condition** | `{{ $json.data.approved }}` **is true** (Boolean) | Reads the decision coming from `Human Review` |
| **Output `true`** | Reviewer clicked **Approve and Send** | This is where the "send reply to customer" step belongs |
| **Output `false`** | Reviewer clicked **Reject** | The draft is discarded or marked as rejected |

In the final screenshot (08), the item left through the **`false`** output (the line labelled *1 item* is on the false side), meaning that test run ended on the reject path.

> The `true` and `false` outputs currently end with the **+** placeholder, i.e. the next action (send email / update status) is not attached yet. See [Section 14](#14--possible-future-improvements).

---

## 7. 🔄 How Data Flows Between Nodes

Each node receives **items** (JSON) from the previous node, processes them, and passes new items on. The label **"1 item"** on each connection shows one inquiry travelling through.

### Example journey: Faheem's inquiry

**① Customer → `On form submission`**

```json
{
  "Name": "Faheem",
  "Email": "faheem3@gmail.com",
  "Message": "Can you send me a quote for 20 employees? We want to start next month.",
  "submittedAt": "2026-12-05T06:3x:xx",
  "formMode": "test"
}
```

**② → `Classify Inquiry`**
The prompt reads only `Message` using `{{ $('On form submission').item.json.Message }}`. Gemini answers → `{ "text": "Pricing" }`

**③ → `Generate Reply`**
Receives `{ "text": "Pricing" }`. The prompt also reads Name and Message from the form node through `$('On form submission')`. Gemini answers → `{ "text": "<AI draft reply>" }`

**④ → `Append row in sheet`**
Receives only the AI draft (`$json.text`). It **gathers the rest from earlier nodes**:

| Needed value | Taken from |
|--------------|-----------|
| AI Response | direct input (`$json.text`) |
| Category | `$('Classify Inquiry')` |
| Name, Email, Message | `$('On form submission')` |
| Timestamp, Inquiry ID | current time / execution ID |
| Status | fixed text `Pending Review` |

One new row is added and passed on.

**⑤ → `Human Review` (Gmail)**
Builds the approval email from values of four earlier nodes (form, classifier, reply generator) and **pauses** until the reviewer responds.

**⑥ → `If`**
Receives `{ "data": { "approved": true/false } }` and sends the item out of the `true` or `false` output.

### Key concept – referencing earlier nodes

A node only *directly* receives the output of the node before it. To reach older data, use:

```text
$('Node Name').item.json.fieldName
```

So **node names must not be changed carelessly**. If a node is renamed, every expression that mentions it must be updated. n8n uses *paired items* to always match the correct customer's data, even with many submissions.

### AI model connections (dotted lines)

The two Gemini nodes plug into the **Model** socket of the chains. Each time a chain runs, its prompt goes to Gemini through that connection and the answer comes back. In screenshots 04 and 08, the green ticks on both Gemini nodes show that both were used.

---

## 8. 📊 Google Sheet Structure

**Tab:** `Sheet1`

| Column | Header | Content |
|--------|--------|---------|
| A | `Inquiry ID` | Unique number of the inquiry (execution ID) |
| B | `Timestamp` | When it was processed |
| C | `Name` | Customer's name |
| D | `Email` | Customer's email |
| E | `Message` | Original inquiry |
| F | `Category` | `Pricing` / `Services` / `Support` / `General` |
| G | `AI Response` | The AI draft reply |
| H | `Status` | `Pending Review` (initial status) |

> ⚠️ Row 1 headers must match the n8n column names **exactly** (no extra spaces or different spelling).
> Rows 7 and 8 in the screenshot (Khalil U Rehman, Ali Khan) are older **Week 1** test rows (they have no Inquiry ID or Status). Rows 9–13 are the Week 2 tests.

Result screenshot: [`07-google-sheet-results.png`](screenshots/07-google-sheet-results.png)

---

## 9. 🧪 Sample Inputs and Outputs (5 Inquiries)

Five fictional customers were submitted. The sheet screenshot shows the following (long texts are cut off in the screenshot):

| # | Inquiry ID | Name | Email | Message (start) | Category | Status |
|---|-----------|------|-------|-----------------|----------|--------|
| 1 | 39 | Haseeb | haseeb@gmail.com | "How much does …" | **Pricing** | Pending Review |
| 2 | 43 | Noor | noor22@gmail.com | "What services d…" | **Services** | Pending Review |
| 3 | 45 | Fareeha | fareeha1@gmail.com | "I was charged tw…" | **Support** | Pending Review |
| 4 | 46 | Muhammad Mus… | (fictional) | "Just wanted to s…" | **General** | Pending Review |
| 5 | 47 | Faheem | faheem3@gmail.com | "Can you send me a quote for 20 employees? We want to start next month." | **Pricing** | Pending Review |

**Result of categorization:** ✅ All 5 inquiries were assigned to the correct and expected category, and **all four categories** (Pricing, Services, Support, General) are covered.

**Human review test (Faheem):** the reviewer received the email shown in [`05-human-review-email.png`](screenshots/05-human-review-email.png) containing name, email, category (**Pricing**), the customer message, the AI draft and the **Reject / Approve and Send** buttons. After clicking, the confirmation page ([`06`](screenshots/06-review-response-confirmation.png)) appeared and the workflow continued to the `If` node ([`08`](screenshots/08-workflow-full-execution.png)).

> 📝 The AI draft text in this test run needs improvement. See the next section.

---

## 10. 🖼️ Screenshots Walkthrough

### Step 1 – Task brief
Task 26 (Intermediate): improve the existing system, categorize five inquiries, generate AI responses, connect with n8n, test, and **add human review before sending**.

![Task brief](screenshots/01-task-brief.png)

### Step 2 – Contact form filled in
Fictional customer *Faheem* asks for a quote for 20 employees.

![Contact form](screenshots/02-contact-form-filled.png)

### Step 3 – Form submitted
Confirmation message to the customer. The orange banner shows the **test** version of the form.

![Form submitted](screenshots/03-form-submitted.png)

### Step 4 – Workflow paused at Human Review
All nodes before `Human Review` show green ticks (each connection says *1 item*). `Human Review` is highlighted and the run is **still executing (spinner)** because it is **waiting for the reviewer's decision**. The `If` node has not run yet.

![Workflow waiting](screenshots/04-workflow-waiting-for-human-review.png)

### Step 5 – Approval email in Gmail
The reviewer sees the customer's name, email, category, message, the AI draft reply and two buttons: **Reject** and **Approve and Send**.

![Human review email](screenshots/05-human-review-email.png)

### Step 6 – Decision recorded
After the reviewer clicks a button, n8n confirms with *"Got it, thanks – This page can be closed now"*.

![Confirmation](screenshots/06-review-response-confirmation.png)

### Step 7 – Google Sheet with all inquiries
Shows Inquiry ID, Timestamp, Name, Email, Message, Category, AI Response and Status for each inquiry.

![Google Sheet](screenshots/07-google-sheet-results.png)

### Final – Full workflow execution
All six main nodes and both Gemini models have green ticks. The item left the `If` node through the **false** output.

![Full execution](screenshots/08-workflow-full-execution.png)

---

## 11. 🛠️ Setup Guide (A to Z)

### Prerequisites
- n8n account (Cloud or self-hosted)
- Google account (Sheets + Gmail)
- Google Gemini API key from [Google AI Studio](https://aistudio.google.com/)

### Step 1 – Prepare the Google Sheet
Create a spreadsheet and in **Row 1 of `Sheet1`** type exactly:
`Inquiry ID`, `Timestamp`, `Name`, `Email`, `Message`, `Category`, `AI Response`, `Status`

### Step 2 – Create credentials in n8n
1. **Google Gemini (PaLM) API** → paste the API key.
2. **Google Sheets account** → *Sign in with Google* (OAuth2).
3. **Gmail account** → *Sign in with Google* (OAuth2).

### Step 3 – Build the workflow
1. Create a workflow named **Customer Inquiry Automation**.
2. **On form submission**: title `Contact Us`, add required fields `Name` (Text), `Email` (Email), `Message` (Textarea), set the completion message.
3. **Classify Inquiry** (Basic LLM Chain): paste the prompt from [Node 2](#node-2--classify-inquiry-basic-llm-chain) and attach **Google Gemini Chat Model**.
4. **Generate Reply** (Basic LLM Chain): paste the prompt from [Node 4](#node-4--generate-reply-basic-llm-chain) and attach **Google Gemini Chat Model1**.
5. **Append row in sheet** (Google Sheets): *Append Row*, choose your document and sheet, *Map Each Column Manually*, fill the 8 columns (Status = `Pending Review`).
6. **Human Review** (Gmail → *Send and Wait for Response*): set *To* = reviewer's email, write the email body, Response Type = **Approval**, approve label `Approve and Send`, disapprove label `Reject`.
7. **If**: condition `{{ $json.data.approved }}` → *is true*.

### Step 4 – Test
1. Click **Execute workflow**, open the **test form URL**, submit an inquiry.
2. Open the review email in Gmail and click **Approve and Send** or **Reject**.
3. Check the sheet row and the `If` output.

### Step 5 – Import the JSON (optional)
If `workflow/customer-inquiry-automation-week2.json` is in this repo: n8n → **Workflows** → **⋯** → **Import from file**, then reconnect **your own** Gemini, Google Sheets and Gmail credentials (credentials are not included in exports) and choose your own sheet.

---

## 12. 🐞 Known Issues & Recommended Fixes

Being transparent about test results:

**1. Some AI drafts did not use the customer's data.**
In the Week 2 rows (IDs 39–47) the `AI Response` column and the review email contain messages like *"Please provide me with the customer's name, the category of their inquiry … and their specific query"* or *"I understand the rules. Please provide…"* instead of a real reply (see screenshots 05 and 07). The model received the **rules** but not the **customer details**, so it asked for them.

*Likely cause:* in the `Generate Reply` node the customer values were not inserted into the prompt (expressions missing, empty, or placed where the model does not receive them).

*Fix:* put the rules **and** the customer values together in the **Prompt (User Message)** field using expressions (see the recommended prompt in [Node 4](#node-4--generate-reply-basic-llm-chain)). Use the *Execute step* button on `Generate Reply` and confirm the output is a real reply addressed to the customer before running the whole workflow again.

**2. The `If` branches are not connected to a final action.**
Both `true` and `false` outputs end with the **+** placeholder. The review step works (the workflow waits and records the decision), but the **actual sending** of the approved reply and the status update are not added yet.

*Fix:* connect a **Gmail → Send a message** node on the `true` branch (To = `{{ $('On form submission').item.json.Email }}`, body = the AI draft), and a **Google Sheets → Update row** node on both branches to change Status to `Approved – Sent` or `Rejected`.

**3. Week 1 rows remain in the sheet** (rows 7–8). They are older test rows and can be deleted for a cleaner submission.

---

## 13. 🩺 Troubleshooting & Lessons Learned

| Problem | Cause | Solution |
|---------|-------|----------|
| AI asks for the customer's name/message | Customer data missing from the prompt | Insert values with `{{ ... }}` expressions in the prompt |
| Workflow looks "stuck" at Human Review | It is waiting for the reviewer (this is intended) | Click Approve or Reject in the email |
| Form URL not responding | Test URL works only while *Execute workflow* is active | Execute the workflow first, or publish it and use the production URL |
| Wrong column in Sheets | Header text differs from mapping | Make headers identical (no extra spaces) |
| Expression returns `undefined` | A node was renamed | Update the node name in `$('...')` |
| Gmail auth error | OAuth token expired | Reconnect the Gmail credential |
| Gemini 429 / quota error | Free-tier limit | Wait a minute or use a lighter model |

**Lessons learned**
- **Human-in-the-loop** is essential when AI output goes to real customers.
- The *Send and Wait* feature makes approval easy without building any web app.
- Prompts must contain **both** rules and data; a rules-only prompt makes the AI ask questions instead of answering.
- Test each node with *Execute step* before running the whole flow.

---

## 14. 🚀 Possible Future Improvements

- Attach a **Send a message** (Gmail) node to the `true` branch so approved replies go to the customer automatically.
- Add **Update row** nodes to change the sheet **Status** to *Approved* / *Rejected* using the Inquiry ID.
- Let the reviewer **edit** the draft (Response Type: *Free text* / custom form) before sending.
- Add a **timeout** to Human Review so unanswered drafts are escalated.
- Add **Slack/Telegram** notifications for urgent Support inquiries.
- Add sentiment/priority columns and a Looker Studio dashboard.

---

## 15. 📁 Repository Structure

```
n8n-week2-task/
├── README.md
├── workflow/
│   └── customer-inquiry-automation-week2.json    ← export from n8n (add here)
└── screenshots/
    ├── 01-task-brief.png
    ├── 02-contact-form-filled.png
    ├── 03-form-submitted.png
    ├── 04-workflow-waiting-for-human-review.png
    ├── 05-human-review-email.png
    ├── 06-review-response-confirmation.png
    ├── 07-google-sheet-results.png
    └── 08-workflow-full-execution.png
```

> 🔒 No API keys or tokens are stored in this repository. n8n exports do not include credentials.

---

## 16. 👤 Author

**Name:** _Your Name Here_
**Role:** Intern, CODIORA HOUSE (PRIVATE) LIMITED
**Task:** Task 26 (Intermediate) – Customer Inquiry Workflow with Human Review (Week 2)

*CODIORA HOUSE | Our Code Builds Your Vision*
