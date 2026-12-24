<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=300&color=0:0f0c29,40:302b63,100:24243e&text=Mohsin%20Raza&fontSize=70&fontAlignY=36&fontColor=ffffff&desc=Forward%20Deployed%20Engineer%20%20%E2%80%A2%20%20Agentic%20AI%20Engineer%20%20%E2%80%A2%20%20AI%20Security&descAlignY=56&descSize=18&animation=fadeIn" alt="Mohsin Raza: Forward Deployed Engineer, Agentic AI Engineer, AI Security" width="100%"/>
</div>

<div align="center">

[![What I do](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2500&pause=800&color=A855F7&center=true&vCenter=true&width=700&lines=Turning+Business+Problems+into+AI+Systems;Building+Secure+Multi-Tenant+MCP+Servers;Defending+AI+Agents+from+Prompt+Injection;Teaching+AI+and+Coding+in+Urdu)](https://github.com/Mohsinraza23)

</div>

<div align="center">

[![Website](https://img.shields.io/badge/Website-codewithmohsin.xyz-7B2FBE?style=for-the-badge&labelColor=1a1a2e)](https://www.codewithmohsin.xyz/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohsin_Raza-0A66C2?style=for-the-badge&labelColor=1a1a2e)](https://www.linkedin.com/in/mohsin-raza-a514392b6/)
[![YouTube](https://img.shields.io/badge/YouTube-Code_with_Mohsin-FF0000?style=for-the-badge&logo=youtube&logoColor=white&labelColor=1a1a2e)](https://www.youtube.com/@CodewithMohsin1)
[![Email](https://img.shields.io/badge/Email-Hire_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white&labelColor=1a1a2e)](mailto:mohsinraza2248@gmail.com)

![Profile Views](https://komarev.com/ghpvc/?username=mohsinraza23&label=Profile+Views&color=7B2FBE&style=for-the-badge)
[![GitHub followers](https://img.shields.io/github/followers/mohsinraza23?label=Followers&style=for-the-badge&color=A855F7&labelColor=1a1a2e)](https://github.com/Mohsinraza23?tab=followers)
[![Stars](https://img.shields.io/github/stars/mohsinraza23?label=Stars&style=for-the-badge&color=A855F7&labelColor=1a1a2e)](https://github.com/Mohsinraza23?tab=repositories)

</div>

---

## 🧠 About Me

<img align="right" alt="Developer working at a desk" width="340" src="https://user-images.githubusercontent.com/74038190/229223263-cf2e4b07-2615-4f87-9c38-e37600f8381a.gif"/>

I'm a **Forward Deployed Engineer** and **Agentic AI Engineer** from **Karachi, Pakistan**. I start with the business problem, build the AI system that solves it, secure it, and put it into production.

- 🚀 **Forward deployed:** from discovery to a deployed AI system
- 🤖 **Agentic AI:** agents, MCP servers and MCP Apps for Claude and ChatGPT
- 🛡️ **AI security:** threat modelling, tenant isolation and prompt injection defence
- 🏢 **Founder** of Nyrvex AI
- 🎥 **Educator:** *Code with Mohsin* on YouTube, in Urdu
- 🌍 Open to **remote work worldwide**

> *"I don't just write code — I build minds"*

<br clear="right"/>

---

## 🚀 Forward Deployed Engineering

```mermaid
flowchart LR
    A[🔍 Discover<br/>the real problem] --> B[🧩 Design<br/>data, tools, roles]
    B --> C[🤖 Build<br/>agents and MCP]
    C --> D[🛡️ Secure<br/>threat model, tests]
    D --> E[☁️ Deploy<br/>CI, staging, production]
    E --> F[📈 Improve<br/>evals and feedback]
    F --> A
```

**Case study: [Stockroom Inventory](https://github.com/Mohsinraza23/learn-mcp/tree/main/step-21-capstone-mcp-app)**, a multi-tenant inventory and purchasing app that runs inside Claude and ChatGPT. It is my capstone for Panaversity's MCP bootcamp.

| Stage | What I built |
|:---|:---|
| **Problem** | Small distributors track stock in spreadsheets, and purchase orders wait for a busy manager |
| **Product** | Stock table, reorder form, purchase order card and KPI dashboard, shown right in the chat |
| **Workflow** | Manager approval with reminders and late-delivery tracking, on Cloudflare Workflows |
| **Release** | GitHub Actions pipeline: tests, staging, smoke test, my approval, then production |

---

## 🛡️ AI Cybersecurity

AI agents act with real permissions, so I put the controls in the server and never rely on the prompt alone. The full write-up is in my **[MCP server threat model](https://github.com/Mohsinraza23/learn-mcp/blob/main/step-16-security-hardening/SECURITY.md)**: 13 ranked risks, each with its defence and the tests that cover it.

| Threat | Defence I build |
|:---|:---|
| **Prompt injection** | Changes that can't be undone wait for a person's confirmation |
| **Data leaking between companies** | PostgreSQL row-level security, with the company taken only from the verified token |
| **Stolen or misused tokens** | Signature, issuer, audience and expiry checked on every request |
| **Over-powerful agents** | OAuth scopes per tool, plus a role check |
| **Abuse and runaway cost** | Rate limits per user and strict input validation |
| **"Who did what?"** | Append-only audit log |

---

## 💼 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📦 Stockroom Inventory</h3>
      <p>Multi-tenant MCP app for stock and purchase orders in Claude and ChatGPT.</p>
      <p><b>TypeScript • MCP • Cloudflare Workers • Neon Postgres</b></p>
      <p><a href="https://github.com/Mohsinraza23/learn-mcp/tree/main/step-21-capstone-mcp-app">View code</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>🤖 AI Employee Dashboard</h3>
      <p>Control room for a personal AI employee: email, WhatsApp, social posts and finance, with human approval.</p>
      <p><b>Next.js • TypeScript • MCP • Claude Code</b></p>
      <p><a href="https://github.com/Mohsinraza23/ai-employee-dashboard">View code</a> • <a href="https://ai-employee-dashboard-nine.vercel.app/">Live demo</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🚚 DispatchDOS</h3>
      <p>Bulk carrier checks for freight dispatchers, using public FMCSA data, with AI-assisted search.</p>
      <p><b>Python • Streamlit • Playwright • Groq</b></p>
      <p><a href="https://github.com/Mohsinraza23/dispatch_Dos">View code</a> • <a href="https://dispatch-dos.vercel.app/">Website</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>🧾 Auditly</h3>
      <p>Front end of a bank reconciliation platform for audit firms, with role-based access and an audit trail.</p>
      <p><b>Next.js • TypeScript • Tailwind CSS</b></p>
      <p><a href="https://github.com/Mohsinraza23/Audit-Ai">View code</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎬 Faceless Shorts</h3>
      <p>Open-source Claude skill that makes narrated short videos fully in code, with a free local voice.</p>
      <p><b>JavaScript • Python • Claude Skills</b></p>
      <p><a href="https://github.com/Mohsinraza23/faceless-shorts">View code</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>🧭 Free AI Tools Router</h3>
      <p>Open-source agent skill that picks the right free AI tool and hands work over when a limit runs out.</p>
      <p><b>Agent Skills • Python</b></p>
      <p><a href="https://github.com/Mohsinraza23/free-ai-stack">View code</a></p>
    </td>
  </tr>
</table>

---

## 🧰 Tech Arsenal

<div align="center">

### AI and Agentic Systems
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-302b63?style=for-the-badge)
![Claude](https://img.shields.io/badge/Anthropic_Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LlamaIndex](https://img.shields.io/badge/LlamaIndex-000000?style=for-the-badge)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge)

### AI Security
![OAuth](https://img.shields.io/badge/OAuth_2-A855F7?style=for-the-badge)
![Row-Level Security](https://img.shields.io/badge/Row--Level_Security-7B2FBE?style=for-the-badge)
![Threat Modelling](https://img.shields.io/badge/Threat_Modelling-B91C1C?style=for-the-badge)
![Prompt Injection Defence](https://img.shields.io/badge/Prompt_Injection_Defence-B91C1C?style=for-the-badge)
![Audit Logging](https://img.shields.io/badge/Audit_Logging-302b63?style=for-the-badge)

### Full Stack
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0EA5E9?style=for-the-badge&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=shadcnui&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Neon](https://img.shields.io/badge/Neon-00E5BF?style=for-the-badge)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

### Deployment
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

---

## 🎓 Education and Teaching

| Where | What |
|:---|:---|
| **NED University**, Karachi | BSCS, Bachelor of Science in Computer Science |
| **PIAIC** | Agentic AI Level 1 Developer, January 2026 |
| **Panaversity** | OpenClaw with General Agents, July 2026 |
| **GIAIC** | Governor's Initiative for AI & Computing, student and mentor |
| **Panaversity bootcamp** | Instructor, *Put AI Workers to Work* |

---

## 🎥 Latest on YouTube

| Video | Length |
|:---|:---:|
| [Build Your First MCP Server with Claude](https://www.youtube.com/watch?v=6Ys6KtjN7cA) | 59 min |
| [Designing Good MCP Tools with Claude](https://www.youtube.com/watch?v=QslgiGtwORM) | 47 min |
| [MCP Resources and Prompts, Deployed to Cloudflare](https://www.youtube.com/watch?v=1znAED4cCWs) | 24 min |
| [Build an AI Voice Agent with ElevenLabs and n8n](https://www.youtube.com/watch?v=ul7vPX0tHIc) | 36 min |

[![Subscribe](https://img.shields.io/badge/Subscribe-Code_with_Mohsin-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@CodewithMohsin1)

---

## 📊 GitHub Analytics

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=mohsinraza23&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&border_radius=10&rank_icon=github" alt="GitHub stats"/>
<img width="49%" src="https://streak-stats.demolab.com/?user=mohsinraza23&theme=tokyonight&hide_border=true&border_radius=10" alt="GitHub streak"/>

<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mohsinraza23&layout=compact&theme=tokyonight&hide_border=true&langs_count=8&border_radius=10" alt="Top languages"/>

</div>

---

## 🎯 Roadmap

| Status | Goal |
|:---|:---|
| ✅ Done | Master agentic AI and multi-agent systems |
| ✅ Done | Deploy a multi-tenant MCP app to production |
| 🔄 In progress | Prepare for the Claude Certified Developer: Foundations exam (CCDV-F) |
| 🔄 In progress | Contribute to 10+ open-source AI projects |
| 🔄 In progress | Launch an AI SaaS product from Karachi |
| 🔄 In progress | Mentor 100+ GIAIC and PIAIC students |
| 🔜 Next | Speak at a tech conference in Pakistan |
| 🔜 Next | Build Pakistan's first open-source AI agent framework |

---

## 🤝 Let's Work Together

<div align="center">

**Have a business problem that AI should be solving? Let's talk.**

[![Email](https://img.shields.io/badge/Email-mohsinraza2248@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mohsinraza2248@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/mohsin-raza-a514392b6/)

[![X](https://img.shields.io/badge/X-raza75828-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/raza75828)
[![Instagram](https://img.shields.io/badge/Instagram-mohsinraza3541-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/mohsinraza3541/)
[![Facebook](https://img.shields.io/badge/Facebook-Mohsin_Raza-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/mohsin.raza.166438)

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:0f0c29,50:302b63,100:24243e" alt="" width="100%"/>

</div>
