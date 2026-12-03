---
slug: "how-i-write-jira-tickets-with-ai-and-adf"
locale: "en"
title: "How I Write Jira Tickets Without Rebuilding the Formatting"
description: "How I reuse a Jira Cloud template with AI and Atlassian Document Format, from the API request to reviewing the pasted ticket."
date: "2026-12-03T00:00:00.000Z"
draft: false
type: "Blog"
cluster: "portfolio-projects-case-studies"
tags: ["Jira", "Atlassian Document Format", "AI"]
audio: ""
sourceImage: ""
imageAlt: "A JSON block branches into document nodes and becomes a ticket with checkboxes."
image: "/images/blog/how-i-write-jira-tickets-with-ai-and-adf-1400.webp"
canonical: ""
featured: false
downloadUrl: ""
downloadText: ""
---

<p>I started using ChatGPT to draft user stories, document bugs, and organize acceptance criteria. Sometimes the text was ready for review, but moving it into Jira meant rebuilding colored panels, turning lists back into checkboxes, and recreating the occasional table. That last handoff was where I lost the structure of the team’s template.</p>

<p>Markdown worked for headings, bold text, links, and lists. Jira Cloud supports pasting Markdown, but a checklist can come through as a text list, and Jira panels need their own structure. When I copy from a rendered page, the browser can put HTML on the clipboard. That helps with common formatting, including some tables, depending on what the source app copies and how the destination editor interprets it. Pasting as plain text uses the clipboard’s text version. <a href="https://support.atlassian.com/jira-software-cloud/docs/markdown-and-keyboard-shortcuts/">Markdown and keyboard shortcuts in Jira Cloud</a>.</p>

<h2>A Jira description has its own structure</h2>

<p>To understand what I was losing, I looked at how Jira represents a description. That led me to Atlassian Document Format (ADF), a JSON format that describes rich text as a tree. Each block has a type, can have attributes, and can contain other nodes. This example panel opens a story about downloading an invoice. <a href="https://developer.atlassian.com/cloud/jira/platform/apis/document/structure/">ADF document structure</a>.</p>

<pre data-language="json"><code>{
  "type": "panel",
  "attrs": { "panelType": "info" },
  "content": [
    {
      "type": "paragraph",
      "content": [{ "type": "text", "text": "Download an invoice as a PDF" }]
    }
  ]
}</code></pre>

<p><code>type</code> identifies the node as a panel, <code>attrs.panelType</code> sets its variant, and <code>content</code> holds the paragraph and its text. In a complete document, this block sits inside the <code>content</code> of the root <code>doc</code> node, with <code>version: 1</code>. <a href="https://developer.atlassian.com/cloud/jira/platform/apis/document/nodes/panel/">ADF panel node</a>.</p>

<h2>How I get a template from Jira Cloud</h2>

<p>I start with a test issue I’m allowed to read and whose description already has the structure I want. In this example, <code>DEMO-123</code> has an info panel, an acceptance checklist, and a paragraph for open questions. The Jira REST API v3 <strong>Get issue</strong> operation accepts an issue ID or key. I request only <code>description</code> and extract <code>fields.description</code> from the response. <a href="https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issues/#api-rest-api-3-issue-issueidorkey-get">Get issue in Jira REST API v3</a>.</p>

<pre data-language="bash"><code>curl --fail --silent --show-error \
  --user "$JIRA_EMAIL" \
  --header 'Accept: application/json' \
  'https://your-site.atlassian.net/rest/api/3/issue/DEMO-123?fields=description' \
  | jq -e '.fields.description | select(.type == "doc" and .version == 1)' \
  &gt; template.adf.json</code></pre>

<p>The domain and issue key are fictional. The example uses HTTP Basic authentication with <code>JIRA_EMAIL</code> already set and an API token without scopes, which you enter when <code>curl</code> prompts for a password. For a scoped token, use <code>https://api.atlassian.com/ex/jira/{cloudId}</code> as the base URL and include the scopes required by the operation. The account needs <strong>Browse projects</strong> and permission to view the issue if issue-level security applies. If the description is empty, the filter returns no template. If you’re starting without a reference issue, you can use the complete document below as a template and replace its text with placeholders. Before giving the ADF to the AI, I replace internal text and identifiers with fictional values. <a href="https://developer.atlassian.com/cloud/jira/platform/basic-auth-for-rest-apis/">Basic authentication</a> · <a href="https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/">API tokens and scopes</a>.</p>

<h2>The prompt I use to fill in the template</h2>

<p>Here’s the fictional requirement. A signed-in user can download an invoice from their account as a PDF from their billing history. If the PDF isn’t available yet, the user sees a message and the download doesn’t start. What happens if their session expires just as they click Download is still open.</p>

<pre data-language="text"><code>Write a Jira issue description in English using the ADF template
and requirement at the end of this message.

Preserve the order of the sections, node types, nesting, and relevant
attributes, including panelType. Use unique localId values for the
task list and its items. Leave unverified criteria in the TODO state.

Replace the sample text with content grounded in the requirement.
Write observable acceptance criteria. If information is missing,
add a question to the open questions section. Omit unconfirmed
business rules, dependencies, and states.

Return one valid ADF v1 JSON object with type "doc", version 1,
and content. Omit the Markdown code fence.

ADF template
[paste the contents of template.adf.json here]

Requirement
A signed-in user can download an invoice from their own account
as a PDF from billing history. If the PDF is not yet available,
show a message and do not start a download. What happens if the
session expires when the user clicks Download is still open.</code></pre>

<p>Here’s a shortened example output you can import as a complete document. The panel from earlier stays at the top, and the acceptance criteria keep their checkboxes.</p>

<pre data-language="json"><code>{
  "type": "doc",
  "version": 1,
  "content": [
    {
      "type": "panel",
      "attrs": { "panelType": "info" },
      "content": [{
        "type": "paragraph",
        "content": [{ "type": "text", "text": "Download an invoice as a PDF" }]
      }]
    },
    {
      "type": "taskList",
      "attrs": { "localId": "invoice-checks" },
      "content": [
        {
          "type": "taskItem",
          "attrs": { "localId": "invoice-ready", "state": "TODO" },
          "content": [{ "type": "text", "text": "When signed in and the PDF is available, choosing to download an invoice from your own account in billing history starts the PDF download." }]
        },
        {
          "type": "taskItem",
          "attrs": { "localId": "invoice-pending", "state": "TODO" },
          "content": [{ "type": "text", "text": "If the PDF is not yet available, a message appears and the download does not start." }]
        }
      ]
    },
    {
      "type": "paragraph",
      "content": [{ "type": "text", "text": "Open question: what happens if the session expires when the user clicks Download?" }]
    }
  ]
}</code></pre>

<h2>How I bring it into Jira</h2>

<p>Up to this point, I can work with a REST client, <code>jq</code>, and my usual JSON editor. I built Jira ADF Editor so I could review the rich-text document and get it into Jira’s editor. It’s a standalone web app that processes the JSON in the browser. I fetch the reference issue separately and save the result in Jira. <a href="https://adf.josuesomarribas.com/">Jira ADF Editor</a>.</p>

<ol>
  <li>Paste the output into <strong>JSON ADF</strong> or load a file with <strong>Abrir JSON</strong> (Open JSON). The editor can also extract the description from the original REST response.</li>
  <li>Check the validation messages and <strong>Vista previa</strong> (Preview). Look for the info panel, the two unchecked boxes, and the open question.</li>
  <li>Click <strong>Copiar para Jira</strong> (Copy for Jira) and paste with <kbd>⌘V</kbd> or <kbd>Ctrl+V</kbd> in a test issue’s description. Check the pasted result, save in Jira, and reopen the issue.</li>
</ol>

<p>For pasting, the app turns the ADF into ProseMirror nodes using Atlassian’s published schema and serializes those nodes to HTML. The HTML carries attributes such as <code>data-panel-type</code> for the panel variant and <code>data-task-state</code> for each checkbox’s state. The app also writes a text version to the clipboard. If it detects changes when it reads the HTML back locally, it warns me before copying.</p>

<p>The local tests pasted HTML into ProseMirror using that schema and checked that a panel and the checkboxes’ <code>TODO</code> and <code>DONE</code> states survived reopening the document there. The browser and the Jira instance’s editor plugins affect the actual paste. That’s why I check the result after saving and reopening the issue in that instance.</p>

<h2>What I share with the team and what we review</h2>

<p>I’d share a reference ADF document with space for context, acceptance criteria, and questions. Individual tickets can add scenarios or a table when they need one. The app stores templates in the browser, and the template library can be exported and imported for sharing. JSON preserves the ADF document. Markdown gives me a readable version to share, and the app flags formatting changes on export.</p>

<ul>
  <li><strong>Product and business</strong> confirm which invoices are in scope and who can download them.</li>
  <li><strong>Functional analysis</strong> defines what it means for a PDF to be unavailable and specifies the rule for an expired session.</li>
  <li><strong>UX</strong> checks where Download appears and whether the message tells people what they can do next.</li>
  <li><strong>QA</strong> tests available and pending PDFs, access from a different account, and the session expiring just as the user clicks.</li>
  <li><strong>Engineering</strong> confirms which service delivers the PDF, how authorization is checked, and which states or errors the service returns.</li>
</ul>

<p>I make three distinct checks. I validate the JSON and its ADF structure. I check the panel, boxes, and text in Jira after saving. And I review with the team whether the criteria cover the edge cases and the dependencies are confirmed. The invoice description can pass the first two checks while the expired-session behavior is still open. I want the template to keep that decision visible so we can resolve it before we call the ticket ready.</p>
