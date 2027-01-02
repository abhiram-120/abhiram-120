# Hi, I'm Abhiram

**AI full-stack software engineer.** I build with Next.js, React, TypeScript, Node.js and Python, from the UI to the API to the database.

I drive AI coding tools; they don't drive me. I know when to let Claude Code and Cursor run, when to stop them, and how to spot code that looks right but isn't.

## Start here

**[AgentProbe](https://github.com/abhiram-120/agentprobe)** is a support agent plus a test suite that attacks it. A hidden instruction in an order note got the agent to issue a refund. I fixed it, and the pass rate went from 19/20 to 20/20.

## Projects

| Project | What it does | Built with |
|---|---|---|
| [AgentProbe](https://github.com/abhiram-120/agentprobe) | Tests AI agents for wrong tool calls, prompt injection, data leaks and made-up answers | Python, MCP, pytest |
| [Receipts](https://github.com/abhiram-120/receipts) | Scans a store page and blocks any ticket that can't quote the HTML proving it | TypeScript, Next.js, React, Playwright |
| [ScanProof](https://github.com/abhiram-120/scanproof) | Reads scanned invoices, checks the maths, and asks a person only about what it isn't sure of | Python, FastAPI, Tesseract, Docker |
| [Anomaly Detection](https://github.com/abhiram-120/transaction-anomaly-detector) | Flags unusual bank transactions using velocity, location and amount rules | FastAPI, PostgreSQL, Redis, Docker |
| [Support Assistant](https://github.com/abhiram-120/ai-support-assistant) | Chrome extension that summarises support chats and drafts a reply for a person to send | JavaScript, Claude API |

## Problems I've fixed in production

At Tulkka, a live edtech platform with real payments:

- **Duplicate invoices:** two jobs could send the same invoice. Each job now reserves it first.
- **Slow matching API:** cut from about 113s to 11s by replacing per-teacher queries with 5 batched ones.
- **Database at 100% CPU:** stopped an endless reload of about 1,700 rows a minute and fixed two slow lookups.
- **Payments hitting the wrong record:** fixed it and added 29 tests, 18 of which fail on the old code.

I also merged 70+ front-end PRs there and built a notification system with 15 protected endpoints.

## Stack

**Frontend:** Next.js, React, TypeScript, Tailwind CSS
**Backend:** Node.js, Python, FastAPI, REST APIs
**Data and infrastructure:** MySQL, PostgreSQL, Redis, Docker, GitHub Actions
**AI:** tool-calling agents, evals, MCP, Claude and Gemini APIs

## How I build

- Find the root cause before changing code.
- Put rules that matter in code, not in a prompt.
- Have a person approve anything risky.
- If a test can't prove it, it isn't done.

## Contact

Open to remote full-stack and AI engineering roles: [abhiram162005@gmail.com](mailto:abhiram162005@gmail.com)
