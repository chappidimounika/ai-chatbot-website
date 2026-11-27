---
name: ai-chatbot-website
description: Adds a responsive AI chatbot to a website using a single-file HTML, CSS and JavaScript chat interface connected to an n8n webhook workflow that calls OpenRouter LLMs. Use when the user wants to add an AI chat assistant (education, career guidance, learning helper or general Q&A) to their site.
---

# AI Chatbot Website

## When to use
The user wants a chatbot or chat widget on their website, powered by n8n and OpenRouter.

## Inputs to ask for
- Where the website files are (folder or framework)
- Chatbot name and primary color
- Use case: educational assistant, career guidance, AI learning assistant or general-purpose

## Steps
1. Copy `templates/index.html` into the user's project. If they already have a page, merge the chat markup, styles and script into it.
2. Tell the user to import `n8n/chatbot-workflow.json` into their n8n, add their own OpenRouter API credential, pick a model, and activate the workflow.
3. Ask the user for their n8n production webhook URL and replace `YOUR_N8N_WEBHOOK_URL` in the script. Never put API keys in frontend code.
4. Update the system prompt in the n8n workflow to match the chosen use case.
5. Test: send a message, confirm the typing animation shows, a reply appears, the send button is disabled on empty input, and Enter sends the message.

## Output
A working chat interface on the user's website connected to their own n8n + OpenRouter backend.
