# Project Delivery Pipeline — Full Guide

Every project follows these 7 phases. No skipping. Each phase has **inputs**, **tasks**, **outputs**, and a **gate** — you don't move forward until the gate is passed.

---

## Phase 1: DISCOVER (1–3 days)

> **Goal:** Understand what the client actually needs, not just what they say they want.

### Inputs
- Client inquiry (email, call, referral)

### Tasks

- [ ] **Discovery call** (30–60 min) — Ask these questions:
  - What problem are you trying to solve?
  - What does success look like for you?
  - Who are the end users?
  - What's your timeline and budget range?
  - What tools/systems do you already use?
  - Have you tried solving this before? What happened?
  - Who makes the final decision on this project?

- [ ] **Research** (after the call):
  - Look at their current systems/website/workflows
  - Identify similar projects you've done or studied
  - Note technical risks or unknowns
  - Check feasibility of what they're asking for

- [ ] **Write a Discovery Summary** — 1-page document:
  - Problem statement (in your words)
  - Key requirements (what they need)
  - Constraints (budget, timeline, existing systems)
  - Initial thoughts on approach
  - Open questions

### Outputs
- Discovery Summary document
- Decision: pursue or pass

### Gate
> **Client confirms:** "Yes, you understand our problem correctly."
> If they correct you, update the summary and confirm again.

---

## Phase 2: DEFINE (2–5 days)

> **Goal:** Lock down exactly what you're building, what it costs, and when it ships.

### Inputs
- Approved Discovery Summary

### Tasks

- [ ] **Break down requirements** into concrete deliverables:
  - List every feature/automation/page
  - Mark each as: MVP (must-have) vs. Phase 2 (nice-to-have)
  - Be ruthless — if it's not critical for launch, it's Phase 2

- [ ] **Estimate effort** for each deliverable:
  - Use T-shirt sizing: S (< 1 day), M (1–3 days), L (3–5 days), XL (1–2 weeks)
  - Add 30% buffer to your total — things always take longer
  - If anything is XL, break it into smaller pieces

- [ ] **Write the Project Proposal** (use [template](./templates/PROPOSAL-TEMPLATE.md)):
  - Scope: exactly what's included (and what's NOT)
  - Timeline: milestone dates
  - Cost: fixed price or hourly with cap
  - Payment terms: e.g., 30% upfront, 40% at MVP, 30% at handoff
  - Change process: how scope changes are handled
  - What you need from the client (access, content, feedback timelines)

- [ ] **Define communication plan:**
  - How often do you update the client? (weekly is standard)
  - What channel? (Email, Slack, WhatsApp — pick ONE primary)
  - What's the feedback turnaround expectation? (48 hours is reasonable)

### Outputs
- Signed project proposal / agreement
- Project timeline with milestones
- Communication plan

### Gate
> **Client signs the proposal.** No signature = no work starts. Period.
> This protects both you and the client.

---

## Phase 3: DESIGN (3–7 days)

> **Goal:** Plan the architecture and validate the approach before writing production code.

### Inputs
- Signed proposal
- Requirements list

### Tasks

- [ ] **Technical Architecture:**
  - Choose tech stack (see [Tech Stack Guide](./TECH-STACK.md))
  - Draw system diagram (even a rough sketch — boxes and arrows)
  - Identify integrations (APIs, databases, third-party services)
  - Plan data flow: what goes where
  - Identify what needs API keys, credentials, accounts

- [ ] **For Web Projects — UI/UX:**
  - Wireframes (low-fidelity is fine — Figma, paper, or whiteboard)
  - Page/screen list
  - User flow: step-by-step what the user does
  - Mobile responsiveness plan

- [ ] **For Automation Projects:**
  - Workflow diagram (trigger → steps → output)
  - Error handling plan: what happens when step X fails?
  - Data mapping: input fields → output fields
  - Schedule/trigger definition

- [ ] **For AI Projects:**
  - Model selection and justification
  - Prompt engineering plan
  - Input/output format definition
  - Fallback behavior when AI gives bad output
  - Cost estimation (API calls, tokens)

- [ ] **Set up project infrastructure:**
  - Create GitHub repo (private)
  - Set up project structure / boilerplate
  - Configure environment variables (.env.example, never commit secrets)
  - Set up basic CI if needed (GitHub Actions)

- [ ] **Build a Proof of Concept (if needed):**
  - Only for high-risk or unfamiliar tech
  - Time-boxed: max 1–2 days
  - Goal: prove the hard part works, not build the whole thing

- [ ] **Client review of design:**
  - Walk them through wireframes / workflow diagrams
  - Confirm the approach makes sense to them
  - Get sign-off before building

### Outputs
- Technical architecture document / diagram
- Wireframes or workflow diagrams
- GitHub repo with project skeleton
- Proof of concept (if applicable)

### Gate
> **Client approves the design.** They've seen wireframes/diagrams and said "yes, build this."
> You're confident in the technical approach.

---

## Phase 4: BUILD (1–6 weeks, depends on scope)

> **Goal:** Build the thing. In small, demonstrable increments.

### Inputs
- Approved design
- Set up project repo

### Tasks

- [ ] **Break work into weekly sprints:**
  - Each sprint = 1 week
  - Each sprint has a clear goal and deliverable
  - Example Sprint Plan:
    - Sprint 1: Core backend / main automation flow
    - Sprint 2: Frontend / UI / integration
    - Sprint 3: Polish, edge cases, error handling

- [ ] **Daily development workflow:**
  ```
  1. Pull latest code
  2. Pick the highest-priority task
  3. Write the code
  4. Test it locally
  5. Commit with a clear message
  6. Push to feature branch
  7. Repeat
  ```

- [ ] **Git workflow:**
  - `main` — production-ready code only
  - `dev` — integration branch
  - `feature/xyz` — one branch per feature
  - Merge feature → dev → main
  - Never push directly to main

- [ ] **Weekly client update:**
  - What was completed this week
  - Quick demo (screen recording or live call)
  - What's planned for next week
  - Any blockers or decisions needed

- [ ] **Track progress:**
  - Use GitHub Issues or a simple Notion/Trello board
  - Three columns: To Do | In Progress | Done
  - Move tasks as you work

### Code Quality Rules

```
1. Write clean, readable code — you'll maintain this later
2. Use environment variables for ALL secrets and config
3. Handle errors gracefully — never let the app crash silently
4. Comment the WHY, not the WHAT (code shows what, comments show why)
5. Keep functions small — if it's > 50 lines, break it up
6. Test the happy path AND the failure path
7. Never hardcode URLs, keys, or environment-specific values
```

### Outputs
- Working software, deployed to staging/preview
- Weekly progress updates sent to client
- Updated task board

### Gate
> **All MVP features work.** You can demo the complete happy path end-to-end.
> No known critical bugs.

---

## Phase 5: VALIDATE (3–7 days)

> **Goal:** Make sure it actually works — for real users, not just on your machine.

### Inputs
- Feature-complete MVP on staging

### Tasks

- [ ] **Your own testing:**
  - Test every feature manually — go through every user flow
  - Test on different browsers (Chrome, Safari, Firefox minimum)
  - Test on mobile if it's a web app
  - Test with bad/missing/unexpected input
  - Test error scenarios: what if the API is down? What if the user enters garbage?
  - Test edge cases: empty states, long text, special characters

- [ ] **Client UAT (User Acceptance Testing):**
  - Give the client access to staging
  - Provide a simple test script: "Try doing X, Y, Z and tell me if anything breaks"
  - Set a deadline for feedback (5 business days is standard)
  - Track all feedback in one place (GitHub Issues or a shared doc)

- [ ] **Fix feedback in priority order:**
  - P0 (Critical): App crashes, data loss, security issue → fix immediately
  - P1 (Major): Feature doesn't work as expected → fix before launch
  - P2 (Minor): Cosmetic issues, typos → fix before launch if time allows
  - P3 (Nice-to-have): Enhancement requests → log for Phase 2

- [ ] **Performance check:**
  - Page load time < 3 seconds
  - API responses < 2 seconds
  - Automation runs complete within expected time
  - No memory leaks or runaway processes

- [ ] **Security check:**
  - No secrets in code or git history
  - Authentication works (if applicable)
  - Input validation on all forms
  - HTTPS everywhere
  - CORS configured properly
  - SQL injection / XSS protections in place

### Outputs
- Bug-free (or known-bugs-documented) application
- Client sign-off on UAT
- Security checklist completed

### Gate
> **Client says: "This is ready to go live."**
> All P0 and P1 issues are resolved.

---

## Phase 6: HANDOFF (2–5 days)

> **Goal:** Deploy to production and give the client everything they need to use it.

### Inputs
- Client-approved, tested application

### Tasks

- [ ] **Production deployment:**
  - Set up production environment (VPS, Vercel, cloud provider)
  - Configure domain and SSL
  - Set up environment variables in production
  - Deploy the application
  - Verify everything works in production (test again!)

- [ ] **Monitoring & alerts:**
  - Set up uptime monitoring (UptimeRobot — free tier is fine)
  - Set up error tracking (Sentry free tier, or at minimum email alerts)
  - Configure automated backups if there's a database

- [ ] **Documentation** (use [template](./templates/HANDOFF-TEMPLATE.md)):
  - How to use the system (user guide — keep it simple, screenshots help)
  - How to access admin/backend
  - Login credentials (shared securely, not in email)
  - What's automated vs what needs human input
  - Known limitations
  - Emergency contact (you)

- [ ] **Knowledge transfer:**
  - 30-minute walkthrough call with the client
  - Record the call (with permission) so they can rewatch
  - Answer any questions

- [ ] **Final invoice:**
  - Send remaining balance invoice
  - Confirm payment terms

### Outputs
- Live production application
- Documentation / user guide
- Monitoring configured
- Final invoice sent

### Gate
> **Client confirms: "We're using it and it works."**
> Final payment received.

---

## Phase 7: GROW (Ongoing)

> **Goal:** Maintain, improve, and expand based on real-world usage.

### Inputs
- Live application
- Real user feedback

### Tasks

- [ ] **Support period** (define in proposal — typically 30 days):
  - Fix bugs that appear in production
  - Answer client questions
  - Minor tweaks and adjustments

- [ ] **Collect feedback:**
  - How are users actually using it?
  - What's confusing? What's missing?
  - What broke that you didn't expect?

- [ ] **Plan Phase 2 (if applicable):**
  - Review the "nice-to-have" features from Phase 2 backlog
  - Prioritize based on real user feedback
  - Propose a Phase 2 scope and cost
  - Repeat from Phase 2 (DEFINE) for new work

- [ ] **Maintenance agreement (optional but recommended):**
  - Monthly retainer for ongoing support
  - Includes: bug fixes, minor updates, monitoring
  - Does not include: new features (those are new projects)

### Outputs
- Stable, maintained application
- Phase 2 proposal (if continuing)
- Maintenance agreement (if applicable)

### Gate
> **Project is either:**
> - Handed off with maintenance agreement, or
> - Completed and closed with documentation

---

## When Things Go Wrong

| Problem | Solution |
|---|---|
| Client keeps changing requirements | Point to signed proposal. New requests = change order with new cost/timeline |
| You're stuck on a technical problem | Time-box to 2 hours. Then: ask online, use AI, or pivot approach. Don't spin. |
| Client goes silent / no feedback | Send 3 follow-ups over 2 weeks. After that, pause project and send formal notice |
| Project is taking way longer than estimated | Communicate early. Propose: cut scope, extend timeline, or increase budget. Never just silently overrun. |
| Client wants to skip testing | Refuse politely. "Testing protects your investment. A bug in production costs 10x more to fix." |
| You made a mistake / broke something | Own it immediately. Fix it. Don't hide it. Clients respect honesty. |

---

## Time Investment Per Phase (Typical Small Project)

```
Discover:  ██░░░░░░░░░░░░░░░░░░  5%   (1–3 days)
Define:    ███░░░░░░░░░░░░░░░░░░  10%  (2–5 days)
Design:    ████░░░░░░░░░░░░░░░░░  15%  (3–7 days)
Build:     ██████████░░░░░░░░░░░  40%  (1–6 weeks)
Validate:  ████░░░░░░░░░░░░░░░░░  15%  (3–7 days)
Handoff:   ███░░░░░░░░░░░░░░░░░░  10%  (2–5 days)
Grow:      ██░░░░░░░░░░░░░░░░░░░  5%   (ongoing)
```

> **Rule of thumb:** If the Build phase is 4 weeks, your total project is ~7–8 weeks end-to-end.
