<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2600&pause=900&color=22C55E&center=true&vCenter=true&width=700&lines=%24+whoami;rahul+goala+%E2%80%94+backend+%26+full-stack+engineer;I+build+systems+that+explain+their+own+failures." alt="$ whoami — rahul goala" />

**Backend and full-stack engineer. I like the part of the system that runs at 3 a.m. and has to explain itself when it breaks.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-rahul--goala-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/rahul-goala-7ba260249/)
[![Email](https://img.shields.io/badge/Email-rahulgoala082%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:rahulgoala082@gmail.com)
[![LeetCode](https://img.shields.io/badge/LeetCode-unsolved__eqn-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://leetcode.com/unsolved_eqn)
![Open to work](https://img.shields.io/badge/status-open%20to%20SDE%20roles-22C55E?style=flat-square)

</div>

---

```yaml
$ kubectl get engineer rahul-goala -o yaml

apiVersion: people/v1
kind: Engineer
metadata:
  name: rahul-goala
  location: Silchar, Assam, India
spec:
  role: Software Engineer — SDE / Backend / Full-stack
  education: B.E. Computer Science & Engineering, Chandigarh University (2022–2026)
  focus:
    - backend systems & APIs
    - platform / SRE tooling on Kubernetes
    - AI agents that ask before they act
  currently:
    building: KubeMedic — an AI on-call copilot for Kubernetes
    learning: [system design (HLD + LLD), React Native]
status:
  publications: 1        # ICCSC 2026
  openToWork: true
```

---

## 🚨 Featured work

### KubeMedic — AI on-call copilot for Kubernetes
<!-- TODO: replace with the real repo URL -->
[**repo →**](https://github.com/J1NX-82/kubemedic) &nbsp;·&nbsp; `Claude` `MCP` `Next.js` `Kubernetes` `Terraform` `Argo CD`

When something breaks, KubeMedic gets paged first. It pulls metrics, logs, pod events and deploy diffs through a custom MCP server and writes a root-cause report with the evidence attached. It can propose a rollback, scale or restart, but nothing touches the cluster until a human approves it, and every action is audit-logged.

| Median time to root cause | Correct root causes (chaos benchmark) | Unsafe actions |
| :---: | :---: | :---: |
| **48 s** | **16 / 20** | **0** |

- Next.js dashboard that streams the agent's reasoning live while it investigates
- k3s cluster provisioned with Terraform, observed with Prometheus, Loki and Grafana, deployed via Argo CD
- 20-scenario chaos benchmark runs in GitHub Actions, so every change is scored before it merges

### ConstructBill Pro — multi-tenant billing SaaS for construction
<!-- TODO: replace with the real repo / live demo URL -->
[**repo →**](https://github.com/J1NX-82/constructbill-pro) &nbsp;·&nbsp; `TypeScript` `React` `Fastify` `PostgreSQL` `Clerk` `Cloudflare R2`

Replaces the spreadsheets construction firms use for BOQs, measurement books, RA bills and site operations.

- Multi-tenant with Clerk role-based access, row-level locking for concurrent edits, and server-side pagination
- Validated file uploads to R2; OpenAI-powered Excel import that maps messy sheets into structured data
- One-click CPWD-format Excel and PDF exports; CI/CD to Vercel (frontend) and Railway (API)

### 📄 Adaptive Trust Engines: Real-Time Fraud Detection — *accepted at ICCSC 2026*
Co-authored. Proposes **ACTSA**, an adaptive trust-scoring algorithm that combines behavioural biometrics with contextual signals to catch authentication fraud in real time. Adaptive thresholds cut false positives, and it beat three published methods on accuracy.

---

## 🛠 What I build with

**Shipped in the projects above**

<img src="https://skillicons.dev/icons?i=ts,react,nextjs,nodejs,postgres,docker,kubernetes,terraform,prometheus,grafana,githubactions,vercel&perline=12" alt="TypeScript, React, Next.js, Node.js, PostgreSQL, Docker, Kubernetes, Terraform, Prometheus, Grafana, GitHub Actions, Vercel" />

<sub>also: Fastify · Clerk · Cloudflare R2 · Argo CD · Loki · k3s · MCP · Claude / OpenAI APIs</sub>

**Also comfortable with**

<img src="https://skillicons.dev/icons?i=cpp,java,py,js,mongodb,express,django,mysql,git&perline=12" alt="C++, Java, Python, JavaScript, MongoDB, Express, Django, MySQL, Git" />

---

## 🏅 Also

- 🥉 2nd runner-up, Project Exhibition — CU Tech Fest
- 🎓 NPTEL: Machine Learning (85%) · Cloud Computing (83%)
- 🧑‍💻 Full-stack (MERN) industrial training, Chandigarh University — built a role-based task manager as the capstone

<div align="center">
<sub>If you're hiring for backend, platform or full-stack roles, I'd love to talk → <a href="mailto:rahulgoala082@gmail.com">rahulgoala082@gmail.com</a></sub>
</div>
