# AI-Powered Email Support Automation (n8n)

An n8n workflow that monitors a Gmail inbox, classifies incoming emails with OpenAI, retrieves relevant customer-support information from a Pinecone vector database, and sends a reply through Gmail.

> **Important:** This workflow sends email replies automatically. It does not pause for human approval. Set it up with a test mailbox and test policy data before connecting a production inbox.

## What it does

1. **Checks Gmail:** The Gmail Trigger polls the connected inbox every minute.
2. **Keeps the useful fields:** The `set_fields` node keeps the email thread ID, message text, and sender address.
3. **Classifies the message:** GPT-4o-mini returns a `business_related` Boolean for the incoming email.
4. **Routes the message:** The Switch node sends messages marked `true` to the support agent. The `false` output has no connected node, so unrelated messages are currently ignored.
5. **Looks up company policy:** The AI support agent uses the `search_policy` Pinecone vector-store tool to retrieve relevant policy information. OpenAI embeddings are connected to the vector store.
6. **Writes and sends a reply:** The agent is instructed to answer the customer and call the Gmail send tool. Replies are sent as plain text.

## Workflow diagram

```mermaid
flowchart TD
    A[Gmail Trigger\nPoll every minute] --> B[set_fields\nExtract sender and message]
    B --> C[GPT-4o-mini\nClassify email]
    C --> D{Business-related?}
    D -- Yes --> E[AI Support Agent]
    D -- No --> F[Ignored\nNo next node connected]
    E <--> G[OpenAI Chat Model]
    E <--> H[Pinecone Policy Search]
    H <--> I[OpenAI Embeddings]
    E <--> J[Gmail Send Tool]
```

## Main components

| Component | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Gmail Trigger | Checks for incoming email every minute |
| OpenAI GPT-4o-mini | Classifies emails and powers the support agent |
| Pinecone | Stores and searches company-policy text as vectors |
| OpenAI embeddings | Converts policy text and search queries into vectors |
| Gmail send tool | Sends the generated customer reply |

## Example use cases

The classifier prompt is written for an electronics e-commerce support inbox. It treats topics such as order tracking, delivery, product questions, returns, refunds, exchanges, cancellations, complaints, warranties, payments, and customer support as business-related.

The support-agent prompt is written for **Guha Electronics**. It tells the agent to consult the policy search tool first, answer each customer question using the retrieved policy, and send a plain-text reply signed by the Guha Electronics Support Team.

To reuse this workflow for another business, update the company name, support rules, classification prompt, and email sign-off before activating it.

## Repository contents

```text
.
├── README.md
├── SETUP.md
├── .gitignore
└── workflows/
    └── Auto_email_public.json
```

- `workflows/Auto_email_public.json` is the workflow export with account-specific credential references and instance metadata removed. You must connect your own credentials after importing it.
- `SETUP.md` contains the import, credential, Pinecone, policy-data, and testing instructions.

## Requirements before it can run

- An n8n instance with the Gmail, OpenAI/LangChain, and Pinecone nodes used by this workflow.
- A Gmail account connected through n8n OAuth2.
- OpenAI access (or a supported n8n AI Gateway setup) for the chat and embedding nodes.
- A Pinecone account and an index named `policy-classic`, using the `policy` namespace.
- Your own company-policy content loaded into that Pinecone index with an embedding model compatible with the workflow's embeddings node.

**The policy document and the process that loads it into Pinecone are not included in this workflow export.** Creating and populating the policy knowledge base is a separate prerequisite. See [SETUP.md](./SETUP.md).

## Current behavior and limitations

- The exported workflow is **inactive** by default. You must test it and activate it yourself.
- Business-related emails are sent to the AI agent and can receive an automatic reply.
- Non-business emails are not forwarded, labelled, archived, or otherwise handled; the Switch node's `false` route is not connected.
- There is no human approval step before sending.
- The workflow relies on the contents of the Pinecone policy index. Empty, stale, or incorrectly embedded policy data can lead to poor answers.
- The exported JSON does not contain Gmail, OpenAI, or Pinecone secrets. Each user must configure their own credentials.

## Security and responsible use

- Never commit API keys, OAuth tokens, passwords, `.env` files, customer emails, or private policy documents unless you have permission to publish them.
- Use a test Gmail account first. The Gmail tool sends messages to the sender address extracted from the incoming email.
- Review the prompts and policy content before using the workflow with real customers.
- Consider adding a human-review/approval step, rate limits, and monitoring before production use.
- Keep the workflow export sanitized. Do not publish screenshots containing email addresses, customer data, credential names, or API keys.

## Screenshots / demo

Add a screenshot of the n8n canvas to `screenshots/workflow-overview.png` and link it here when you are ready to showcase the automation. A short screen recording using dummy emails can also help recruiters understand the workflow. Do not include real customer information or credentials.

## Setup

Follow **[SETUP.md](./SETUP.md)** to import the workflow, connect your services, load your policy data into Pinecone, and test it safely.
