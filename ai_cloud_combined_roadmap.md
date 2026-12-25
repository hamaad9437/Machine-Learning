# AI + Cloud Combined Roadmap (Updated)
*Python is the shared foundation. AI and Cloud run as parallel tracks after that — not sequential — since your interest in both is equal.*

---

## STAGE 1: Python Fundamentals (Weeks 1-4)
*(Unchanged — this is the foundation for both AI and Cloud)*

- Variables, data types, operators, type casting
- Data structures: `list`, `tuple`, `dict`, `set`
- Control flow: `if/elif/else`, `for`, `while`
- Functions: `def`, parameters, `*args`/`**kwargs`, `return`
- String handling: f-strings, `.split()`, `.join()`
- List/dict comprehensions

**Practice:** Small CLI tools (to-do list, unit converter).

---

## STAGE 2: Intermediate Python (Weeks 5-7)
*(Unchanged)*

- File handling, `json` module (critical — APIs speak JSON)
- Error handling (`try/except`)
- Basic OOP (classes, `__init__`, inheritance)
- `pip`, virtual environments (`venv`)
- Environment variables (`.env`, `python-dotenv`)
- Type hints, basic `async`/`await`

**Practice:** Script that reads/processes a file, handles errors.

---

## CLOUD TRACK A: AWS Fundamentals (Starts Week 5, runs alongside Stage 2-3)

This is the **light version** of cloud — not full DevOps mastery. Just enough to deploy real things.

| Concept | What it actually means |
|---------|------------------------|
| AWS account + free tier | Set this up first — AWS gives free usage limits for learning |
| **EC2** | A virtual computer you rent — where you'll run your apps |
| **S3** | File storage in the cloud — where you'll store documents, datasets |
| **Lambda** | Run a function in the cloud without managing a server — great for small AI APIs |
| **IAM** | Permissions/access control — who/what can touch your cloud resources |
| **VPC (basics only)** | Networking — how your cloud resources talk to each other and the internet |
| **Docker (basics)** | Packaging your app so it runs the same anywhere — `Dockerfile`, `docker build`, `docker run` |

**Optional but recommended:** AWS Certified Cloud Practitioner (foundational exam, ~4-6 weeks of study alongside your Python work). Check **aws.amazon.com/certification** for the current exam guide and format since these details get updated.

**Goal by end of this track:** Deploy a simple Python script as a Lambda function, and host a static file on S3. That's it — don't go deeper yet.

---

## STAGE 3: Working with APIs (Weeks 8-9)
*(Unchanged)*

- `requests` library, REST basics, authentication, parsing JSON responses

**Practice:** Fetch real data from a free public API.

---

## STAGE 4: LLM APIs (Weeks 10-11)
*(Unchanged content + NEW deployment step)*

- Messages format, system prompts, temperature/max_tokens, streaming
- **Tool use / function calling** — the most important concept for agentic AI

**Practice + Cloud integration:** Build your CLI chatbot (as before) — but this time, **deploy it on AWS Lambda or EC2** so it's a live, shareable link instead of code sitting on your laptop. This is now your first deployed AI project.

---

## STAGE 5: RAG — Retrieval Augmented Generation (Weeks 12-14)
*(Unchanged content + NEW deployment step)*

- Embeddings, vector databases, chunking, similarity search

**Practice + Cloud integration:** Build your RAG project (PDF Q&A system) as before, using ChromaDB. Then **store your source documents in S3** instead of locally, and **deploy the RAG API on EC2 or Lambda**.

---

## STAGE 6: Agent Frameworks (Weeks 15-18)
*(Unchanged content + NEW deployment step — your strongest piece)*

- Agent loop, memory, multi-agent systems, LangChain/LangGraph or CrewAI

**Practice + Cloud integration:** Build your multi-step agent (research assistant or support agent) as before. Then **containerize it with Docker** and **deploy it on AWS ECS Fargate or EC2**. This project — a fully deployed, live, working AI agent — is what goes at the top of your portfolio and resume.

---

## STAGE 7: Polish + Optional Cloud-AI Certification (Month 5)

- Polish all 3 projects on GitHub with clear READMEs (mention "deployed on AWS" explicitly — this is the differentiator)
- AWS also offers an **AI Practitioner certification** (foundational level, AI-focused) — check **aws.amazon.com/certification** for current details, since this is exactly the AI+Cloud combination you're going for
- LinkedIn posts about each project as you finish it

---

## Updated Timeline

| Month | AI Track | Cloud Track |
|-------|----------|--------------|
| 1 | Python fundamentals | — |
| 2 | Intermediate Python + APIs | AWS basics (EC2, S3, Lambda, IAM) starts |
| 3 | LLM APIs — Project 1 | Deploy Project 1 on Lambda/EC2 |
| 4 | RAG — Project 2 | Deploy Project 2, S3 for documents |
| 5 | Agent frameworks — Project 3 | Docker + ECS Fargate deployment |
| 6 | Polish, GitHub, LinkedIn | Optional: AWS Cloud Practitioner or AI Practitioner cert |
| 7+ | Apply for jobs, freelance, interview prep | Same |

---

## One important note
Don't let the cloud track become "another full subject to master." Its entire job in this plan is to make your 3 AI projects **live and deployed** instead of just code on your laptop. That alone puts you ahead of most fresher applicants who can only show local demos.
