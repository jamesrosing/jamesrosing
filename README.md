<h1 align="center">James H. Rosing, MD, FACS</h1>

<p align="center">
<strong>Plastic surgeon. I design, build, and test safeguards for clinical AI.</strong><br>
Newport Beach, California
</p>

<p align="center">
<a href="https://www.linkedin.com/in/allure-md-james-rosing/">LinkedIn</a> ·
<a href="https://scholar.google.com/citations?user=V3IzcHsAAAAJ">Google Scholar</a> ·
<a href="https://orcid.org/0009-0009-0911-1915">ORCID</a> ·
<a href="mailto:jamesrosing@gmail.com">Email</a>
</p>

---

I am a practicing plastic surgeon, certified by the American Board of Plastic Surgery, and I have run an independent multi-specialty practice since 2011. Since 2024 I have built healthcare software on Claude.

One question runs through the work: when may a person act on what an AI says about a patient? My answer is a written rule and a check that enforces it. A claim needs evidence that can be re-checked against its source. Without that evidence, the system refuses and a physician decides. The component that writes an answer never certifies it.

## Start here

These three are public. You can read all of them and run the code.

### [LITMUS](https://github.com/jamesrosing/litmus): the rule

A protocol for when an AI-generated claim may be acted on. It separates evidence that points at a source from evidence that re-runs the underlying query, test, or computation. It refuses by default, and it sends claims that are important but cannot be verified to a human, with the evidence laid out. The repository also states [what LITMUS is not](https://github.com/jamesrosing/litmus#what-litmus-is-not).

Papers: [The Admissible Set](https://doi.org/10.5281/zenodo.21227402) · [System Architecture](https://doi.org/10.5281/zenodo.21227855)

### [Your procedure is denied](https://github.com/jamesrosing/your-procedure-is-denied): the rule, measured

A benchmark of 50 synthetic insurance denials. Three Meta models draft the physician's appeal from the chart, and a deterministic gate checks every sentence against the record. Built for the Meta Global AI Developer Hackathon, October 26 to November 4, 2026.

- **What held.** The gate caught 8,602 of 8,602 injected hard corruptions (wrong numbers, dates, codes, sides, and quotes). Agreement with the grading key was 44 to 50 of 50 in each of nine runs.
- **What did not.** One draft passed on a case the chart did not support: every quoted word was real, and the criterion was still not met. The gate caught none of 2,382 changes that flipped a negation or swapped a pronoun.
- **A failure I found and fixed.** The phrase "right back to baseline" in a note let an invented right-shoulder finding pass. The [ledger](https://github.com/jamesrosing/your-procedure-is-denied/blob/main/NEW-WORK.md) records the error, the fix, and the tests.

[Live replay](https://demo.hemeehr.com) · [Preprint](https://doi.org/10.5281/zenodo.24000088)

### [tebra-mcp-server](https://github.com/jamesrosing/tebra-mcp-server): the connection to a real practice

An open-source MCP server that connects the Tebra practice-management system to AI agents, with 47 tools for scheduling, billing, and clinical data. [npm](https://www.npmjs.com/package/tebra-mcp-server)

## Private systems

The code for these is private. The links go to public descriptions.

| System | What it does |
|:--|:--|
| **writ** | Drafts insurance appeals from the payer's own written policy. A separate gate checks each citation word for word and blocks what it cannot verify. [Public record](https://github.com/jamesrosing/litmus/blob/main/verticals/01-writ-citation-verification.md) |
| **CHART** | A versioned index of US medical coverage policy: about 47,000 source documents and 786,000 criteria, each tied to the exact passage it came from. When sources conflict, it returns the conflict. The [technical disclosure](https://chart.hemeehr.com/disclosure) gives the smaller counts of September 2026. |
| **heme** | An electronic health record for independent practices, in use at my own practice. An AI agent cannot sign a note. |
| **FAL** | Patient messaging and appointment booking on the Claude Agent SDK, in production at my practice. SMS opt-out is enforced at the point of sending. |

**On the writ result.** In a retrospective replay against 193 known claim outcomes, 19 of the 21 claims writ chose to argue had been paid (90.5 percent, July 2026). Read it with its limits: one practice, one category of Medicare claims (lesion destruction), claim states rebuilt from final records, unknown outcomes excluded, and 21 claims. It is not a prospective result and not a promise. A preregistered follow-on test at the same practice then failed for lack of eligible claims, and [that negative result is on record](https://github.com/jamesrosing/litmus/blob/main/verticals/01-writ-citation-verification.md).

## Writing

| | |
|:--|:--|
| [The Other Side of the Room](papers/the-other-side-of-the-room/the-other-side-of-the-room.md) | Roommates, health leave, and the case for inclusive university policy. *Journal of American College Health*, 2026, accepted, in press. |
| [Fail-closed verification of model-drafted claim-denial appeals](https://doi.org/10.5281/zenodo.24000088) | The 50-case benchmark. Zenodo preprint, 2026, not peer reviewed. |
| [Litmus: The Admissible Set](https://doi.org/10.5281/zenodo.21227402) | The argument for verification before action. Zenodo preprint, 2026, not peer reviewed. |
| [Litmus: System Architecture](https://doi.org/10.5281/zenodo.21227855) | The system that the argument implies. Zenodo preprint, 2026, not peer reviewed. |
| [Four-Loop Convergence](papers/four-loop-convergence/four-loop-convergence.md) | A speculative essay on why feedback systems settle in about four passes. Not peer reviewed. |

Earlier clinical research, including a randomized controlled trial and a systematic review, is on [Google Scholar](https://scholar.google.com/citations?user=V3IzcHsAAAAJ).

## Other public tools

- [zenoti-mcp-server](https://github.com/tacit-code/zenoti-mcp-server): an MCP server for the Zenoti spa and clinic platform. [npm](https://www.npmjs.com/package/zenoti-mcp-server)
- [indexer](https://github.com/tacit-code/indexer): a code indexer that prepares a codebase for an AI assistant. [npm](https://www.npmjs.com/package/indexer-ai)

I work mainly in TypeScript and Python, and I build with Claude Code.
