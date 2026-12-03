---
slug: "atlassian-document-format-jira-ai-templates"
locale: "en"
title: "What Is ADF? How to Create AI-Assisted Jira Tickets in Your Company’s Format"
description: "A practical guide to Atlassian Document Format, with a reusable prompt and a working example based on a team template for Jira Cloud."
date: "2026-12-03T11:51:08.430Z"
draft: false
type: "Blog"
cluster: "portfolio-projects-case-studies"
tags: ["Jira","Atlassian Document Format","AI"]
audio: ""
sourceImage: ""
imageAlt: "A blue stencil with JSON braces sits between a blank paper form and a completed ticket with matching sections."
image: "/images/blog/atlassian-document-format-jira-ai-templates-1400.webp"
canonical: ""
featured: false
downloadUrl: ""
downloadText: ""
---

<p>Two tickets can ask for exactly the same thing and still make you read them in different ways. One puts context at the top, lists the acceptance criteria, and saves open questions for the end. The other buries a pending decision in the middle of a paragraph. When I ask AI to draft the description, I want those reading conventions to survive as the content changes.</p>

<p>To do that, I give it a company template in <strong>Atlassian Document Format (ADF)</strong> and mark the parts it can fill in. That gives me a concrete reference to review the result against.</p>

<h2>What ADF is in Jira Cloud</h2>

<p>ADF is the JSON representation Jira Cloud uses for rich content such as an issue description. A document starts with a <code>doc</code> node, declares <code>version: 1</code>, and holds its blocks in an ordered <code>content</code> array. Each block has a <code>type</code>. Some have <code>attrs</code>, such as <code>panelType</code> on a panel. A text node can carry <code>marks</code>, such as <code>strong</code> for bold text. <a href="https://developer.atlassian.com/cloud/jira/platform/apis/document/structure/">ADF document structure</a> · <a href="https://developer.atlassian.com/cloud/jira/platform/rest/v3/intro/#version">ADF fields in Jira REST API v3</a>.</p>

<p>In practice, the JSON lets you see whether a draft kept the info panel or replaced it with a paragraph. You select the project, issue type, and summary separately when you create the ticket.</p>

<h2>Prepare a template for the issue type</h2>

<p>Pick a reference description for a story, a bug, or whichever type of issue you’re creating. You can fetch an issue you’re allowed to read using <code>GET /rest/api/3/issue/{issueIdOrKey}?fields=description</code> and save the <code>fields.description</code> object. Replace the real content with placeholders. If the template will be shared, check it for links, mentions, and attachments as well. <a href="https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issues/#api-rest-api-3-issue-issueidorkey-get">Get issue in Jira REST API v3</a>.</p>

<p>In this fictional template, the team asks for three things: context in an info panel, testable criteria in a list, and an open question at the end. The labels and their order are part of the template. Each placeholder has its own text node.</p>

<pre data-language="json"><code>{
  "type": "doc",
  "version": 1,
  "content": [
    {
      "type": "panel",
      "attrs": { "panelType": "info" },
      "content": [{
        "type": "paragraph",
        "content": [
          {"type":"text","text":"Context: ","marks":[{"type":"strong"}]},
          {"type":"text","text":"[CONTEXT]"}
        ]
      }]
    },
    { "type": "paragraph", "content": [{"type":"text","text":"Acceptance criteria","marks":[{"type":"strong"}]}] },
    {
      "type": "bulletList",
      "content": [
        {
          "type": "listItem",
          "content": [{
            "type": "paragraph",
            "content": [{"type":"text","text":"[CRITERION_1]"}]
          }]
        },
        {
          "type": "listItem",
          "content": [{
            "type": "paragraph",
            "content": [{"type":"text","text":"[CRITERION_2]"}]
          }]
        }
      ]
    },
    {
      "type": "paragraph",
      "content": [
        {"type":"text","text":"Open question: ","marks":[{"type":"strong"}]},
        {"type":"text","text":"[QUESTION]"}
      ]
    }
  ]
}</code></pre>

<h2>Give the AI the template and the requirement</h2>

<p>Say the team wants to add a CSV export to an activity history. The file should include every record matching the active filters, including records on other pages. If there are no results, a message should appear and the download should not start. The requirement leaves the date time zone open.</p>

<pre data-language="text"><code>Write a Jira Cloud issue description in English using the approved ADF
template and the requirement at the end.

Replace only [CONTEXT], [CRITERION_1], [CRITERION_2], and [QUESTION].
Keep the panel, labels, bold text, list, and their order.
Write two criteria with observable results.
If a relevant decision is missing, put it in [QUESTION] as a question.
If no decision is missing, write “No open questions.”
Use only facts from the requirement. Return only the JSON object.

ADF template
[Paste the reference document here]

Requirement
An administrator can export the activity history as a CSV for review
outside Jira. The CSV includes all rows matching the active filters,
including rows on other pages. If there are no results, show a message
and do not start a download. The time zone for exported dates is undecided.</code></pre>

<p>Here’s an example that follows the template. The time zone is still visible as a question for the team to resolve.</p>

<pre data-language="json"><code>{
  "type": "doc",
  "version": 1,
  "content": [
    {
      "type": "panel",
      "attrs": { "panelType": "info" },
      "content": [{
        "type": "paragraph",
        "content": [
          {"type":"text","text":"Context: ","marks":[{"type":"strong"}]},
          {"type":"text","text":"An administrator needs to export the activity history for review outside Jira."}
        ]
      }]
    },
    { "type": "paragraph", "content": [{"type":"text","text":"Acceptance criteria","marks":[{"type":"strong"}]}] },
    {
      "type": "bulletList",
      "content": [
        {
          "type": "listItem",
          "content": [{
            "type": "paragraph",
            "content": [{"type":"text","text":"Selecting Export downloads a CSV with all rows matching the active filters, including rows on other pages."}]
          }]
        },
        {
          "type": "listItem",
          "content": [{
            "type": "paragraph",
            "content": [{"type":"text","text":"If no records match the filters, a message appears and the download does not start."}]
          }]
        }
      ]
    },
    {
      "type": "paragraph",
      "content": [
        {"type":"text","text":"Open question: ","marks":[{"type":"strong"}]},
        {"type":"text","text":"Which time zone should the exported dates use?"}
      ]
    }
  ]
}</code></pre>

<h2>Create the ticket and check the result</h2>

<ol>
  <li><strong>Check the structure.</strong> Verify that the result is an ADF document and compare it with the reference. Look for the same panel, labels, and list. In this example, only the four marked text values should change.</li>
  <li><strong>Check what the ticket asks for.</strong> The first criterion should cover rows beyond the visible page. The second should say what happens when there are no results. The time zone is still open.</li>
  <li><strong>Move it into Jira.</strong> Paste the JSON into Jira ADF Editor and check the preview. Click <strong>Copiar para Jira</strong> (Copy for Jira), open a new issue in the right project, and paste into <strong>Description</strong>. Fill in the remaining fields, save the issue in Jira, and reopen it to check the formatting. <a href="https://adf.josuesomarribas.com/">Jira ADF Editor</a>.</li>
</ol>

<p>If your team already creates issues through an authorized integration, you can send the ADF object in <code>fields.description</code> through <code>POST /rest/api/3/issue</code>. Include it as a JSON object in the request. The project and issue type determine which other fields you need to supply. The account needs <strong>Browse projects</strong> and <strong>Create issues</strong> permissions. <a href="https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issues/#api-rest-api-3-issue-post">Create issue in Jira REST API v3</a>.</p>

<h2>What to keep as a team</h2>

<p>I’d keep the reference ADF alongside the prompt and an approved example. The template can require the blocks people need to find in every review. Decisions specific to the work, like the time zone for an export, have a visible place to be discussed. When the team changes its format, it can update the reference once and rerun the same example before using it on new tickets.</p>
