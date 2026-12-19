# Setup Guide

This guide explains how to import and configure the **AI-Powered Email Support Automation** in your own n8n account.

> **Read before starting:** This workflow can send emails automatically. First configure a test Gmail account, use test policy data, and verify the results before activating it on a real support inbox.

## 1. Prerequisites

You will need:

- An n8n Cloud account or a self-hosted n8n instance.
- A Gmail account that you can authorize in n8n.
- OpenAI access, or a supported n8n AI Gateway configuration, for the chat and embedding nodes.
- A Pinecone account.
- Company-policy content (for example, a `policy.txt` file) that you are allowed to use.

The imported workflow uses these Pinecone settings:

- **Index:** `policy-classic`
- **Namespace:** `policy`

You can change these values in the `search_policy` node, but make sure they match the index and namespace where you load your policy data.

## 2. Download the workflow file

Download `workflows/Auto_email_public.json` from this repository. This is the sanitized workflow export. It keeps the workflow logic but removes account-specific credential references and instance metadata.

## 3. Import it into n8n

1. Open your n8n instance.
2. Open the Workflows area.
3. Choose the option to import a workflow from a file (the menu wording may vary by n8n version).
4. Select `Auto_email_public.json`.
5. Open the imported workflow and review the canvas. It should contain the Gmail Trigger, `set_fields`, `classifier`, Switch, `writer`, OpenAI Chat Model, `search_policy`, Policy Embeddings (search), and Send a message in Gmail nodes.
6. Keep the workflow **inactive** while configuring and testing it.

## 4. Connect Gmail

Create or select a Gmail OAuth2 credential in n8n, then assign it to both Gmail nodes:

- **Gmail Trigger** — reads/polls incoming messages.
- **Send a message in Gmail** — sends the support reply.

Follow the OAuth connection steps shown by n8n and grant the access requested by the Gmail nodes. Confirm that both nodes use the intended test mailbox. Do not paste Gmail passwords or OAuth tokens into node fields or into this repository.

## 5. Connect OpenAI

Create or select an OpenAI credential (or configure the supported AI Gateway option available in your n8n account). Assign the appropriate credential to:

- `classifier`
- `OpenAI Chat Model`
- `Policy Embeddings (search)`

The classifier and chat-model nodes are configured to use **GPT-4o-mini**. The exported embeddings node does not explicitly name an embedding model in its parameters, so open that node and confirm which model your n8n version selects. Use the same embedding model when creating vectors for your Pinecone policy index.

If your original n8n instance used AI Gateway-managed credentials, those credentials are not carried over in this public export. Configure your own supported OpenAI/API access.

## 6. Create and connect Pinecone

1. Sign in to Pinecone and create an index named `policy-classic`, or choose another index and update the `search_policy` node to match it.
2. Set the vector dimension to match the embedding model configured in `Policy Embeddings (search)`. Do not guess the dimension: check the selected model's requirements.
3. Create/use the namespace `policy` (or update the node to use your chosen namespace).
4. In n8n, create a Pinecone API credential and assign it to the `search_policy` node.
5. Save the node and confirm that it points to the intended index and namespace.

## 7. Load your policy content into Pinecone

**This is a separate setup task: the provided JSON contains a Pinecone retrieval tool, but it does not contain a policy-file loader or a Pinecone ingestion/upsert workflow.** The export also does not include `policy.txt` or any company policy document.

Before testing customer questions, load your policy text into the same Pinecone index and namespace that `search_policy` uses. A typical ingestion process is:

1. Prepare an accurate policy document covering the topics your support agent should answer (for example, shipping, returns, refunds, exchanges, cancellations, warranties, and support escalation).
2. In a separate n8n ingestion workflow or another approved process, read the document and split it into useful text chunks.
3. Generate embeddings for those chunks using the same embedding model configured for this workflow.
4. Upsert the vectors and their text/metadata into the `policy-classic` index and `policy` namespace.
5. Run a test query and confirm that Pinecone retrieves the correct policy passages.

Do not assume the support workflow will create or upload the policy data for you; it only searches data that is already present.

## 8. Review the prompts for your business

The current prompts are written for **Guha Electronics**, an electronics e-commerce business. Before using this for another organization, review:

- The `classifier` prompt: update the business type and the topics that count as business-related.
- The `writer` system message: update the company name, policy instructions, escalation wording, and exact email sign-off.
- The `search_policy` tool description: make sure it describes the policy knowledge base you actually loaded.

The writer prompt tells the agent to search company policy first and then send the reply using the Gmail tool. It also instructs the agent to send a reply even when the policy does not cover an issue, explaining that a specialist will review it. Verify this behavior with test cases before enabling the workflow.

## 9. Test safely

Use a test inbox and send messages from another test email account. The Gmail Trigger is configured to poll every minute.

Test at least these cases:

1. **Business-related email:** Send a test question about an order, delivery, return, refund, warranty, or product. Confirm that the classifier marks it as business-related, the agent retrieves relevant policy information, and the Gmail send tool sends the expected reply.
2. **Unrelated email:** Send a clearly personal or unrelated message. Confirm that it is classified as not business-related. In the current workflow, this route has no connected action, so it should stop without a support reply.
3. **Policy not found:** Ask a question that is not covered by your test policy. Check that the response follows the escalation instruction in the writer prompt.
4. **Incorrect or incomplete sender/content:** Check how the workflow behaves when the sender address or message text is missing or unusual.

Inspect the execution details in n8n after each test. Do not use real customer messages during initial testing.

## 10. Activate the workflow

Only after credentials, Pinecone policy data, prompts, and test cases are verified:

1. Save the workflow.
2. Turn the workflow on using the activation control in n8n.
3. Monitor executions and sent replies regularly.

The export is inactive by default, so importing it does not start monitoring your inbox automatically.

## Credential mapping reference

| Node | Credential needed |
|---|---|
| Gmail Trigger | Gmail OAuth2 |
| Send a message in Gmail | Gmail OAuth2 |
| classifier | OpenAI / supported AI Gateway |
| OpenAI Chat Model | OpenAI / supported AI Gateway |
| Policy Embeddings (search) | OpenAI / supported AI Gateway |
| search_policy | Pinecone API |

## Troubleshooting

### The Gmail Trigger does not start an execution

- Confirm the workflow is active.
- Confirm the Gmail OAuth2 credential is connected to the correct mailbox.
- Send a new test email and check the next polling cycle.
- Review the node's execution details for permission or connection errors.

### The classifier or writer reports an authentication error

- Check the OpenAI credential assigned to the failing node.
- Ensure the credential is valid and has access to the selected model.
- Replace any AI Gateway-specific setup from the original instance with your own supported connection.

### The policy search returns no useful results

- Confirm the Pinecone credential, index name, and namespace.
- Confirm the namespace contains vectors and text metadata that the retrieval node can return.
- Confirm the ingestion process used the same embedding model and compatible vector dimension.
- Check that your policy document actually covers the customer's question.

### A non-business email receives no reply

That is the current design: the Switch node's `false` output is not connected. Add a separate action if you want to label, archive, or route unrelated messages.

### A reply is sent with incorrect policy information

Deactivate the workflow while investigating. Check the policy source, retrieved passages, embeddings, and writer prompt. Do not rely on the model to invent missing company rules.

## Safety checklist before production

- [ ] Both Gmail nodes use the intended mailbox.
- [ ] OpenAI credentials are configured on all required nodes.
- [ ] Pinecone index and namespace are correct and populated.
- [ ] Policy information is accurate, current, and approved for use.
- [ ] Company name, support instructions, and sign-off are correct.
- [ ] Business and non-business test cases pass.
- [ ] Automatic sending is approved by the mailbox owner/business.
- [ ] Monitoring and a plan to disable the workflow are in place.
