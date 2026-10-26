# Arcanea Sovereign Handover: Org Migration, Legal Alignment & Cross-Agent Verification

> **Date:** 10 October 2026  
> **Status:** READY FOR PEER VERIFICATION (Santa Method)  
> **Origin Harness:** Antigravity (Gemini)  
> **Target Harnesses:** Codex, Claude Code, Grok Build, Hermes, Cursor  
> **Estate SSOT:** `C:/Users/frank/starlight/repos`  

---

## 1. Executive Context & Session Milestones

In this session, Antigravity established the sovereign architectural and operational standard for the Arcanea Omniverse:

1. **Sovereign Gateway Decoupled**:
   - Replaced single-harness alias hijacking of `arcanea`.
   - Implemented `scripts/arcanea-gateway.ps1` as the native Sovereign Gateway and TUI Dispatcher.
2. **Master Architecture & Security Suite**:
   - Committed PRD, ARD, SDLC, and Omni-Dimensional Red/Blue Team Framework in `arcanea-ecosystem/docs/` (`c6dfc24`).
   - Grounded the Ten Gates into an anti-cringe, rigorous **Cognitive & Architectural Taxonomy**.
3. **Estate Constellation Audit & Readme Elevation**:
   - Audited 14 Arcanea repositories across `starlight/repos`.
   - Elevated master `arcanea-ecosystem/README.md` (`2ec0b74`) and public `arcanea/README.md` (`3662814`).
   - Reconciled `arcanea-academy` git divergence onto `origin/main` (`de7a890`).
4. **Org Migration & Pricing Analysis**:
   - Formulated zero-friction migration strategy for transferring repositories from `frankxai` to `Arcanea-Labs` and `Starlight-Intelligence`.

---

## 2. Legal Architecture: Dutch Eenmanszaak SSOT

The legal entity operating this estate is Frank's **Dutch Eenmanszaak** (sole proprietorship registered with the Dutch Chamber of Commerce / KvK), operating under three registered trade names:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ ✦ DUTCH EENMANSZAAK (KvK Registration)                                      │
├─────────────────────────┬───────────────────────┬───────────────────────────┤
│ Registered Trade Name   │ GitHub Organization   │ Operational Domain        │
├─────────────────────────┼───────────────────────┼───────────────────────────┤
│ Starlight Intelligence  │ Starlight-Intelligence│ Intelligence OS, Swarms   │
│ Arcanea                 │ Arcanea-Labs          │ Creative Multiverse, Apps │
│ Arcanea Records         │ Arcanea-Labs (Media)  │ Music, Stems, Audiovisual │
├─────────────────────────┼───────────────────────┼───────────────────────────┤
│ FrankX (Personal/Trade) │ frankxai              │ Founder, Ops Hub, Essays  │
└─────────────────────────┴───────────────────────┴───────────────────────────┘
```

---

## 3. Financial & Quota Architecture ($0/mo Org Overhead)

### A. Zero Duplicate Subscriptions
* **GitHub Pro**: Frank retains his personal GitHub Pro ($4/mo) on `frankxai`.
* **GitHub Free for Organizations**: Both `Arcanea-Labs` and `Starlight-Intelligence` stay on the **GitHub Free** tier ($0/mo). Do **not** upgrade to GitHub Team ($4/user/mo).
* **What is Included for $0/mo**:
  * Unlimited public and private repositories.
  * Unlimited team members/collaborators.
  * Unlimited free GitHub Actions minutes on public repositories.
  * 2,000 free GitHub Actions minutes per month on private repositories.
  * Native branch protection, issue tracking, and GitHub Projects.

### B. GitHub Copilot Works Everywhere
* GitHub Copilot Individual ($10/mo or via personal seat on `frankxai`) **functions across all repositories in all organizations**.
* IDE extensions (VS Code, JetBrains, Cursor) authenticate to Frank's personal account and inspect the active workspace locally. Copilot does not require an organization-level business license.

### C. Quota Traps Neutralized
* **Private Actions CI Trap**: Set the Organization **Spending Limit to $0** in GitHub billing settings. This prevents surprise pay-as-you-go billing if private CI runs long.
* **Git LFS Trap**: Never commit model weights or heavy video renders to Git LFS ($5/50GB). Route all generated assets to **Cloudflare R2** (zero egress fees, 10 GB free).

---

## 4. Agent Connectivity & Multi-Harness Coordination

### A. Zero Authentication Friction
* Frank's personal account `frankxai` is already confirmed as an active **Admin/Owner** in `Arcanea-Labs` (`state: "active"`, `role: "admin"`).
* All local coding agents (Claude Code, Antigravity, Codex, Hermes, Grok, Cursor) use the local `gh` CLI credentials or Git Credential Manager authenticated as `frankxai`.
* Consequently, all agents inherit **full administrative read, write, and push rights** to every repository in `Arcanea-Labs` and `Starlight-Intelligence` without generating new PATs or bot accounts.

### B. Automatic Git Redirects
* GitHub creates **permanent automatic HTTP and SSH redirects** upon repository transfer.
* Existing local checkouts and worktrees will continue to run `git fetch`, `git pull`, and `git push` seamlessly without immediate reconfiguration.

---

## 5. Peer Review Instructions (The Santa Method Convergence)

To any peer agent (Codex, Claude Code, Grok Build, Hermes) reviewing this slice:

### Phase 1: Verify Governance & Specs
1. Inspect `arcanea-ecosystem/docs/ARD-ARCANEA-SOVEREIGN-ARCHITECTURE.md` and `arcanea-ecosystem/docs/SECURITY-RED-BLUE-TEAM-FRAMEWORK.md`.
2. Confirm strict compliance with the **10 October 2026** standard:
   - Swiss typographic luxury, dark obsidian surfaces, zero-slop.
   - Local-first privacy shield; EU AI Act C2PA provenance enforcement.
   - Provider failover on Cloudflare AI Gateway (Anthropic → Vertex AI → DeepSeek → Groq).

### Phase 2: Verify Active Sibling Work
1. **`arcanea-orchestrator/packages/router`**: Verify Codex's Hono edge router worker (9/9 tests passing). Ensure provider failover and metered token billing middleware adhere to ARD Section 3.
2. **`arcanea-studio/app/flows`**: Verify Codex's infinite node canvas (4/4 tests passing). Confirm React Flow / WebGPU integration.
3. **`arcanea-claw/engine/provenance.py`**: Verify C2PA metadata stamping pipeline.

### Phase 3: Execute Repo Transfers When Approved by Frank
```powershell
# Archive legacy stub
gh repo archive frankxai/arcanea-platform --yes

# Transfer active creative repos to Arcanea-Labs
gh repo rename Arcanea-Labs/arcanea-studio --repo frankxai/arcanea-studio --yes
gh repo rename Arcanea-Labs/arcanea-orchestrator --repo frankxai/arcanea-orchestrator --yes
gh repo rename Arcanea-Labs/arcanea-claw --repo frankxai/arcanea-claw --yes
gh repo rename Arcanea-Labs/arcanea-agent-skills --repo frankxai/arcanea-agent-skills --yes
gh repo rename Arcanea-Labs/arcanea-onchain --repo frankxai/arcanea-onchain --yes

# Transfer control plane to Starlight-Intelligence
gh repo rename Starlight-Intelligence/Starlight-Intelligence-System --repo frankxai/Starlight-Intelligence-System --yes
```

---

## 6. Closing Statement

All strategy artifacts are persisted in the Antigravity Brain and synced to `agentic-ops-hub`:
* Ledger: `agentic-ops-hub/ops/OPS-LEDGER.md`
* Session: `agentic-ops-hub/ops/sessions/2026-10-10.md`
* Next Prompts: `agentic-ops-hub/ops/NEXT-PROMPTS.md`
