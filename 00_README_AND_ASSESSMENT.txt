DFR — RECOVERED PROMPTS AND HERMES SESSION EVIDENCE
Recovered on 25 November 2026. Local evidence only; no GitHub publication performed.

WHAT WAS ACTUALLY FOUND
1. The initial knowledge-base request survives as an original user message:
   Session 20260803_180611_c95733, title ISO20022 AML Documentation Request,
   backup message 796. Full recovered text: 06_ORIGINAL_KNOWLEDGE_BASE_REQUEST.txt.
   It asks for extensive ISO documentation, AML relevance, and an agent-readable
   knowledge base to reduce hallucinations. It is an instruction, not proof of completeness.
2. The main DFR construction session is 20260813_151334_8eef56,
   title DFR Project Kit Recon. Its August 15 backup preserves earlier user messages
   that are replaced by compaction summaries in the current database.
   Message 10710 explicitly says to execute and review, refer to the ISO knowledge
   base, trace the work, and explain every decision.
   Message 11013 requests a standardized provider table and CORE/CONDITIONAL/SECONDARY.
   Messages 12082 and 12090 then require repeated structures and avoiding data loss.
   Message 12193 includes the full manager prompt; 12290 repeats it.
3. simone.md is the manager's Golden Layer design prompt, not the entire execution history.
   It requests entities/grain, ER diagram, dictionary, DDL, and source-target mapping;
   it explicitly requires SCD2, an ordered agent chain, and cover-payment linkage.
   The original is archived unchanged in 01_SIMONE_ARCHIVED_PROMPT.txt.
4. INITIAL_PROMPT.md is a pipeline PLAN, despite its filename. It describes knowledge
   extraction, concept mapping, scoring, validation and BA calibration. Its own text
   says some planned layers do not exist in that checkout. Do not say every planned
   agent or phase was executed merely because this file describes it.
5. Current session 20260811_083612_c2939ca4 (Active Sessions List) later contains
   MT-to-MX work. The title is misleading; it is not the original DFR design thread.
   Current child sessions 20260901_092214_b0015a and 20260901_092214_4b85b8
   contain delegated MX PDF/join and evidence/completion instructions respectively.
6. Session 20260817_233554_758c9f contains requests to analyse the ISO/DFR repo.
   Session 20260908_085644_54d60fbe is a DFR8 folder search, not the original prompt.

IS THE PASTED HERMES TEXT GOOD?
Useful as historical background and a guide to sources, NOT as the original prompt.
It begins with a generated context-compaction wrapper. Recorded statements such as
'CREATED', 'VERIFIED', 'complete' and 'zero blank rationales' remain historical claims
unless independently checked against artifacts. A filled rationale is not evidence
that the mapping or business decision is correct.
It mixes a September 1 state, earlier DFR releases, and MT-to-MX work. Its MT920 scope
and workbook counts must not be presented as the later V8 scope or counts.
Its useful ideas are source-grounded lineage, explicit evidence/statuses, and human review.
The no-hallucination objective must be described as risk reduction, not a guarantee.

KNOWN LIMITS THAT MATTER WHEN PRESENTING THE METHOD
The later DFR7 extractor audit found a depth cap that omitted 7,616 inventory rows.
Only 51 were restored in the review workbook; 7,565 remained absent at the V8 handover.
The original source extraction pipeline was not regenerated. Thus '100% coverage'
against the old inventory is not 100% coverage of the complete ISO source trees.
This prompt recovery does not re-audit or certify the model, mappings or earlier scripts.
The manager prompt's suggested UETR-based uniqueness is also not a safe universal
identity rule: separate direct and cover instructions may share a UETR.

SUGGESTED ANSWER TO THE BAs
We used several instructions, not one prompt. The manager prompt specified the
payment data model and deliverables. We supplemented it with ISO knowledge-base
instructions and iterative requests to explain selection decisions, retain source
paths, review repeated structures, and prepare expert review materials. We have
recovered the original messages and archived prompt. These describe the requested
method; the expert review and artifact checks determine whether it was implemented
correctly. We do not claim that using a dictionary eliminates AI errors.

EVIDENCE FILES
01: archived manager prompt, unchanged.
02: pipeline plan snapshot, unchanged; not an executed-run certificate.
03: recovered user instructions with exact session/message IDs, deduplicated.
04: matching session metadata from both read-only databases; indirect hits included.
05: source paths and SHA-256 hashes, including compared simone.md copies.
06: initial knowledge-base request, original user message.
07: manager prompt as pasted, with the user's surrounding instructions.
No credentials, application authentication files, or unrelated whole sessions exported.

VERIFIED PROMPT COMPARISON
All four simone.md copies have identical SHA-256 hashes.
The complete archived prompt is contained in Hermes backup message 12193,
after normalizing whitespace and Markdown emphasis/code formatting.
The message also contains surrounding user instructions, including a historical
preference for Parquet structures. That preference is not the later DFR7 no-list design.
