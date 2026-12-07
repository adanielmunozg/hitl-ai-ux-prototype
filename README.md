# Human-in-the-Loop (HITL) AI Structured Capture — Interactive UX Prototype

> An interactive, zero-dependency UX prototype exploring trust, explainability, and error-prevention patterns for AI-assisted data extraction in enterprise B2B SaaS workflows.

🔗 **[Launch Live Interactive Demo](https://adaniemunozg.github.io/hitl-ai-ux-prototype/)**  
*(Tip: Toggle the **UX Rationale** button in the top bar to inspect the design decisions behind each interaction pattern.)*

---

## 🎯 The UX Problem

In high-stakes enterprise workflows, blind AI auto-fill creates a dangerous trade-off: **speed vs. accountability**. When users cannot verify where an AI-generated value came from—or when low-confidence predictions look identical to reliable ones—trust erodes and costly data errors slip into production.

This prototype explores a **Human-in-the-Loop (HITL)** pattern designed to accelerate structured data capture while keeping the user firmly in control.

---

## ✨ Key UX & Interaction Patterns Demonstrated

1. **Source-to-Field Traceability**  
   Hovering or focusing on any extracted field highlights the exact supporting quote in the source transcript, reducing cognitive load during verification.
2. **Confidence Thresholds & Visual Triage**  
   Extracted values are categorized into clear visual tiers (*High ≥90%*, *Medium 70–89%*, and *Needs Review <70%*) so users know immediately where to direct their attention.
3. **Selective Batch Verification**  
   Users can batch-approve only high-confidence fields in a single action—eliminating repetitive clicks without encouraging blind approval of ambiguous data.
4. **Low-Confidence Guardrails**  
   Submission is intentionally gated until fields below the 70% confidence threshold are explicitly reviewed or edited by a human.
5. **Manual vs. AI-Assisted Comparison**  
   Switch between Manual and AI-Assisted modes across three fictional B2B scenarios (*Client Discovery*, *Vendor SLA Review*, and *Usability Testing*) to evaluate workflow friction.
6. **Audit Trail & Impact Summary**  
   Upon submission, a transparent audit log records which fields were AI-assisted, human-edited, or manually verified, alongside estimated time saved.
7. **Built-in "UX Rationale" Mode**  
   A toggleable annotation layer directly inside the UI explains the usability heuristics and interaction principles behind key components.

---

## 🛠️ Prototyping Approach & Tech Stack

* **Stack:** Vanilla HTML5, CSS3, and JavaScript (single-file architecture, zero external dependencies).
* **Workflow:** Built using an AI-assisted rapid prototyping workflow to move directly from interaction concepts to testable, browser-native artifacts suitable for stakeholder alignment and usability testing.

---

## 🚀 Run Locally

No build step or package manager required:

```bash
git clone [https://github.com/adaniemunozg/hitl-ai-ux-prototype.git](https://github.com/adaniemunozg/hitl-ai-ux-prototype.git)
cd hitl-ai-ux-prototype
open index.html

🔒 NDA & Data Disclaimer
All scenarios, transcripts, company names, and metrics in this prototype are 100% fictional and created exclusively for public UX interaction design demonstration.
👤 Author
Daniel Muñoz — Senior / Staff UX & Product Designer
🌐 Portfolio: danielmunozg.com
💼 LinkedIn: https://www.linkedin.com/in/danielmunozg/
