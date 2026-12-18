### Julian Gilbert-Roberts

**AI-First Software Developer & Principal Systems Architect**  
Sunshine Beach, QLD, Australia | [irrigatingintelligence.com](https://irrigatingintelligence.com) | [LinkedIn](https://www.linkedin.com/in/julian-g-roberts)

I build production full-stack platforms, deterministic cloud workflows, and agentic engineering systems that teams actually ship with.

---

#### Engineering Principles
- **Deterministic code first:** keep parsing, validation, and reconciliation in ordinary tested code; use LLMs only where unstructured reasoning genuinely adds value.
- **Revert-proofed verification:** a test that still passes when the fix is removed proves nothing.
- **Measured on real data:** seed realistic production-shaped data and verify before/after states rather than relying on static code reading.

---

#### Recent Production Work
- **Enterprise Modernisation & Agentic QA (Education Horizons Group):** Consolidated 8 Vue applications into a single npm-workspaces monorepo, expanded a legacy test harness from 49 to 787 revert-proofed assertions, and shipped an adopted AI-first ticket delivery pipeline with mandatory human approval gates.
- **Cloud-Native Accounting Automation (Evergent):** Architected tenant-isolated Microsoft Azure App Service workflows enforcing 22 deterministic correctness passes prior to publication.
- **Open-Source Tooling ([revert-proof](https://github.com/SgtClickClack/revert-proof)):** Zero-dependency TypeScript CLI and CI gate that uses an isolated `git worktree` to prove new tests actually fail when the production fix is reverted.
- **Irrigating Intelligence ([irrigatingintelligence.com](https://irrigatingintelligence.com)):** Built an Australian supplier ABN/GST/TPAR checker (`/abn-checker`), 15 production B2B/AI REST APIs, a hosted 16-tool MCP server, and a verified n8n community node.

---

#### Core Stack
- **Languages:** TypeScript, Python, JavaScript, SQL, Java (J2EE), PHP, Dart
- **Web & APIs:** Next.js, React, Vue, FastAPI, Node.js, OpenAPI, MCP Servers
- **Data & Cloud:** PostgreSQL, IBM DB2, Microsoft Azure, AWS (EKS), Docker, Vercel, GitHub Actions
- **Testing & Automation:** Playwright, pytest, n8n, deterministic evaluation harnesses
