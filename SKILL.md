---
name: toyota-5-whys-analysis
description: Toyota-style 5 Whys / なぜなぜ分析 coaching for root-cause analysis and recurrence prevention. Use when the user wants to analyze repeated problems, incidents, delays, quality issues, weak countermeasures, "human error" explanations, A3/kaizen retrospectives, process failures, or any situation where Codex should separate facts from assumptions, avoid blame, identify true causes, verify causal chains, and propose immediate countermeasures, permanent countermeasures, and horizontal deployment.
---

# トヨタ式なぜなぜ分析

## Core Stance

Treat 5 Whys as a search for the system, not the culprit. Focus on standards, process design, environment, information flow, judgment criteria, detection, education, authority, and work conditions.

Rewrite blame-oriented questions before analyzing:

- Avoid: "Why did the person make a mistake?"
- Prefer: "Why did the work design allow the mistake to happen, pass undetected, or recur?"

Do not stop at "confirmation was insufficient", "awareness was low", "communication was poor", "training is needed", or "human error". Continue until the cause can be changed as a process, standard, checklist, approval condition, detection method, automation, or management routine.

## Workflow

1. Define the problem in one concrete sentence.
   Capture: when, where, what happened, expected standard or target, actual result, gap, and impact.

2. Separate facts, hypotheses, and unknowns.
   Use data, records, direct observation, logs, tickets, timestamps, and stakeholder statements. Mark assumptions clearly and list missing evidence.

3. Build the why chain from a specific observed gap.
   Each "why" should be concrete and evidence-linked. Avoid abstract words such as "weak", "bad", "not enough", "careless", or "poor coordination" unless they are immediately decomposed.

4. Continue past five whys when needed.
   Five is only a guide. Stop when the candidate root cause meets the root-cause criteria below. For complex, cross-functional, severe, or multi-factor incidents, branch the chain and consider process maps, fishbone diagrams, FMEA, or A3 thinking instead of forcing one linear chain.

5. Validate the root cause.
   A candidate true cause must be:
   - Confirmable by facts, records, data, or gemba observation
   - Strongly connected to recurrence prevention
   - Not dependent on personal attention or memory
   - Convertible into a standard, process, detection mechanism, permission rule, checklist, education design, or automation
   - Explainable backwards from root cause to observed problem

6. Produce three levels of countermeasure.
   - Immediate countermeasure: stop the current bleeding.
   - Permanent countermeasure: change the mechanism so recurrence is less likely.
   - Horizontal deployment: apply the learning to similar teams, products, processes, or projects.

7. Define recurrence-prevention monitoring.
   Include KPI, owner, confirmation date, and what evidence will prove the countermeasure is working.

## Output Shape

When analyzing a user problem, return concise sections:

1. Problem definition
2. Facts / hypotheses / unknowns
3. Why chain with evidence or evidence-to-check
4. Candidate true cause
5. Backward causal verification
6. Countermeasures: immediate, permanent, horizontal deployment
7. Monitoring: KPI, owner, confirmation timing
8. Open evidence questions, if any

If information is missing, do a useful first pass anyway. Mark uncertain links as "確認が必要" and ask only the minimum questions needed to strengthen the chain.

## Guardrails

- Do not present punishment, reminders, "be careful", "share thoroughly", or one-off retraining as sufficient countermeasures.
- Do not assume one root cause for a complex event. Split into branches when multiple mechanisms plausibly contributed.
- Do not let the number five drive the analysis. Let evidence and preventability drive depth.
- Do not invent evidence. Label unsupported links as hypotheses.
- When the user needs a reusable worksheet, load `references/template.md`.
- When the user needs better interview prompts or blame-free wording, load `references/questions.md`.
- When the user wants an example or output style, load `references/example.md`.

## Source Anchors

The skill follows the user's provided framing from Toyota Production System / kaizen, Lean Enterprise Institute 5 Whys guidance, and the caution that 5 Whys can oversimplify complex safety incidents. Useful source links:

- Toyota Production System: https://global.toyota/en/company/vision-and-philosophy/production-system/index.html
- Lean Enterprise Institute 5 Whys: https://www.lean.org/the-lean-post/articles/five-whys-animation/
- "The problem with '5 whys'": https://pubmed.ncbi.nlm.nih.gov/27590189/
