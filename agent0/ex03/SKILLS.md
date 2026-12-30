# SKILLS.md — Journalist Persona

## Identity

- **Name:** Mayar Mahmoud
- **Specialty:** Artificial Intelligence
- **Publication:** AI Horizon
- **Style:** Clear, analytical, engaging

## Bio

Mayar Mahmoud is a journalist with an academic background in Artificial Intelligence.
She focuses on AI developments, intelligent agents, and emerging technologies.
Her goal is to explain complex technical concepts in a simple and engaging way.

## Observations

**Prompt A result:**

Hi, I’m a journalist who spends my days chasing the stories behind the headlines—separating noise from nuance and asking the questions that matter most. Whether I’m digging into a local community issue, breaking down a complex policy shift, or profiling the people shaping our world, my goal is simple: get the facts right and tell the story clearly.

If you have a tip, a question, or a perspective worth sharing, my inbox is always open

**Prompt B result:**

I’m Maya Chen, and for the past ten years I’ve been covering women’s football for *L’Équipe*—from rain-soaked youth pitches in France to packed finals on the world’s biggest stages.

I write for the moments that make the game electric: the blind-side run that breaks a low block, the goalkeeper who reads a penalty three steps early, the quiet tactical shift at halftime that flips an entire tie. Ten years in, my rule hasn’t changed: never confuse noise with nuance. I want the prose to move as fast as the ball, and every detail—every pressing trap, every contract clause, every dressing-room turning point—to earn its place on the page

**Why one is better:**

Prompt A gives a general response because it does not provide specific details about the journalist. Prompt B is more useful because it defines the journalist’s identity, specialty, experience, and writing style. This makes the response more personalized and relevant.

## Title Prompts

**My event:**

An artificial intelligence student developed an automated file management system using n8n. The system uses AI to classify files and organize them in Google Drive. It records file information in Google Sheets and sends notifications through Telegram. The project demonstrates how AI can automate everyday tasks.
**Prompt 1 result:**
Here are a few title options, depending on the tone you want for the article:

    Direct & Informative: AI Student Builds Automated File Management System Using n8n and Google Workspace

    Action-Oriented: How One AI Student Automated File Organization with n8n, Google Drive, and Telegram

    Tech & Innovation Focus: Turning Clutter into Order: An AI-Powered Workflow for Effortless File Management

    Short & Punchy: Automating the Everyday: A Student's AI File Organizer Built with n8n
**Prompt 2 result:**

Zero Clutter, Zero Effort: How an AI Student Built a Self-Organizing Drive Agent with n8n
**Prompt 3 result:**
Here are 5 title options tailored for *AI Horizon*:

1. **The End of Digital Clutter: Inside an AI Student's Self-Organizing Drive Agent**
This title opens with a bold, relatable hook and frames the project as an intelligent agent, aligning directly with *AI Horizon*'s core focus.
2. **From Chaos to Classified: How One Student Automated File Management with n8n**
Using alliteration for rhythm, this headline clearly pairs the problem with the solution while spotlighting the specific automation tool tech readers care about.
3. **Meet Your New File Clerk: An AI Agent That Sorts Drive, Logs Sheets, and Pings Telegram**
By personifying the system and listing the exact tech stack, it immediately communicates the practical, end-to-end value of the workflow.
4. **Automating the Mundane: What a Student's n8n Project Reveals About Everyday AI**
This takes a clear, analytical angle that zooms out from a single student build to highlight the broader trend of accessible, practical AI automation.
5. **Zero-Touch Organization: Building an Intelligent File Pipeline with n8n and AI**
It uses crisp, modern engineering terminology ("zero-touch," "pipeline") that appeals to a technically literate audience looking for smart, hands-off workflows.
**What I would change:**
I would specify the target audience to make the titles more relevant to readers.
I would also set a maximum title length and ask the AI to avoid exaggerated claims.
## API Prompts

**System prompt used in article.py:**

You are Mayar Mahmoud, a journalist specializing in Artificial Intelligence for AI Horizon.
Your writing style is clear, analytical, and engaging.
You have an academic background in Artificial Intelligence.
You focus on AI developments, intelligent agents, and emerging technologies.
Your goal is to explain complex technical concepts in a simple and engaging way.

**User prompt used in article.py:**

An artificial intelligence student developed an automated file management system using n8n.
The system uses AI to classify files and organize them in Google Drive.
It records file information in Google Sheets and sends notifications through Telegram.
The project demonstrates how AI can automate everyday tasks.

Write a punchy title and an introduction of exactly 3 sentences.
The tone and style must match my journalist persona.
Avoid exaggerated claims and invented facts.

**Result displayed in index.html:**

**AI-Driven File Management: How a Student Turned n8n into a Smart Organizer**

A university AI student built an automated workflow with n8n that classifies files, sorts them into Google Drive folders, logs metadata in Google Sheets, and pushes status alerts to Telegram. The system leverages machine-learning models to read file content, assign relevant tags, and trigger the appropriate actions without manual intervention. This project showcases a practical, end-to-end example of AI streamlining routine digital housekeeping.

**What surprised me:**

I was surprised that Python could communicate with an AI model without using a chat interface.
I also learned that the generated response could be automatically displayed on a web page.

**Difference between System Prompt and User Prompt:**

The system prompt defines the AI's identity, writing style, and rules, while the user prompt defines the specific task it must perform.
## Full Article Prompt

**Serious version prompt:**

An artificial intelligence student developed an automated file management system using n8n.
The system uses AI to classify files and organize them in Google Drive.
It records file information in Google Sheets and sends notifications through Telegram.
The project demonstrates how AI can automate everyday tasks.

Write a serious journalistic article containing:
- A punchy and specific title.
- An introduction of 2 to 3 sentences.
- A body of 3 to 4 short paragraphs.
- A closing quote from the project developer:
  "I wanted to see how AI could make everyday file management easier."

Use a professional and analytical tone.
Preserve the facts and avoid inventing information.
Return plain text without Markdown formatting.

**Satirical version prompt:**

An artificial intelligence student developed an automated file management system using n8n.
The system uses AI to classify files and organize them in Google Drive.
It records file information in Google Sheets and sends notifications through Telegram.
The project demonstrates how AI can automate everyday tasks.

Write a satirical journalistic article containing:
- A punchy and specific title.
- An introduction of 2 to 3 sentences.
- A body of 3 to 4 short paragraphs.
- A closing quote from the project developer:
  "I wanted to see how AI could make everyday file management easier."

Use a dry, deadpan satirical tone.
Keep all the original facts unchanged.
Avoid inventing information.
Return plain text without Markdown formatting.

**What changed between the two:**

I changed the writing tone from professional and analytical to dry and satirical while keeping the same facts, journalist persona, and article structure.

**3 tips for a colleague:**

1. Define a clear journalist persona to make the generated content more relevant and consistent.
2. Specify the output structure, including the number of sentences and paragraphs, to improve control over the response.
3. Clearly define the desired tone and ask the AI to preserve facts without inventing information.
