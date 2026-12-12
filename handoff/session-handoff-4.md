# Session Handoff Summary 4: IFRS 18 Assignment (Saher Distributors Limited)

## 1. What is required

ICAP *Agentic AI for Business*, Graded Assignment 1 (v1.3): three outputs, made in order, for the fictional PSX-listed company Saher Distributors Limited (year end 30 June).

| Order | Output | Status |
|---|---|---|
| 1 | Paper for the CFO (`paper/ifrs18-paper.md` and `.docx`) | **Finished and committed** |
| 2 | Manual for the finance team (`manual/ifrs18-transition-manual.md` and `.docx`) | **Finished and committed** |
| 3 | Deck for the audit committee (`.pptx`) | **Next. Not started** |

**The deck (assignment brief, p. 8):** about 12 to 18 slides for an audit committee meeting of about 20 minutes. It should cover what is changing and when, the effect on Saher's numbers, the decisions the committee must take, the risks and the next steps. Claude builds it directly as .pptx from the final paper and manual (p. 4), with a short source line on slides that state facts (p. 12). The deck must agree with the paper and the manual.

**The deck's four-part brief has not been written yet.** I will write it and give it before Claude starts. It must name `paper/ifrs18-paper.md` and `manual/ifrs18-transition-manual.md` as the files the deck must agree with.

My four-part brief for the manual, which the deck must also agree with, is below in full. (The paper's brief is in full in `handoff/session-handoff-3.md`.)

---

Four-Part Brief for Objective 2: Manual

**Outcome**

Create a practical implementation manual that enables Saher Distributors Limited's finance team to transition from IAS 1 to IFRS 18. The manual should provide clear procedures, templates, mapping tables, checklists, and guidance for preparing IFRS 18-compliant financial statements and disclosures.

Done when: A finance manager can follow the manual and complete the IFRS 18 transition, including comparative restatement, revised cash flow presentation, quarterly reporting updates, and required disclosures, without referring to additional instructions.

**Context**

Audience: Saher's finance team.

Purpose: To provide operational guidance for implementing IFRS 18 while ensuring consistency with the analysis and conclusions presented in the IFRS 18 paper prepared for the CFO.

Sources Priority:

1. IFRS 18 standard and official IFRS Foundation publications.
2. SECP notification/S.R.O. adopting IFRS 18 in Pakistan.
3. ICAP publications and guidance.
4. Reputable professional guidance (Big Four firms and accounting bodies) when primary sources are silent.

The manual must agree with the paper regarding transition dates, restated figures, EBITDA implications, loan covenant analysis, and management-defined performance measures.

**Format**

File name: `manual/ifrs18-transition-manual.md`

Length: 3,000-4,500 words.

Structure:

1. Executive Overview
2. IFRS 18 Transition Timetable
3. Applicability to Saher Distributors Limited
4. Statement of Profit or Loss Mapping Table
5. Restatement of Comparative Year
6. New Required Subtotals and Categories
7. Management-Defined Performance Measures (MDPMs)
8. Cash Flow Statement Changes
9. Quarterly Reporting Implications (IAS 34)
10. New Notes and Disclosure Requirements
11. Internal Controls and Review Procedures
12. Implementation Checklist
13. Glossary
14. Sources and References
15. Items Not Verified

Citations: Every statement relating to IFRS 18, IAS 7, ICAP, or SECP must include a citation with paragraph or page reference.

**Constraints**

- Cite an accessible source for every IFRS 18, IAS 7, ICAP, and SECP statement.
- Never invent sources, quotations, S.R.O. numbers, dates, or paragraph references.
- If a source cannot be verified, clearly state the limitation.
- Use only the facts and figures provided for Saher Distributors Limited.
- Label any illustrative example as "Illustrative."
- Ensure all calculations reconcile to the original financial information.
- Maintain consistency with the completed paper.
- Use clear, procedural language suitable for finance staff.
- Include practical implementation steps rather than theoretical discussion alone.

**Pass-or-Fail Checks**

1. Transition timetable is included.
2. Every Saher line item is mapped to an IFRS 18 category.
3. Comparative-year restatement is fully worked through.
4. Cash flow classification changes are explained.
5. Quarterly reporting impacts are addressed.
6. Checklist and glossary are included.
7. Figures match those used in the paper.
8. Every IFRS 18, IAS 7, ICAP, and SECP fact has a citation.
9. No unverified source, paragraph number, or S.R.O. reference appears in the manual.

**Graded Areas**

1. Technical Accuracy (10/10): Every IFRS 18 requirement is correctly explained and supported by source citations.
2. Practical Usability (10/10): Finance staff can apply the manual directly without needing additional instructions.
3. Consistency with the Paper (10/10): All figures, terminology, and conclusions align perfectly with the paper.
4. Completeness (10/10): Includes all required components: timetable, mapping table, restatement steps, disclosures, cash flow changes, quarterly reporting changes, checklist, and glossary.
5. Citation Quality (10/10): All technical claims are supported by primary or authoritative sources with page or paragraph references.

---

**My later instructions in the manual chat:** remove para 61 from the exchange-loss row and change "audited disclosure" to a note to the financial statements, in the paper as well; make the paper's Option B wording conditional ("an MPM if used in public communications") to match the manual; keep the single manual .docx (the other file seen was a Word lock file).

## 2. What has been done

**Paper (Output 1):** final at 2,964 words, with the .md and .docx committed. After the manual review, three wording fixes were made, with no figure changes: para 61 was removed (exchange loss now cites B65 only); "audited" became "a note to the financial statements" / "a reconciliation in the notes"; and Option B is now an MPM "if used in public communications".

**Manual (Output 2):** final at 4,473 words, with the .md and .docx committed.

- The four-part brief was given before drafting.
- Draft 1 (5,944 words): round 1 grading found six over-reaching citations and the length over the limit.
- Drafts 2–3: citations fixed and cut to under 4,500; round 2 grading.
- ChatGPT review (20 findings; ChatGPT was not shown Claude's grades): 16 accepted, 3 partly accepted (1/7, 3, 19), 1 rejected (17, the ICAP WPPF/WWF guidance, which could not be located). The result was Draft 4.
- New paragraph checks were made in XRB's NZ IFRS 18 reproduction, because the EU text was blocked by a fetch limit: 82(b), 122, 123(a), B119–B122, IAS 33 73B–73C (p. 112) and IAS 34 16A(m) (p. 114). They are recorded in `research/research-note.md` section 12.
- Both .docx files were built with pandoc using the earlier paper .docx as the style reference, then checked as rendered pages.

**Key figures (Rs million; identical in the paper and the manual):**

- Profit: operating profit 1,845 → 1,665; profit before financing and income taxes 1,920; profit before tax 1,510 (unchanged); profit 1,060.
- EBITDA and covenant: Option A EBITDA 2,145 → 1,965; covenant cover 5.23x → 4.79x against a 4x minimum (1,640); headroom 505 → 325.
- Cash flow: operating +220, investing +175, financing −395.
- Timing: first IFRS 18 year FY2028 (to 30 June 2028); FY2027 is the comparative; first IFRS 18 quarter ends 30 September 2027.
- Pakistan: SECP S.R.O. 2444(I)/2025, 12 December 2025.

**Commits so far (latest first):** "Chat history manual", "Final paper and manual MD and docx", "Manual draft 4", "Manual draft 3", "Final paper", and earlier paper versions.

## 3. Latest grades

**Manual, final (after the ChatGPT review and paper alignment). All 9 pass-or-fail checks pass.**

| Graded area | Round 1 | Round 2 | After ChatGPT | Final |
|---|---|---|---|---|
| Technical accuracy | 8.5 | 9.5 | 9.5 | 9.5 |
| Practical usability | 9.0 | 9.5 | 9.5 | 9.5 |
| Consistency with the paper | 10 | 10 | 9.5 | 10 |
| Completeness | 10 | 10 | 10 | 10 |
| Citation quality | 8.5 | 9.5 | 9.5 | 9.5 |

Why the 9.5s are not 10:

- **Technical accuracy and citation quality:** some pinpoints were checked in the NZ reproduction, not the EU text, and the IAS 28 eligibility point relies on KPMG (secondary).
- **Practical usability:** the para 83 split of depreciation (280) and employee benefits (1,150) by function needs ledger data the brief does not give.

**Paper, final:** technical accuracy 10, application to Saher 9.5, financial analysis 10, recommendations 9.5, clarity 9.5. All 22 checks pass.

**Open point:** I have not yet written in the chat that I accept the manual's 9.5 gaps, as rubric criterion 4 asks. I should do so in the new chat.

## 4. What is left

1. Accept the manual's 9.5 gaps in writing (see section 3).
2. **Deck:** write and give the deck's four-part brief first (naming the paper and the manual as the files to agree with, with source lines on factual slides).
3. Claude builds the deck as `.pptx` directly from the final paper and manual. The assignment does not require a ChatGPT review for the deck.
4. Rounds of grading towards 9.5, with Claude's final grades for the deck.
5. Open the .pptx and check it, then commit and push.
6. **Finish:** share every chat used (the paper chat, the manual chat and the deck chat) with "Anyone with the link", sharing each after its last message. Submit my name, email, the repository link and the chat links.

## 5. Where the documents are

Connected folder: `C:\Users\saad bin muhammad\Desktop\IFRS-18-Transition-Assignment`

- `paper/ifrs18-paper.md`: the FINAL paper. **Read this.** The deck must use the same figures, terms and recommendations.
- `manual/ifrs18-transition-manual.md`: the FINAL manual. **Read this.** It holds the timetable, checklist, judgements and controls the deck draws on.
- `research/research-note.md`: verified sources and pinpoints, including section 11 (paper checks and S.R.O. details) and section 12 (manual checks after the ChatGPT review).
- `handoff/session-handoff-4.md`: this summary.
- `handoff/session-handoff-3.md`: earlier summary; it contains the paper's four-part brief in full.
- `handoff/session-handoff-1.md`, `handoff/session-handoff-2.md`: earlier summaries, out of date, for history only.
- `paper/ifrs18-paper.docx`, `manual/ifrs18-transition-manual.docx`: Word versions matching the .md files. No need to read them.
- `chat-history/chat-history-paper.pdf`, `chat-history/chat-history-manual.pdf`: backup records of the two chats. No need to read them.
- `README.md`: repository readme.
- The assignment brief PDF (`Assignment_1.pdf`) is **not** in the folder. Attach it again in the new chat (pages 5–8 hold the company data and the scope of each output; p. 12 covers citations).

Read the files listed above, then tell me in three lines where we are before you continue.
