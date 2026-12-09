# Prompt Engineering & ChatGPT Shortcuts Guide

A practical, technology-independent guide to writing better prompts and using prompt shortcuts to get clearer, more useful, and more consistent results from AI assistants.

This guide is for **working professionals, software developers, students, creators, analysts, managers, and anyone who uses AI to get work done**. Examples include software development, business communication, learning, research, planning, troubleshooting, and productivity.

> **Core idea:** A good prompt explains what you need, why you need it, what context matters, how the answer should be produced, and what a successful result looks like.

---

## Table of Contents

1. [What Is Prompt Engineering?](#1-what-is-prompt-engineering)
2. [The Prompt Formula](#2-the-prompt-formula)
3. [The 10 Building Blocks of an Effective Prompt](#3-the-10-building-blocks-of-an-effective-prompt)
4. [A Reusable Master Prompt Template](#4-a-reusable-master-prompt-template)
5. [Useful Prompt Shortcuts](#5-useful-prompt-shortcuts)
6. [Shortcut Combinations](#6-shortcut-combinations)
7. [Ready-to-Use Prompts for Common Work](#7-ready-to-use-prompts-for-common-work)
8. [How to Make Prompts More Effective](#8-how-to-make-prompts-more-effective)
9. [Common Prompting Mistakes](#9-common-prompting-mistakes)
10. [A Quick Prompt Checklist](#10-a-quick-prompt-checklist)

---

## 1. What Is Prompt Engineering?

**Prompt engineering** is the practice of giving an AI assistant clear instructions and relevant context so it can produce an answer or result that better matches your needs.

A vague prompt often produces a generic answer.

**Basic prompt:**

```text
Explain API security.
```

**More effective prompt:**

```text
Act as an experienced software security engineer.

Context:
I am a software developer and understand REST APIs, authentication,
and client-server communication.

Objective:
Help me understand the most important API security practices
that I should apply in a production application.

Task:
Explain authentication, authorization, token handling, input
validation, rate limiting, and common API vulnerabilities.

Approach:
Use simple language, practical examples, and explain why each
practice matters. Focus on the most useful concepts first.

Format:
Use headings, concise paragraphs, and a comparison table where useful.

Success criteria:
I should be able to identify common API security risks and explain
how to reduce them in a real project.
```

The second prompt gives the assistant a role, background, goal, scope, approach, format, and expected outcome.

---

## 2. The Prompt Formula

Use this formula for most complex tasks:

**ROLE + CONTEXT + OBJECTIVE + TASK + APPROACH + CONSTRAINTS + FORMAT + INTERACTION + SUCCESS CRITERIA**

| Element | What it tells the AI | Example |
|---|---|---|
| Role | Who should the AI act as? | Act as a senior software architect. |
| Context | What background is relevant? | I work on a distributed application. |
| Objective | What outcome do I want? | I want to improve system reliability. |
| Task | What should the AI do? | Review this architecture and identify risks. |
| Audience | Who is the answer for? | Explain for an intermediate developer. |
| Approach | How should it work? | Start with the problem, then explain solutions. |
| Constraints | What should it avoid or respect? | Do not assume access to paid services. |
| Format | How should the result look? | Use a table and practical recommendations. |
| Interaction | How should the conversation proceed? | Ask one clarification at a time. |
| Success criteria | What does a good result achieve? | Give me actionable changes I can implement. |

**Tip:** You do not need every element in every prompt. Use the parts that materially affect the task.

---

## 3. The 10 Building Blocks of an Effective Prompt

### 3.1 Act as — define the role

Tell the assistant what professional perspective to use.

```text
Act as a senior product manager.
Act as an experienced full-stack developer.
Act as a technical interviewer.
Act as a business communication coach.
Act as a data analyst.
```

A role helps establish the perspective and vocabulary. It does not give the AI real-world credentials or guarantee expertise.

### 3.2 Context — provide relevant background

Share only the information that changes the answer.

```text
I am maintaining a production web application.
The backend is built with Java and Spring Boot.
The database is PostgreSQL.
The application has a mobile client and several external integrations.
```

### 3.3 Objective — explain the outcome

Describe what you want to accomplish, not just the topic.

```text
My objective is to reduce API response time without changing
the existing user experience.
```

### 3.4 Task or question — be specific

State the actual work required.

```text
Review this API flow, identify bottlenecks, and recommend
the three highest-impact improvements.
```

### 3.5 Audience — set the knowledge level

```text
Explain this to a beginner.
Assume I am an intermediate developer.
Write for a non-technical business stakeholder.
Prepare this for a senior engineering interview.
```

### 3.6 Approach — describe how to solve or explain it

```text
Start by explaining the problem.
Then show the solution.
Use a realistic example.
Explain trade-offs and failure scenarios.
```

### 3.7 Constraints — set boundaries

```text
Keep the response under 300 words.
Do not introduce a new third-party dependency.
Preserve the existing public API.
Do not invent project experience or results.
```

### 3.8 Format — specify the output

```text
Use concise paragraphs with headings.
Return a Markdown table.
Create a checklist.
Provide a copy-ready email.
Generate a GitHub README.
```

### 3.9 Interaction — define the conversation

```text
Ask one question at a time.
Wait for my answer before continuing.
Give a hint before revealing the solution.
Adapt the difficulty based on my performance.
```

### 3.10 Success criteria — define what good looks like

```text
The final result should be practical, technically accurate,
easy to implement, and clear enough to present to my team.
```

---

## 4. A Reusable Master Prompt Template

Copy this template and replace the bracketed sections.

```text
Act as [ROLE / PROFESSIONAL PERSPECTIVE].

CONTEXT:
[Describe my background, project, tools, audience, and relevant constraints.]

OBJECTIVE:
[Explain what I want to achieve.]

TASK:
[State exactly what you want the AI to do.]

APPROACH:
- [How the AI should approach the task.]
- [Required examples, analysis, or steps.]
- [What to prioritize.]

CONSTRAINTS:
- [What to include or avoid.]
- [Word limit, technology restrictions, budget, deadline, etc.]

OUTPUT FORMAT:
[Paragraphs / bullets / table / checklist / code / report / README.]

INTERACTION:
[Answer directly / ask clarifying questions / work one step at a time /
quiz me / review my response.]

SUCCESS CRITERIA:
[Describe what a useful and complete result should achieve.]

Before answering, identify any critical missing information.
If an assumption is necessary, state it clearly rather than inventing facts.
```

### Short version for everyday use

```text
Act as [ROLE]. My context is [CONTEXT].
I want to [OBJECTIVE].
Please [TASK].
Use [APPROACH], respect [CONSTRAINTS], and present the result as [FORMAT].
A successful answer should [SUCCESS CRITERIA].
```

---

## 5. Useful Prompt Shortcuts

Prompt shortcuts are compact instructions that you can place at the beginning of a message.

**Important:** Slash shortcuts such as `/human`, `/eightytwenty`, `/eli5`, and `/stepbystep` are convenient prompt conventions, not universal built-in ChatGPT commands. Their interpretation can vary between AI products and configurations. For consistent results, define the intended meaning in your prompt or use the plain-language instruction.

### 5.1 Writing and communication

| Shortcut | Intended meaning |
|---|---|
| `/human` | Make the response sound natural and conversational. |
| `/professional` | Use professional workplace language. |
| `/casual` | Use a friendly, relaxed tone. |
| `/formal` | Use formal and structured language. |
| `/polish` | Improve grammar, clarity, and flow. |
| `/rewrite` | Rephrase the supplied content. |
| `/shorten` | Make it concise without losing key meaning. |
| `/expand` | Add useful explanation and detail. |
| `/confident` | Make the wording clear and assured, without exaggeration. |
| `/diplomatic` | Be tactful, respectful, and constructive. |
| `/empathetic` | Acknowledge the reader's perspective and feelings. |
| `/persuasive` | Make the case compelling with relevant reasoning. |
| `/email` | Structure the response as an email. |
| `/linkedin` | Adapt the content for LinkedIn. |
| `/ats` | Make resume content clear and ATS-friendly; do not invent experience. |

### 5.2 Learning and understanding

| Shortcut | Intended meaning |
|---|---|
| `/eli5` | Explain as if to a five-year-old; simplify without making it inaccurate. |
| `/simple` | Use plain, easy-to-understand language. |
| `/beginner` | Assume little or no prior knowledge. |
| `/intermediate` | Use an intermediate level of detail. |
| `/expert` | Include advanced concepts and technical depth. |
| `/eightytwenty` | Prioritize the small set of concepts that gives most practical value. |
| `/stepbystep` | Explain in a logical sequence. |
| `/analogy` | Use a familiar comparison to explain an idea. |
| `/example` | Include concrete examples. |
| `/realworld` | Connect the explanation to realistic situations. |
| `/underhood` | Explain what happens internally. |
| `/why` | Emphasize why something exists or matters. |
| `/compare` | Compare concepts, tools, or approaches. |
| `/recap` | Provide a quick revision summary. |
| `/cheatsheet` | Create compact reference notes. |
| `/memoryhook` | Provide a mnemonic or memorable way to recall the idea. |
| `/teachback` | Ask me to explain the concept back, then correct gaps. |

### 5.3 Software development and technology

| Shortcut | Intended meaning |
|---|---|
| `/code` | Provide an implementation or code example. |
| `/explaincode` | Explain the supplied code line by line or by logical block. |
| `/debug` | Investigate a bug and suggest a fix. |
| `/optimize` | Improve performance, efficiency, or resource use. |
| `/refactor` | Improve code structure while preserving behaviour. |
| `/bestpractice` | Apply relevant engineering conventions and practices. |
| `/architecture` | Discuss components, boundaries, dependencies, and design decisions. |
| `/proscons` | Explain advantages and disadvantages. |
| `/flow` | Describe the execution or data flow. |
| `/pseudocode` | Outline the logic before writing implementation code. |
| `/edgecases` | Identify boundary conditions and failure scenarios. |
| `/productionready` | Consider reliability, security, observability, maintainability, and deployment. |
| `/security` | Review security risks and mitigations. |
| `/testing` | Suggest test strategy, cases, and expected outcomes. |
| `/review` | Review code, design, or a document and identify improvements. |
| `/interview` | Frame the explanation as an interview-ready answer. |
| `/followup` | Generate likely follow-up questions. |

### 5.4 Thinking, analysis, and decisions

| Shortcut | Intended meaning |
|---|---|
| `/deepdive` | Explore the topic in greater depth. |
| `/critical` | Evaluate claims and weaknesses instead of automatically agreeing. |
| `/challenge` | Test assumptions and point out gaps. |
| `/devilsadvocate` | Present a strong opposing perspective. |
| `/decision` | Compare options against stated priorities. |
| `/rootcause` | Investigate the underlying cause of a problem. |
| `/riskanalysis` | Identify risks, likelihood, impact, and mitigations. |
| `/tradeoffs` | Explain what each approach gains and sacrifices. |
| `/assumptions` | Make assumptions explicit. |
| `/factcheck` | Check factual claims against reliable sources when available. |
| `/alternatives` | Suggest other viable approaches. |
| `/prioritize` | Rank actions by impact, urgency, or effort. |
| `/swot` | Analyze strengths, weaknesses, opportunities, and threats. |

### 5.5 Interactive learning and collaboration

| Shortcut | Intended meaning |
|---|---|
| `/quiz` | Test my understanding with questions. |
| `/mcq` | Use multiple-choice questions. |
| `/onebyone` | Ask one question and wait for my answer. |
| `/hint` | Give a hint before revealing the answer. |
| `/donttell` | Let me attempt the task before showing the solution. |
| `/evaluate` | Assess my response and explain gaps. |
| `/score` | Track my score during the current exercise. |
| `/flashcards` | Create question-and-answer revision cards. |
| `/mockinterview` | Conduct a realistic mock interview. |
| `/roleplay` | Simulate a role such as customer, manager, interviewer, or colleague. |
| `/progress` | Summarize progress and remaining gaps. |
| `/repeatwrong` | Revisit questions answered incorrectly. |
| `/adaptive` | Adjust the next step or difficulty based on my responses. |

### 5.6 Output and formatting

| Shortcut | Intended meaning |
|---|---|
| `/bulletpoints` | Use bullet points. |
| `/table` | Use a table where it improves comparison or scanning. |
| `/paragraph` | Use connected prose rather than a list-heavy answer. |
| `/oneliner` | Give a one-sentence answer. |
| `/checklist` | Create actionable checkboxes or steps. |
| `/timeline` | Organize events or actions chronologically. |
| `/mindmap` | Organize ideas hierarchically. |
| `/flowchart` | Represent a process or decision flow visually or in diagram syntax. |
| `/summary` | Summarize the important points. |
| `/tldr` | Put the essential takeaway first. |
| `/markdown` | Format as Markdown. |
| `/readme` | Create GitHub README content. |

---

## 6. Shortcut Combinations

Combining a few compatible shortcuts can communicate the desired response style quickly. Add a specific task and context after the shortcuts.

### 6.1 Everyday learning

```text
/human /eli5 /eightytwenty /analogy

Explain [TOPIC] in simple language.
Focus on the most useful concepts and include one relatable example.
```

**Useful for:** Learning unfamiliar terms, tools, and concepts.

### 6.2 Professional communication

```text
/human /professional /diplomatic /shorten

Rewrite the following message so it sounds natural, respectful,
clear, and concise. Preserve my original meaning.
```

**Useful for:** Emails, workplace messages, recruiter responses, and status updates.

### 6.3 Technical interview preparation

```text
/human /eightytwenty /realworld /interview /followup

Act as a senior technical interviewer.
Explain [TOPIC] with a practical project example, key trade-offs,
common mistakes, and a concise interview-ready answer.
Then suggest likely follow-up questions.
```

**Useful for:** Software engineering interviews and technical discussions.

### 6.4 Debugging and problem solving

```text
/debug /rootcause /stepbystep /edgecases

Investigate the issue below.
Identify the likely root cause, explain the evidence,
suggest a minimal safe fix, and provide tests for edge cases.
Do not assume facts that are not in the supplied information.
```

**Useful for:** Application bugs, API failures, build issues, and production incidents.

### 6.5 Architecture and design review

```text
/architecture /critical /productionready /tradeoffs

Review the proposed design.
Evaluate scalability, reliability, security, maintainability,
failure handling, and operational complexity.
Prioritize improvements by impact and explain the trade-offs.
```

**Useful for:** System design, technical planning, and architecture reviews.

### 6.6 Learning through practice

```text
/beginner /stepbystep /example /adaptive /onebyone

Teach me [TOPIC] in small steps.
After each section, ask one question and wait for my answer.
Correct my misunderstandings and gradually increase the difficulty.
```

**Useful for:** Learning a programming language, framework, tool, or subject.

### 6.7 Honest feedback

```text
/critical /challenge /evaluate /alternatives

Review my idea or answer objectively.
Identify incorrect assumptions, weaknesses, missing considerations,
and practical alternatives. Do not agree just to be encouraging.
```

**Useful for:** Reviewing proposals, technical decisions, and interview answers.

### 6.8 Documentation and knowledge sharing

```text
/human /markdown /readme /eightytwenty

Create clear documentation for [PROJECT OR TOPIC].
Include purpose, prerequisites, setup, usage, examples,
configuration, limitations, and troubleshooting where relevant.
Make it easy for another person to follow.
```

**Useful for:** GitHub documentation, onboarding guides, and team knowledge bases.

### 6.9 Research and fact checking

```text
/deepdive /factcheck /critical /summary

Research [TOPIC] using reliable and current sources where needed.
Separate verified facts from assumptions and opinions.
Compare important findings and provide a concise conclusion with sources.
```

**Useful for:** Technology evaluation, market research, and professional decisions.

### 6.10 Planning and productivity

```text
/eightytwenty /prioritize /checklist /realworld

Help me achieve [GOAL] within [TIME OR RESOURCE LIMIT].
Break it into practical steps, prioritize high-impact work,
identify dependencies and risks, and define measurable outcomes.
```

**Useful for:** Project planning, personal productivity, and team execution.

---

## 7. Ready-to-Use Prompts for Common Work

### 7.1 For software developers

**Understand an unfamiliar codebase**

```text
Act as a senior software engineer.

I need to understand this codebase before making changes.
Explain its architecture, entry points, main modules, data flow,
external dependencies, and important business rules.

Identify the files I should inspect first.
Do not assume behaviour that is not evident from the supplied code.
```

**Implement a feature**

```text
Act as an experienced [TECHNOLOGY] developer.

Feature:
[DESCRIBE THE FEATURE]

Context:
[DESCRIBE THE EXISTING APPLICATION AND ARCHITECTURE]

Before suggesting code:
1. Identify missing requirements.
2. Explain the proposed implementation.
3. Identify affected modules and files.
4. Consider error handling, security, and edge cases.
5. Suggest relevant tests.

Respect existing conventions and avoid unnecessary complexity.
```

**Review code**

```text
Act as a senior engineer performing a production code review.

Review the code for correctness, readability, maintainability,
performance, security, error handling, and testability.

For each finding, provide:
- Severity
- Relevant code or location
- Why it is a problem
- Recommended correction

Prioritize actionable issues over stylistic preferences.
```

### 7.2 For managers and professionals

**Prepare for a meeting**

```text
Act as a business communication and meeting preparation assistant.

Meeting objective: [OBJECTIVE]
Participants: [AUDIENCE]
Background: [CONTEXT]

Prepare an agenda, important discussion points, decisions needed,
potential concerns, and clear action items.
Keep it concise and practical.
```

**Write a professional email**

```text
Act as a professional business communication writer.

Purpose: [EMAIL PURPOSE]
Recipient: [RECIPIENT ROLE]
Context: [BACKGROUND]
Desired outcome: [WHAT I WANT FROM THE RECIPIENT]

Draft a clear, polite, natural email with an appropriate subject.
Do not add commitments or facts that I have not provided.
```

### 7.3 For research and decision-making

**Compare technology choices**

```text
Act as an independent technology consultant.

Compare [OPTION A], [OPTION B], and [OPTION C]
for the following use case: [USE CASE].

Evaluate learning curve, performance, ecosystem, maintainability,
cost, scalability, risks, and long-term support.

Use current sources where necessary.
Make a recommendation based on my stated priorities,
and explain when another option would be better.
```

**Investigate a problem**

```text
Act as an analytical problem-solving specialist.

Problem: [DESCRIBE THE PROBLEM]
What I have observed: [OBSERVATIONS]
What I have tried: [ATTEMPTS]
Constraints: [CONSTRAINTS]

Separate symptoms from possible causes.
Rank the likely root causes, explain how to verify them,
and suggest the safest next action.
```

---

## 8. How to Make Prompts More Effective

1. **Be specific:** Replace "make this better" with the exact improvement you want.
2. **Provide relevant context:** Include the project, audience, technology, constraints, and current situation when they matter.
3. **Separate the goal from the task:** Explain the desired outcome and the work needed to reach it.
4. **Specify the output:** Ask for a report, code, table, checklist, email, or explanation.
5. **Set boundaries:** Include word limits, supported technologies, budget, deadlines, or things to avoid.
6. **Give examples when useful:** Show a sample response or structure if you need a particular style.
7. **Ask for assumptions to be stated:** This reduces the risk of hidden guesses.
8. **Work iteratively:** For complex tasks, review the first result and refine it rather than trying to specify every detail upfront.
9. **Request verification:** For important or current claims, ask for reliable sources, tests, calculations, or evidence.
10. **Define completion:** Explain what a useful final result must contain.

### Use the right amount of detail

| Task | Recommended prompt |
|---|---|
| Simple definition | Direct question + `/simple` |
| Quick rewrite | Text + audience + tone + `/polish` |
| Technical learning | Role + context + objective + `/eightytwenty` + `/realworld` |
| Complex coding task | Requirements + code context + constraints + tests |
| Research task | Research question + scope + source expectations + output format |
| Interactive learning | Learning goal + current level + `/adaptive` + `/onebyone` |
| Important decision | Options + priorities + constraints + `/tradeoffs` |

---

## 9. Common Prompting Mistakes

| Avoid | Better approach |
|---|---|
| "Explain everything about databases." | Specify the database concepts and the level of detail you need. |
| "Fix my code." | Share the code, error, expected behaviour, and actual behaviour. |
| "Make this professional." | Specify the audience, purpose, and desired tone. |
| "Give me the best technology." | Explain the use case, constraints, and decision criteria. |
| "Write a perfect resume." | Provide accurate experience, target role, and achievements. |
| Combining too many unrelated tasks | Split complex work into logical stages. |
| Assuming AI knows your project | Provide relevant files, requirements, and architecture. |
| Trusting every generated answer | Verify important facts, code, calculations, and recommendations. |

**Remember:** Shortcuts are not magic commands. They are shorthand for instructions. A clear task with relevant context is more valuable than a long list of shortcuts.

---

## 10. A Quick Prompt Checklist

Before submitting an important prompt, check the following:

- [ ] Have I explained what I want?
- [ ] Have I provided the relevant context?
- [ ] Have I defined the objective?
- [ ] Have I specified the audience or knowledge level?
- [ ] Have I explained how the task should be approached?
- [ ] Have I included important constraints?
- [ ] Have I specified the desired output format?
- [ ] Have I defined whether I want a direct answer or an interactive process?
- [ ] Have I explained what a successful result looks like?
- [ ] Have I asked for assumptions or uncertainties to be made clear?

---

## Final Takeaway

A useful prompt does not need to be complicated.

For everyday tasks, use:

```text
Act as [ROLE].
I need [OBJECTIVE].
Here is the context: [CONTEXT].
Please [TASK].
Present the result as [FORMAT].
Respect these constraints: [CONSTRAINTS].
```

For complex work, use the complete prompt framework and add a few relevant shortcuts.

**The goal is not to write the longest prompt. The goal is to give the AI enough direction to produce the right result.**

---

## Notes

- Slash shortcuts in this guide are suggested prompt conventions, not guaranteed native commands.
- AI-generated code, factual claims, calculations, and professional recommendations should be reviewed before use.
- Do not include passwords, API keys, private customer information, confidential company data, or other sensitive information in prompts unless the tool and your organization's policies explicitly permit it.
- For current facts, changing product details, legal requirements, or other time-sensitive information, request verification from reliable, up-to-date sources.
