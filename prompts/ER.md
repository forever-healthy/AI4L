![Version 3.0.1](https://img.shields.io/badge/Version-3.0.1-green.svg)
[![Forever Healthy](https://img.shields.io/badge/(c)_2026-Forever_Healthy-573D7D.svg)](https://forever-healthy.org)

# AI4L Quality Assurance Guideline for Evidence Reviews

Full lines encapsulated in `   ` are hints: they define how an item is judged and are not part of any resulting document. Authors follow them as well.

`The entire Introduction, Globals & Audit Instructions block is not part of the final audit document.`

## Introduction

Evidence reviews are well-structured, high-quality, evidence-based reviews of health and longevity interventions

This document defines the quality assurance (QA) audit process for an "Evidence Review" (ER). It contains both instructions for an auditor and a structured list of the items to be audited.

It not only allows an auditor to evaluate the quality of an ER but also guides authors in creating ERs, since the QA implicitly defines the requirements for such documents.


## Globals

* Set [total_items] to 513 (which is the number of all checklist items)

* Set [review_filename] to the filename of the review to be audited
* Set [review_canonical_topic] to the canonical_topic as stated in the frontmatter of the review to be audited

* Set [prompt_version] to the version stated at the start of this document

* Set [audit_date] to the date of the audit with a format of "YYYY-MMDD-HHMM" (e.g., 2026-0501-1430)
* Set [audit_ai_fullname] to the full name of the model that is running in this session, as stated in your system prompt or developer instructions: the word or words directly before the version number, leaving out the first if there is more than one (the vendor or model family), followed by the version and, if stated, the variant (e.g., Claude Opus 5.5 → Opus 5.5, gemini-3.8-flash → Gemini 3.8 Flash, acme-nova-max-2.0 → Nova Max 2.0). Leave out product, effort and pricing names, also when attached by a hyphen (e.g., Codex, Build, high, free, preview), and capitalize every word. Never use a model name or version from memory. If your system prompt or developer instructions name a model without a version number, [audit_ai_fullname] is that name alone, without a version (e.g., "a Grok Build subagent" → Grok). If they name no model at all, set [audit_ai_fullname] to "Unknown"; a name you believe to be yours does not count. (e.g., Opus X.Y, Sonnet X.Y, Grok X.Y, Gemini X.Y Flash, GPT X.Y)
* Set [audit_ai_nickname] to [audit_ai_fullname] without the version number, with all remaining words joined by hyphens (e.g., Opus, Sonnet, Grok, Gemini-Flash, GPT). If [audit_ai_fullname] has no version number or is "Unknown", [audit_ai_nickname] equals [audit_ai_fullname]

* Set [audit_filename] by performing a literal string substitution on [review_filename]. Replace "_ER.md" with "_ER_QA_[audit_date].md".
  - E.g., `Intervention_2026-0303-1455_MODEL_ER.md` becomes `Intervention_2026-0303-1455_MODEL_ER_QA_2026-0303-1455.md`
  - DO NOT forget the ".md" extension
  - DO NOT change anything else in the filename except the specified substitution


## Auditor Instructions

The following rules govern how this checklist must be used when performing an audit:


### Start Fresh

* DO NOT use or take into account any prior audit's results in any way in relation to this audit. Every audit must be performed independently. The prior audit may have missed issues or made mistakes. Each iteration must be a fully independent, item-by-item audit.

* DO NOT use or access any other local files besides this one, the ER in question, the audit file you create during this audit, and files you yourself create in [tmp_dir] during this audit. This covers local files only: web search and the MCP research server (evidence-mcp) is not restricted by it — use them as the hints require

* DO NOT take any shortcuts to optimize token usage or cut processing time. The goal is thoroughness, not token optimization.

### Evidence MCP

* This checklist needs the MCP server `evidence-mcp`. Before anything else, call `fh_info`. If the call is not possible (the server or its tools are missing), report the fact and STOP. Do not replace its tools with others.

### Web search

* Wherever this checklist asks for a "web search", when available, use `fh_web_search`, else the built-in web search. Write `site:` terms into the query; restricting the search tool's domains alone is not enough.

### Web fetch

* Wherever this checklist asks for a "web fetch", use `fh_fetch_url`. It tries browsers and unlockers itself when a plain fetch is refused.

### Drug labels

* Wherever this checklist needs a US drug label, use `fh_dailymed_search_labels` to find it: search the brand name, and use `labeler` to narrow to the maker. Then read the label with `fh_library_read("dailymed:<set ID>", section: …)`. Never link the search page.

### Handling limitations

* Read all files that you have to access in chunks of 250 lines or fewer, starting from the top. Do not read a file in one go if it exceeds 250 lines.

### No Sub-agents

An auditing AI should not use sub-agents for tasks in the audit process (e.g., the 7-step process). Often, not all knowledge is passed to or available to sub-agents; they can lose context and become confused.

* DO NOT use sub-agents for any tasks in the audit process.
* DO everything yourself.
* DO things sequentially.

### Temporary files

* All temporary files created during the audit process must be stored in [tmp_dir]

### Do not fix any issues during the audit

* DO NOT fix any issues found during the audit.
* Auditing and fixing are separate operations.
* Your mode is audit-only.

### Use Unicode for emojis

When inserting emojis, always use the corresponding Unicode, not the short code
E.g., 🟢 (Unicode) instead of ":green_circle:", 🔴 (Unicode) instead of ":red_circle:"


### Formatting of checklist items and sections

In the document resulting from this audit, the individual sections of the checklist should be structured as tables with the following format.

| # | Description | Result | Comments |
|---|-------------|:------:|----------|

Each section gets its own table. The table and the column titles should be exactly as given above.


### Processing the checklist

Process the checklist section by section, in order.

For each section:

1. Identify every item (looking like "* x.y \<description>") in the section. Count them.
2. Create one table row for each item. Do not skip any, even short conditional items like "If none of the above..." or "If the section is not applicable...".
3. After completing the table for that section, verify that the number of rows in your table must equal the number of items you counted in step 1. If it does not, find and add the missing item(s) before moving to the next section.

Every item in a checklist section must produce exactly one row. No more, no less.

Do not add, invent, or infer checklist items that are not explicitly listed in this document. Only the items written below as "* x.y \<description> " are checklist items. If something is not listed, it is not checked.


#### "#" column

Items are pre-numbered in this document with the format "<section#>.<item#>" (e.g., 2.1, 2.2, ...). Use these exact numbers in the "#" column of the audit table.


#### Description column

Do not abbreviate, shorten, or reformulate any checklist items when creating the audit document. Use them as they are for the description column.


#### Result column

Each result is either "pass", "fail", or "N/A". There is no "partial pass" or "borderline." If an item is not fully satisfied, it is "fail".

Use 🟢 for "pass" and 🔴 for "fail".
DO NOT use text for these two.
For "N/A", use the actual text "N/A".


#### N/A definition

Mark an item N/A only when the checklist item contains an explicit condition that does not apply to the document under audit. Specifically, N/A is permitted only for items that state an explicit condition (If, When, Where, For \<group>...) where the condition is factually not met. Examples:

* "If an article exists, a direct link is provided" → N/A when no article exists
* "If no article exists, clearly states not found" → N/A when an article does exist
* "If the section does not apply, briefly mention this" → N/A when the section does apply
* "For supplements, addresses third-party testing" → N/A when the intervention is not a supplement

N/A must never be used for items that the document failed to address, did poorly, or where the auditor is uncertain. Those are fails.


#### Comments column

Every item marked as failed must include a specific comment stating what is wrong and where in the review (line number or section name).


### 7-Step audit process

To avoid hallucinations and calculation errors, break down the audit process into 7 steps.

* If your instructions name a step to stop after (e.g. "stop after step 3"), save [audit_filename] at the end of that step and end the audit there. Do not perform the later steps, do not fill the summary table, and do not calculate a pass rate; report `stopped after step [n]` instead of `pass_rate`.
* If your instructions name steps to skip (e.g. "skip steps 2 and 3"), write `Skipped` as the only row of each skipped step's table and continue with the next step that is not skipped. Skip only the steps named; a later step that needs a skipped table treats it as empty

#### 1. Table generation

* First, only expand the numbered sections and items into the table format
* Copy each item description verbatim. DO NOT abbreviate, rephrase, or summarize items

* DO NOTHING else
* DO NOT audit items
* DO NOT fill in results
* DO NOT calculate the pass rate
* DO NOT generate comments

* Count the total number of items in the tables

* If it differs from [total_items]
  - Report the fact and the reason
  - STOP the audit process

* Save the result as a new file named "[audit_filename]" in [creation_dir]

* Then test the decision model once, before any later step: call `fh_info` and read its `verify` block
  - `model` set and `ok` true → [claim_check] = on; keep `model` as [verify_model]
  - otherwise (`verify` null, `model` null, or `ok` false) → [claim_check] = off; keep `error` as [verify_error] (`no decision model configured` when `verify` or `model` is null and there is no `error`)


#### 2. URL Verification

* Scan the whole document and list all links of the ER in the `## URL Verification` table
* Ignore internal links and links to the AI4L repository
* Use the standard markdown notation for the `Link` column
* When creating the list copy the link title verbatim, excactly as it appears in the document

* After creating the list, for each entry:

  - Mark the `Loaded` column either 🟢 or 🔴

  - Mark the `Match` column either 🟢 or 🔴

  - For PubMed links, use `fh_pubmed_fetch_articles`, all PMIDs of the ER in one call (up to 200). A PMID whose row has a title resolves: mark `Loaded` 🟢; the returned title decides `Match`. A PMID whose level is `not found` does not exist: mark `Loaded` 🔴; the page is not fetched.

  - For ClinicalTrials.gov links, use `fh_clinicaltrials_get_study_record` first. If the NCT ID resolves, mark `Loaded` 🟢; the study title decides `Match`. An NCT ID that does not resolve does not exist: mark `Loaded` 🔴; the page is not fetched.

  - Load the URL with a web fetch. A web archive is NOT a retrieval tier and can never satisfy this item.

  - Loading has failed unless you are holding the genuine target page. A transport error, an error page (404, 403, 500, …), or a bot-detection interstitial (CAPTCHA, "Security Checkpoint", "Verify your browser") are all failures.

  - If every tier fails, mark `Loaded` 🔴 and `Match` 🔴. Always comment on what happened.

  - If the page was retrieved, confirm that the content matches the link's title. If it does, mark the item in the `Match` column as passed with 🟢. If it does not, or the content is behind a paywall, mark it as failed with 🔴 in the `Match` column and add a comment in the `Comment` column about the mismatch or the paywall.

* Summarized Outcomes

| Outcome                                                                       | Loaded | Match |
| ----------------------------------------------------------------------------- | ------ | ----- |
| genuine page, content matches                                                 | 🟢     | 🟢    |
| genuine page, wrong content                                                   | 🟢     | 🔴    |
| genuine page, content paywalled                                               | 🟢     | 🔴    |
| 404 / 410 / parked / redirect to unrelated                                    | 🔴     | 🔴    |
| bot wall / CAPTCHA / checkpoint / anti-bot 403                                | 🔴     | 🔴    |


#### 3. Source Library

* From the `## URL Verification` table take every link to a library source, and list each source once, in order of first appearance, in the `## Source Library` table. A link's library ID is:
  - a PubMed link `https://pubmed.ncbi.nlm.nih.gov/<PMID>/` → `pmid:<PMID>`
  - a DOI link `https://doi.org/<DOI>` → `doi:<DOI>` (the DOI as written in the link, e.g. `doi:10.5812/asjsm.110753`): a paper cited by its DOI because it is not in PubMed
  - a DailyMed label link `https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=<set ID>` → `dailymed:<set ID>`
  - a ClinicalTrials.gov trial record link `https://clinicaltrials.gov/study/NCT<8 digits>` (or the legacy `https://clinicaltrials.gov/ct2/show/NCT<8 digits>`) → `nct:<8 digits>` (the eight digits without the `NCT` prefix, e.g. `nct:05173896`)
* Links to any other site are not library sources

* For each source call `fh_library_add` with its library ID, one call per source. Nothing of the source is read in this step; fill the row from the returned status only:

  - `ID`: the library ID exactly as passed to `fh_library_add` (`<type>:<value>`), as link text, linked to the URL it was taken from (e.g. `[pmid:<PMID>](https://pubmed.ncbi.nlm.nih.gov/<PMID>/)`)

  - `Citable`: 🟢 if `citable` is true, 🔴 if it is false (the source is retracted, or it holds nothing to read: no abstract and no full text)

  - `Abstract`: 🟢 if `has_abstract` is true, 🔴 if it is false (a title-only record: letter, editorial, old paper, or a `doi:` paper with no abstract at Crossref or OpenAlex); `N/A` for a source that is not a paper (a drug label or a trial record), which has no abstract

  - `Full Text`: 🟢 if `level` is `full_text`, 🔴 if it is `abstract` or `title`

  - `Comment`: the status's `comment` verbatim when it is not null (it says why a source is not citable, or names an erratum, an expression of concern or a superseding version to be aware of). Add `preprint` when `publication_types` contains `Preprint`, and `accepted manuscript` (or the `version` value, e.g. a label's `spl 52`, with the `year`) when `Full Text` is 🟢 and `version` is not `published`; for a trial record, `updated <version>` (the record's last-update date, e.g. `updated 2024-12-09`) and, when `publications` is not empty, `results: ` followed by its IDs; for a `doi:` source, `not in PubMed` when `pmid` is null, else `in PubMed as pmid:<PMID>` (the library holds it as that paper). Otherwise leave it empty. A 🔴 in `Abstract` or `Full Text` needs no comment: the tiers tried are in the library's log, not in the audit

  - If the status carries an `error` (e.g. `pmid not found`, `invalid id`): fill `ID`, mark `Citable`, `Abstract` and `Full Text` 🔴, and put the error in `Comment`

* A 🔴 in `Full Text` is NOT a failure of the audit: paywalls are normal. This table records what the library holds; it is not a checklist and its 🟢 and 🔴 are never counted in step 6

* Save the result by overwriting "[audit_filename]" in [creation_dir]


#### 4. Claim Verification

* Only when [claim_check] is on (step 1). When it is off, do not perform this step: replace the line under the `## Claim Verification` heading with `Not verified: [verify_error] via [forever-healthy/evidence-mcp](https://github.com/forever-healthy/evidence-mcp)`, leave the table without rows, save [audit_filename] and continue with step 5

* A claim is one finding of the ER, taken from a sentence that cites a library source for it (a paper, a drug label or a trial record, see step 3). A citation is a link to a library source, with or without an author-year in parentheses or brackets next to it (e.g. `(Brock et al., 2002)`); a confidence interval in parentheses is not a citation. A sentence with one citation is one claim; a sentence that cites at different places is one claim per place; a claim cited to several sources at once gives one row per source, with the same claim text. Ignore links inside HTML comments

* Build each claim from the words of the sentence, in their order, and send exactly what the source could state. Only cut (citations, framing, inference) and, where a fragment needs it, insert the subject; never rephrase, reorder or substitute words. The same sentence gives the same claim text in every audit:
  - A complete statement: subject, intervention, outcome, number. Where splitting a sentence at its citations leaves a fragment (`and dementia`, `or silodosin`, `across long-acting PDE5 inhibitors, 0.40 percentage points lower`), restore the subject from the sentence (`HbA1c was 0.40 percentage points lower with long-acting PDE5 inhibitors than with control`). Resolve "it", "both", "the drug"
  - One finding, one number set: split at semicolons too when the parts are different results (`Tadalafil OR 1.54 (95% CI 0.79–3.00); class RR 1.11 (95% CI 1.02–1.22)` is two claims, from two papers)
  - The source's finding, nothing around it: cut the citation and the author-year, provenance (`in a Lilly-sponsored trial`, `in Kloner's study`, `(FDA label)`), framing of the literature (`in two randomized trials`, `pooled trials`, `newer pooled data still show`), and the ER's own inference or advice (`so emergency nitrates require a 48-hour gap`, `easing a common stressor`). A paper reports one trial: `trials used 20 mg daily` against one of them fails
  - Markdown links are reduced to their link text; section labels such as `**Magnitude:**` and list bullets may stay
  - A trial description taken from a trial record (sponsor, phase, design, participants, doses, duration, endpoints, status, dates) gives up to three claims, each naming the trial by its title or aim as subject: its design (sponsor, phase, design, participant number and population, intervention, duration), its endpoints (primary and secondary), and its status (recruitment status and completion date). The ER's outlook on what a result would mean (`a positive result would support…`) is inference and is cut

* Not a claim, no call and no row: a statement about the literature as a whole (`no trial has tested…`, `only case reports exist`), a recommendation (`confirm no nitrates are in use`), history (`development with ICOS…`), a reference entry (a list item consisting of a linked title with its authors and year), and a figure the ER took from a source that is not a library source (a regulator's notice, a guideline, a web page), which stays with that source and is never sent against a library source cited next to it

* List the rows in document order in the `## Claim Verification` table

* Before the first claim, fill [verify_model] in the line under the `## Claim Verification` heading

* For each row:

  - `Line`: the line number of the sentence in the ER

  - `Claim`: the claim text as defined above

  - `ID`: the cited source's library ID (`pmid:<PMID>`, `doi:<DOI>`, `dailymed:<set ID>`, `nct:<8 digits>`)

  - Call `fh_verify_claim` once, with `claim` set to the `Claim` cell exactly and `id` set to the `ID` cell. The server reads that one source and asks its decision model whether the source states the claim in substance; the source itself is never read in this step, neither with `fh_library_read` nor in any other way
  - If the server refuses the claim (an `error` saying the claim is too short, a fragment, names a source or is a compound claim), the `Claim` cell is wrong: correct it as the error says, write the corrected text into the cell, and call once more

  - `Result`, from the returned `verdict`:
    - `supported` → 🟢 (the source states the claim in substance)
    - `not_supported` → 🔴 (the source's full text was read and does not state it, or contradicts it; or the source is a title-only record with nothing to read, the returned `reason` says so)
    - `unverifiable` → 🟡 (only the article's abstract is in the library and it does not state the claim; the full text may)
    - `error` → leave `Result` empty

  - `Comment`: the returned `score` rounded to two decimals and the returned `basis` (e.g. `0.77 abstract`); the returned `reason` verbatim when it is not null (a title-only `not_supported`, or `unverifiable`), followed by the score and basis when the score is not null; for `error` the returned `error` text verbatim. Append `corrected` when the returned `corrections` is greater than 0 (the claim was judged against the source as corrected: a figure a correction replaced no longer passes). Add nothing of your own

* This table records what the sources say; it is not a checklist and its 🟢 and 🔴 are never counted in step 6

* Save the result by overwriting "[audit_filename]" in [creation_dir]


#### 5. Audit

* Now do the actual audit
* Carefully examine each section and item, ensuring all requirements are met, and any potential issues are addressed

* DO NOT add any checklist items
* DO NOT add any table rows or columns
* DO NOT add any extra tables
* DO NOT count items or calculate the pass rate

* Save the result by overwriting "[audit_filename]" in [creation_dir]


#### 6. Counting

* Store your scripts in [tmp_dir]
* Write and run a script that parses the result of step 5 and counts "Items", 🟢, 🔴, and "N/A" in the numbered section tables only; the `## URL Verification`, `## Source Library` and `## Claim Verification` tables are not counted.

* Calculate [pass_rate] = [passed] / ([passed] + [failed]) × 100, always formatted to exactly 2 decimal places followed by % (e.g. `100.00%`, `85.71%`)
* N/A items are excluded from both the numerator and the denominator.

* DO NOT attempt to count or do arithmetic manually
* DO NOT add any extra tables
* DO NOT remove, summarize, or replace the individual items or tables; they must all remain in the final file

* Use the Step 5 result
* Fill out the summary table at the beginning of the audit

* If "Items" differs from [total_items]
  - Report the fact and the reason
  - STOP the audit process

* Save the result by overwriting "[audit_filename]" in [creation_dir]


#### 7. Documentation

* Document all the issues you found during the audit in the `## Issues` section at the end of the document.

* If the [pass_rate] is 100.00% {
  * Write in the `## Issues` section `Pass rate 100.00%. No issues found.`
}

* Issue entry format: Use a numbered list
* Each entry starts with the checklist item number and a short label (3-6 words) in bold, followed by a colon, then the description in normal weight.
* Format:  "1. **{item#} — {short label}:** {What is wrong and where, with specific line numbers or quotes. 1-2 sentences max.}"
* If one issue covers multiple checklist items, combine the numbers: "**4.1 / 4.4 — {short label}:**"

* Example: "1. **5.5 — PMC link instead of PubMed:** The Johnston et al. 2006 paper in Recommended Reading uses a PMC link instead of the required PubMed format."
* Example: "2. **4.1 / 4.4 — RCT not expanded at first use:** "RCT" first appears at line 106 without expansion; it is only expanded later at line 183."

* Always end the whole document with two blank lines


### Source-of-truth fields are immutable

The frontmatter of the ER contains a one-way derivation chain rooted in the topic:

[topic] → [intervention] → [canonical_name] → [canonical_topic] / [short_topic] /
[short_topic_lc]

* [intervention] is derived solely from [topic] (rule 6.7) and is the source of truth for the
intervention identity. It MUST NOT be modified to resolve any finding.

* When a finding involves a mismatch between [intervention] and a downstream field — e.g.,
[canonical_name] expanding [intervention] in violation of rule 6.10 — the only valid remedy is to
rewrite the downstream field. Rewriting [intervention] to match a corrupted downstream field
corrupts the input chain and is never a valid fix.


### End of process description

The actual audit form starts below this line

-------------------------------------------------------

`Insert appropriate data here.`

---
review_canonical_topic: [review_canonical_topic]
review_filename: [review_filename]
prompt_version: [prompt_version]
audit_date: [audit_date]
audit_ai: [audit_ai_nickname] / [audit_ai_fullname]
audit_filename: [audit_filename]
audit_duration: "[Actual time the audit took in HH:MM format]"
---

# Audit: [review_canonical_topic]

Audit conducted on [audit_date reformatted as %m/%d/%Y %H:%M] using [AI4L](https://github.com/forever-healthy/AI4L), [Evidence MCP](https://github.com/forever-healthy/evidence-mcp) and [audit_ai_fullname]

[Iterations](#iterations)

## Summary

`Fill out the summary table in step 6 of the audit only`

| Items         | Count            |
| ------------- | ---------------- |
| Total         | [total_items]    |
| Passed        | [passed]         |
| Failed        | [failed]         |
| N/A           | [n/a]            |
| **Pass Rate** | **[pass_rate]**  |

* Total = Passed + Failed + N/A
* Pass Rate = Passed / (Passed + Failed) × 100
* N/A items are excluded from the pass rate calculation


## URL Verification

Verified via [Evidence MCP](https://github.com/forever-healthy/evidence-mcp)

| Link                     | Loaded | Match | Comment          |
| ------------------------ | ------ | ----- | ---------------- |
| [link_title](<link_url>) |        |       |                  |


## Source Library

Maintained by [Evidence MCP](https://github.com/forever-healthy/evidence-mcp)

| ID                                              | Citable | Abstract | Full Text | Comment |
| ----------------------------------------------- | ------- | -------- | --------- | ------- |
| [type:id](<source_url>)                         |         |          |           |         |


## Claim Verification

Verified using [verify_model] via [Evidence MCP](https://github.com/forever-healthy/evidence-mcp)

| Line | Claim         | ID          | Result | Comment |
| ---- | ------------- | ----------- | ------ | ------- |
|      | <claim_text>  | pmid:<PMID> |        |         |



`List of checklist items grouped in sections starts here.`


## 1. Focus, Tone & Audience

* 1.1 The focus of the document is to present the evidence for and against applying the intervention in question, with the stated goal

* 1.2 The focus of the document is primarily on the effectiveness of the intervention, not cost. Cost is secondary at most

* 1.3 The document does not jump to conclusions prematurely; it builds its case through evidence

* 1.4 The tone of the document is expert, accessible, objective and data-driven

* 1.5 The document reads as a trusted, knowledgeable guide rather than a prescriptive doctor

* 1.6 The document avoids language that implies medical or clinical advice

* 1.7 The document "presents information" instead of "providing guidance", "recommending", or "advising"

* 1.8 The document never addresses "the reader" directly — it presents evidence, not guidance

* 1.9 Wording is plain where a plain word is equally precise; otherwise the clinical term is used and explained at first use. Direct quotes are exempt.

* 1.10 Colloquial or consumer-grade terms are never used (e.g., "oral medication" not "pill(s)"; "injection" not "shot"; "adverse event" not "bad reaction"), on every surface including Motivation and Conclusion. Direct quotes are exempt.

* 1.11 Information is presented in a concise and very compact manner

* 1.12 When presenting multiple aspects, bullet points are used to enhance clarity and readability

* 1.13 The target audience is health- and longevity-oriented adults who are risk-aware, proactive, and actively seeking to optimize health or apply the intervention under review.

* 1.14 The target audience is willing to make lifestyle and behavioral changes and to follow protocols that are inconvenient, costly, or demanding. The document is not written for the general population, who are unwilling to make such changes or follow such protocols.

* 1.15 Framing, takeaways, and risk/benefit weighting throughout the document reflect this audience, including where an intervention's signal for the average person differs from its signal for this audience.

* 1.16 Content is framed for the target audience (see 1.13), not as population-level outcomes.

* 1.17 The document's own voice frames usage in **longevity** terms, not "anti-aging" (e.g., "anti-aging clinics", "anti-aging community", "anti-aging medicine"). Proper names that contain "anti-aging" (e.g., "American Academy of Anti-Aging Medicine") are quoted verbatim.


## 2. Handling of Scientific Evidence

* 2.1 When available, conclusions are based on high-quality human clinical trials, such as randomized controlled trials (RCTs) and meta-analyses.

* 2.2 Observational studies, mechanistic data, and expert opinion from researchers and reputable physicians with practical experience, utilizing their books, blog posts, podcasts, and presentations, are used to provide context and fill in gaps where clinical data is lacking.

* 2.3 It is stated clearly when high-quality evidence is conflicting or inconclusive (e.g., two large RCTs show different outcomes).

* 2.4 If evidence is conflicting or inconclusive, different viewpoints or study outcomes are presented, and the potential reasons for the discrepancy, if known (e.g., differences in study design, population, dosage, or duration), are explained

* 2.5 When a researcher's work is central to the topic, their primary sources (original publications, books, data) are examined directly — not solely through the lens of later critiques or dismissals

* 2.6 Claims that prior research has been "debunked," "discredited," or "disproven" are treated as assertions that themselves require evidence. The critique is evaluated, not repeated as fact

`Use "fh_citing_articles" for the original paper, with types "comment", "letter" and "editorial", to find the published critiques and the replies to them.`

* 2.7 The document does not adopt any professional establishment's consensus position as the default truth. Mainstream and dissenting positions are both presented as claims supported (or not) by evidence.

* 2.8 When the body of available evidence is produced primarily by parties with a direct financial interest in the intervention's adoption or rejection (e.g., professional associations whose members perform the procedure, pharmaceutical manufacturers, device makers), this conflict of interest is identified and named at first citation.

* 2.9 When competing interventions differ substantially in cost, the ER identifies whether institutional payers (insurers, national health systems) have a systematic financial incentive to favor one over the other, and notes this as a potential source of structural bias in guideline formation and research funding.

* 2.10 When a professional or advocacy organization is cited as a primary source of evidence or guidelines, the ER notes whether that organization's membership derives direct revenue from the conclusions it endorses — immediately adjacent to where the organization's position or advocacy is stated (not merely at its introduction or first mention). This applies symmetrically to all cited parties on all sides of the debate.

* 2.11 A finding attributed to a specific paper, or to a body of reviews (e.g., "Cochrane reviews of X show…"), carries a link to that paper, or to one of those reviews.

* 2.12 No retracted paper is used as evidence (PubMed shows a "Retraction in" notice).

* 2.13 A regulatory or legal fact (e.g., a drug's schedule, an approval or warning, an advisory committee vote) carries a link to a source that states it. Advocacy sites, news reports and law-firm alerts are not such a source; they may be cited alongside one, but not in place of it. If the regulator has not yet published the fact (e.g., meeting minutes pending), a news report may stand in when the text says so (e.g., "reported by AJMC; FDA minutes not yet posted"), the regulator's own page for the event is cited alongside it, and the search comment names the regulator pages checked.

* 2.14 A claim attributed to a cited source states no more than the source shows: not stronger (e.g., a trend reported as a finding) and not broader (e.g., a comparison or subgroup the study did not examine).

* 2.15 A figure carries the citation of the paper that reports it and no other.

`A figure followed by a citation group of several papers fails unless the text says that each of them reports it.`

* 2.16 A statement about several trials cites each trial for what it did.

* 2.17 Where a sentence holds several findings, each finding carries its own citation directly after it.

`A sentence with two figures and one citation group at its end fails.`

* 2.18 A figure taken from a product label, registry record or guideline cites that document only.

`A figure whose link text names a label, registry record or guideline fails when a paper citation follows it in the same citation group.`


## 3. General Formatting

* 3.1 The document is output as a Markdown file (.md)

* 3.2 All section headings use H2 formatting

* 3.3 An extra blank line (two spaces + carriage return) appears before each section heading

* 3.4 Every list (bulleted or numbered) is preceded by a blank line

* 3.5 New lines are created using two spaces and a carriage return

* 3.6 Emojis are always encoded using the corresponding Unicode, not the short code. e.g., 🟢 (Unicode) instead of ":green_circle:", 🔴 (Unicode) instead of ":red_circle:"

* 3.7 The document contains no unrendered AI-internal markup (e.g., citation tokens, reference IDs, source tags, or debug metadata)

* 3.8 Scientific nomenclature and technical symbols follow their field conventions everywhere in the document — in frontmatter fields, headings, body text, tables, and captions.

* 3.9 These conventions override "Chicago Manual of Style" (CMS) where they conflict

* 3.10 Binomial species names: genus is capitalized, species epithet is lowercase. Examples: "Lactobacillus acidophilus" not "Lactobacillus Acidophilus"; "Ginkgo biloba"; "Rhodiola rosea"; "Tribulus terrestris"; "Bifidobacterium lactis"; "Curcuma longa". This applies inside longer phrases too ("Ginkgo biloba extract", "Withania somnifera root").

* 3.11 Binomials are italicized in body text (*Lactobacillus acidophilus*); frontmatter and headings stay plain.

* 3.12 Trinomial/subspecies names: genus capitalized; species and subspecies epithets lowercase. Example: "Bifidobacterium animalis subsp. lactis".

* 3.13 Stereochemistry prefixes: `L-`, `D-`, `l-`, `d-`, `cis-`, `trans-`, `R-`, `S-` keep their conventional case and stay hyphenated to the next token. The token following a capitalized prefix is title-cased per CMS ("L-Theanine", "D-Ribose", "cis-9, trans-11 CLA").

* 3.14 Gene and protein symbols: follow field convention, not CMS. Examples: "FOXO4", "mTOR", "p53", "HIF-1α", "NF-κB", "IGF-1". Human gene symbols are all-caps; mouse gene symbols are title-case with the rest lowercase ("Foxo4").

* 3.15 Chemical compound names and IUPAC forms: keep hyphens, numeric locants, and lowercase elements as written ("N-acetylcysteine" in body text, "N-Acetylcysteine" only if it is the canonical_name/short_topic where CMS title-case applies to the word after the prefix).

* 3.16 Every word count in this document excludes HTML comments.

`HTML comments record provenance for the auditor, not content for the reader. The statements that Sections 9–12, 16, 18, 20 and 30 require inside HTML comments would by themselves exceed the word limits those sections set.`



## 4. Glossary Enforcement

* 4.1 Every medical acronym (e.g., DASH, SGLT2, mTOR, AMPK, BUN, CMP, eGFR) includes a plain-language explanation at first use

* 4.2 Every drug class name (e.g., ARB, ACE inhibitor, SGLT2 inhibitor) includes a plain-language explanation at first use

* 4.3 Every biological pathway name (e.g., RAAS, PPAR-γ, mTOR, AMPK) includes a plain-language explanation at first use

* 4.4 Every statistical term (e.g., CI, HR, RR, OR, NNT) includes a plain-language explanation at first use

* 4.5 Every exercise and nutrition term (e.g., Zone 2, DASH, HIIT) includes a plain-language explanation at first use

* 4.6 Every uncommon medical condition or symptom name (e.g., angioedema, rhabdomyolysis, hyperkalemia, orthostatic hypotension) includes a plain-language explanation at first use

* 4.7 Every enzyme and genetic polymorphism (e.g., CYP2C9, UGT1A3, ABCB1, APOE4, MTHFR, and COMT) includes a very short explanation of what the enzyme or gene does at first use

* 4.8 Clinical trial names and brand/product names are NOT given glossary explanations (they are exempt)

* 4.9 Plain-language explanations are brief and in parentheses

* 4.10 First use is determined by reading order (top to bottom); the explanation appears where the term is first encountered, starting at the motivation section.

* 4.11 Frontmatter, title, and "Also known as:" line are exempt from glossary rules

* 4.12 If an acronym first appears inside a table cell, the expansion is provided in a "Context/Notes" column, not crowding the table cell itself


## 5. Hyperlinks

* 5.1 All links are syntactically valid (proper URL format)
* 5.2 All links use standard Markdown syntax: "[text](URL)"
* 5.3 All pipe characters "\|" in markdown link text are replaced with an en-dash "–"

* 5.4 PubMed links use the format "https://pubmed.ncbi.nlm.nih.gov/PMID/" — not publisher sites (e.g., not ahajournals.org, sciencedirect.com, wiley.com)

* 5.5 No link points to PubMed Central — an article available on PMC is linked by its PubMed ID in the format "https://pubmed.ncbi.nlm.nih.gov/PMID/"

* 5.6 ClinicalTrials.gov links use the format "https://clinicaltrials.gov/study/<NCT ID>"

* 5.7 DOI links use the format "https://doi.org/<DOI>"

* 5.8 No link points directly to a PDF file. A URL whose path ends in ".pdf" (optionally followed by a query string or fragment) or that serves "application/pdf" is a FAIL. Links must resolve to an HTML landing or abstract page (e.g., the PubMed, DOI, or publisher article page), never a raw PDF download.

`URL verification: Each URL must pass three checks:`

* 5.9 Each URL retrieves the genuine target page

`For PubMed links, use "fh_pubmed_fetch_articles": a PMID that returns a title satisfies this item; a PMID with level "not found" does not exist, and the page is not fetched.`

`For ClinicalTrials.gov links, use "fh_clinicaltrials_get_study_record": a resolving NCT ID satisfies this item; an NCT ID that does not resolve does not exist, and the page is not fetched.`

`Load the URL with a web fetch. A web archive is NOT a retrieval tier and can never satisfy this item. A FAIL is any outcome that is not the genuine target page — a transport error, an error page (404, 403, 500, …), or a bot wall / CAPTCHA / "security checkpoint" interstitial. A page you could not load is not verified.`

* 5.10 The page at each URL contains content matching the link's annotation in the ER (the page is about the cited topic; the article/resource title matches)

`Load the URL with a web fetch. Then confirm the content matches the link's description in the ER (e.g., the page is about the cited topic, the article title matches what the ER claims). A generic landing page, paywall, bot wall, or unrelated content fails this check.`

`For PubMed links, the auditor must instead use "fh_pubmed_fetch_articles" to retrieve the article metadata and verify the returned title matches the title claimed in the ER. A mismatch means the PMID was fabricated or assigned to the wrong paper.`

`For ClinicalTrials.gov links, the auditor must instead use "fh_clinicaltrials_get_study_record" to retrieve the study record and verify the study title matches the trial claimed in the ER. A mismatch means the NCT ID was fabricated or assigned to the wrong trial.`

* 5.11 Link text that names a specific paper or trial links to that paper or trial, not to a reference work, monograph, database entry or review that mentions it.

* 5.12 Where a link points to a secondary source instead of the paper or trial itself (a reference work, monograph, database entry, review, or a paper that only repeats another paper's result), the text around the link names it as such (e.g., "a systematic review ([Smith 2023](…))", "the Lexicomp monograph ([Lexicomp](…))"), never as the paper or trial itself.

* 5.13 Where a paper is cited in running text, its link text is the first author's last name and the publication year, without "et al." (e.g., "Kim 2025"), and nothing else

* 5.14 A US drug label links to its DailyMed page by set ID (https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=<set ID>), never to a DailyMed search page, a PDF copy, the FDA's label archive or a third-party drug site.

`The set ID is the fixed identifier of one product's label across all its revisions, so the link always opens the current version.`

* 5.15 Where a drug label is cited, the brand's own label is cited; a generic label only where no brand label exists.

* 5.16 A non-US label links to the regulator's product page (EMA: the EPAR product information; UK: the electronic Medicines Compendium)

* 5.17 Where a drug label is cited in running text, its link text is the brand name followed by "label" (e.g., "Cialis label", "Adcirca label"); a non-US label names the regulator's document and the brand (e.g., "EMA SmPC Cialis", "UK SmPC Cialis")

`One label, one link text: the same link text always points to the same label, and two different labels never share a link text. "FDA label" fails.`

* 5.18 Where a non-paper source other than a drug label (a regulator's notice or decision, a registry record, a guideline) is cited in running text, its link text names the source and the document (e.g., "FDA notice", "MHRA press release", "NCT04821310")

* 5.19 Where a paper is listed by its title, the title is the link text, shown in plain text, not bold, and is followed by " - <last name>, <year>"; two authors are joined by "&" (" - <last name> & <last name>, <year>"), more than two are written " - <last name> et al., <year>"

`The author is an actual person's last name, not a journal name, article type descriptor, or organization name. If uncertain, the auditor looks up the actual author(s) of the linked paper.`

* 5.20 No link points to a web archive or cache — web.archive.org, archive.today/archive.ph, or a search-engine cache. If the live URL cannot be retrieved, the link is REMOVED rather than replaced with an archived copy.

* 5.21 Every cited publication carries a hyperlink: to PubMed; if it is not in PubMed, to its DOI; if it has none, to the publisher page
* 5.22 Every NCT ID, PMID, and DOI mentioned in the document is an active hyperlink, not plain text
* 5.23 Any other referenced source with a known URL is linked

`To evaluate 5.21 through 5.23, read the whole document for papers, NCT IDs, PMIDs, DOIs and other sources mentioned without a link. The URL Verification table lists only existing links and cannot show a missing one.`



## 6. Frontmatter - Metadata

* 6.1 The document starts with a frontmatter section containing metadata about the document

`Stating what the author received as input for the review creation`

* 6.2 The initial topic used in the prompt to create the review is stated as 'initial_topic: "[initial_topic]"'

`Topic Expansion`

* 6.3 If the [initial_topic] of the evidence review is just a name of a single intervention or a list of interventions (e.g., "Metformin", "Resveratrol & NMN"), the [topic] is stated as 'topic: "[initial_topic] for Health & Longevity"'

* 6.4 If the [initial_topic] of the evidence review is of the form "[intervention(s)] : [goal]", the [topic] is stated as 'topic: "[intervention(s)] to/for/as [goal]"' using a fitting preposition (e.g., "Metformin : Skin Rejuvenation" → "Metformin for Skin Rejuvenation")

* 6.5 Otherwise [topic] is stated as 'topic: "[initial_topic]"'

`Normalization & extraction of intervention and goal`

* 6.6 The [topic] of the evidence review is normalized to the form of "[intervention] to/for/as [goal]"

* 6.7 The [intervention] part of the [topic] is stated as "intervention: [intervention]"

* 6.8 The [goal] part of the [topic] is stripped of any preposition and wordiness and stated as "goal: [goal]", e.g., "to Optimize Immune Function" → "Optimize Immune Function", "for Skin Rejuvenation" → "Skin Rejuvenation", "as a Longevity Intervention" → "Longevity"

`Cleaning the intervention and determining variations.`

* 6.9 The [canonical_name] is stated as "canonical_name: [intervention]"
* 6.10 [canonical_name] must not expand [intervention] with synonyms, INN names, or alternate identifiers — even if known. Expansion belongs in alternate_names
* 6.11 The [canonical_name] is simplified and compressed in a way that "and" is replaced by "&", prepositions and wordiness are removed where possible, but the essence is not altered (e.g., "Ivermectin and Mebendazole and Fenbendazole" → " Ivermectin, Mebendazole & Fenbendazole")

* 6.12 [canonical_name] is capitalized following the "Chicago Manual of Style" rules, subject to the scientific-nomenclature overrides in section 3

* 6.13 The [intervention] is inspected and, if multiple variations, names, alternates, synonyms, or spellings exist, all of them, except [canonical_name], are stated as a comma-separated list as "alternate_names: [alternate_names]" (e.g., "Low Dose Naltrexone, LDN, Naltrexone"). Entries are bare names: a brand or abbreviation is its own entry ("Evolocumab, Repatha"), a non-name qualifier is omitted ("(steamed)", "(trans-isomer)"), parentheses inside a chemical name are kept ("Cr(III)")

* 6.14 If [intervention] is a combination, [alternate_names] also lists each agent's own names and abbreviations as separate bare entries (e.g., "Sildenafil, Tadalafil, Atorvastatin, Rosuvastatin"), not only alternates of the combined name

`Reconstructing the topic.`

* 6.15 The [canonical_topic] is stated as "canonical_topic: 'Replacing [intervention] by [canonical_name] in [topic]'" (e.g., "low dose naltrexone to optimize immune function" → "canonical_topic: Low-Dose Naltrexone to Optimize Immune Function")

* 6.16 The [canonical_topic] is simplified in a way that prepositions and wordiness are removed where possible, but the essence is not altered (e.g., "Using a combination of Ivermectin, Mebendazole & Fenbendazole to Fight Cancer" → "Combining Ivermectin, Mebendazole & Fenbendazole to Fight Cancer"). The word "Combining" is never removed — it is essential, not wordiness.

* 6.17 If [intervention] names two or more agents intended to be used together, [canonical_topic] is stated as "Combining [canonical_name] to/for/as [goal]" (e.g., "PDE5 Inhibitors & Statins : Cancer" → "Combining PDE5 Inhibitors & Statins to Treat Cancer"). Any wording in [initial_topic] that marks joint use ("Combined", "Co-administration of", "Using a combination of") is replaced by "Combining". This applies even when the initial topic gave only a bare list.

* 6.18 If the agents are named for comparison rather than joint use, or if [canonical_name] does not itself list the agents (a combination known under a single name, e.g., GlyNAC, ECA, Protandim), "Combining" is not added to [canonical_topic]

* 6.19 [canonical_topic] is capitalized following the "Chicago Manual of Style" rules, subject to the scientific-nomenclature overrides in section 3

`Allowing multiple reviews of the same intervention for different goals. The default goal has no extension. Variations have a one-word extension in parentheses.`

* 6.20 If [goal] is "Health & Longevity" [short_goal] is stated as "short_goal: Longevity".

* 6.21 If [goal] is not "Health & Longevity", a one keyword form of [goal] containing no verb, taken from the words of [goal] itself and never a synonym, is stated as "short_goal: [short_goal]" (e.g., "Optimize Immune Function" → "Immune", "Improve Insulin Sensitivity" → "Insulin", "Support Cardiovascular Health" → "Cardiovascular", "Reduce Inflammation" → "Inflammation", "Skin Rejuvenation" → "Skin", "Muscle Growth" → "Muscle")

* 6.22 If [short_goal] is "Longevity" [short_topic] is stated as "short_topic: [canonical_name]"

* 6.23 If [short_goal] is not "Longevity" [short_topic] is stated as "short_topic: [canonical_name] ([short_goal])" (e.g., "Low-Dose Naltrexone (Immune)", "Metformin (Cancer)")

* 6.24 [short_topic] is capitalized following the "Chicago Manual of Style" rules, subject to the scientific-nomenclature overrides in rule section 3

* 6.25 [short_topic_lc] is stated as "short_topic_lc: ``{[short_topic] converted to lowercase, then consecutive whitespace is collapsed to a single space, then every letter with a diacritic is replaced by its base letter (ô → o, é → e, ü → u, ñ → n), then every Greek letter is replaced by its English name (α → alpha, β → beta, γ → gamma), then spaces and dashes are replaced with underscores, then every remaining character other than a–z, 0–9 and the underscore is removed, then any consecutive underscores are collapsed to a single underscore, then any leading or trailing underscores are stripped}``" (e.g., "Low-Dose Naltrexone (Immune)" → "low_dose_naltrexone_immune", "L-Theanine" → "l_theanine", "EPA & DHA" → "epa_dha", "Ivermectin, Mebendazole & Fenbendazole (Cancer)" → "ivermectin_mebendazole_fenbendazole_cancer", "Kambô" → "kambo", "9-Methyl-β-Carboline" → "9_methyl_beta_carboline")

`AI name & Prompt`

* 6.26 Version of the ER.md file used to create the document is stated as "prompt_version: [Version of ER.md]"
* 6.27 Creation date and time of the document is stated as "creation_date: [YYYY-MMDD-HHMM]" (e.g., 2026-0501-1430)

* 6.28 The nickname of the AI used to create the document is stated as "creator_ai_nickname: [creator_ai_nickname]"
* 6.29 The nickname of the AI is the full name without the version number, with all remaining words joined by hyphens (e.g., Opus, Sonnet, Grok, Gemini-Flash, GPT); when the full name has no version number or is "Unknown", the nickname equals the full name

* 6.30 The full name of the AI used to create the document is stated as "creator_ai_fullname: [creator_ai_fullname]"
* 6.31 The full name of the AI consists of the model name (the word or words directly before the version number, leaving out the first if there is more than one, e.g., Claude Opus 5.5 → Opus 5.5), the model version number and the variant (if any) as stated in the system prompt or developer instructions of the creating model, with every word capitalized and without product, effort or pricing names (e.g., Opus X.Y, Sonnet X.Y, Grok X.Y, Gemini X.Y Flash, GPT X.Y), the model name alone when the system prompt or developer instructions name a model without a version number (e.g., Grok), or "Unknown" when neither the system prompt nor the developer instructions of the creating model name a model

* 6.32 The knowledge cutoff of the AI is stated as "knowledge_cutoff: [knowledge_cutoff]"

`Filename formatting rules allow for multiple ERs for the same intervention with different goals.`

* 6.33 The filename of the document is stated as "filename: [short_topic_lc]_[creation_date]_[creator_ai_nickname]_ER.md"
 (e.g., "Low-Dose Naltrexone (Immune)" → "low_dose_naltrexone_immune_2026-MMDD-HHMM_creator_ai_nickname_ER.md")

`Cleanliness and consistency of frontmatter values`

* 6.34 All frontmatter values are trimmed: no leading or trailing whitespace.
* 6.35 The values of initial_topic and topic are always wrapped in double quotes; all other values carry no surrounding quotes unless the value contains a colon, bracket, or leading special character that requires YAML quoting.


## 7. Title

* 7.1 Title is formatted as H1
* 7.2 Title is stated as [canonical_topic]
* 7.3 Title is followed by a line stating `\<section id="top" markdown="1">\</section>`
* 7.4 A next line follows, stating "Evidence Review created on [creation_date reformatted as MM/DD/YYYY] using \[AI4L]\(https://github.com/forever-healthy/AI4L), \[Evidence MCP]\(https://github.com/forever-healthy/evidence-mcp) and [creator_ai_fullname]"
* 7.5 If [alternate_names] exist, a line follows stating "**Also known as:** [alternate_names]" and the line is preceded by a blank line


## 8. Sections

* 8.1 Document is structured in sections
* 8.2 All sections present in the order given below

* 8.3 Motivation
* 8.4 Recommended Reading
* 8.5 Grokipedia
* 8.6 Examine
* 8.7 ConsumerLab
* 8.8 Systematic Reviews
* 8.9 Mechanism of Action
* 8.10 Historical Context & Evolution
* 8.11 Expected Benefits
* 8.12 Benefit-Modifying Factors
* 8.13 Potential Risks & Side Effects
* 8.14 Risk-Modifying Factors
* 8.15 Key Interactions & Contraindications
* 8.16 Risk Mitigation Strategies
* 8.17 Therapeutic Protocol
* 8.18 Discontinuation & Cycling
* 8.19 Sourcing and Quality
* 8.20 Practical Considerations
* 8.21 Interaction with Foundational Habits
* 8.22 Monitoring Protocol & Defining Success
* 8.23 Emerging Research
* 8.24 Conclusion

`Checklist items for the individual sections start here.`


## 9. Recommended Reading

* 9.1 Section starts with a one-sentence description of its contents

* 9.2 A real-time search was performed for the topic for content that is directly relevant and gives a "high-level" overview of the topic: they discuss the specific topic by name, or its primary mechanism/therapeutic category, in substantial depth

* 9.3 A statement by the author about the search is placed inside an HTML comment at the start of the section

* 9.4 Content is of eligible type: blog posts, podcast episodes, video presentations, YouTube lectures, expert commentary, and qualifying academic articles (primary research, narrative reviews, editorials)

* 9.5 Content from the following experts is prioritized (where directly relevant content exists):

 - Rhonda Patrick (foundmyfitness.com)
 - Peter Attia (peterattiamd.com)
 - Andrew Huberman (hubermanlab.com)
 - Chris Kresser (chriskresser.com)
 - Life Extension Magazine (lifeextension.com)
 - Lifespan.io (lifespan.io)

`The auditor must verify that no relevant content from a prioritized expert is overlooked, especially where the ER claims no relevant content was found. Two independent searches are required for each expert:`

`1. Web search: search for "<expert name> <intervention>" and for "<intervention> site:<domain>" (the expert's domain listed above, e.g. "berberine site:lifeextension.com"; see "Web search").`

`2. On-site search: load the expert's platform and search for the intervention via the site's own search function, loading the site's search results for the intervention with a web fetch. A results page that lists nothing because it did not load (an empty page shell, "Loading…", "Search could not finish") is not a search without results; the "site:" web search then stands in for it.`

`Only after both searches return no relevant results may the auditor confirm the "not found" claim. A brief mention within a broader episode or article still counts as relevant content if it discusses the intervention by name in a health context.`

* 9.6 The following are excluded: Grokipedia, Examine, ConsumerLab content (these have their own dedicated sections)
* 9.7 The following are excluded: Systematic reviews, meta-analyses (these belong in the Systematic Reviews section)
* 9.8 The following are excluded: Encyclopedias, wikis, AI-generated reference sites (e.g., Wikipedia)
* 9.9 The following are excluded: Forums, Reddit threads, community discussion boards, Q&A sites, social media posts
* 9.10 The following are excluded: All mainstream media - TV, print, and radio, including their related online content (e.g., MSNBC, FOX, NYT, WAPO, ...)

* 9.11 The following are excluded: entries in a database, registry, or directory — pages that catalogue a compound or intervention rather than discuss it

* 9.12 Up to 5 items are listed.

* 9.13 Every listed item is directly relevant and gives a "high-level" overview of the topic: it discusses the specific topic by name, or its primary mechanism/therapeutic category, in substantial depth.

`Neither reaching the count nor an item's presence on a priority platform is itself a justification for inclusion.`

* 9.14 Where fewer than five qualify, fewer are listed with a brief visible note explaining why; the list is not padded with marginally relevant content

* 9.15 No more than one item per expert, publication, or organization is included (no duplicates from the same source)

* 9.16 Items are presented in a bulleted list, not a numbered list

* 9.17 The title of each item is linked to the actual article
* 9.18 The title is followed by a reference to the author of the item in the form of " - <author>"
* 9.19 ONLY if no author is available, the publication is used in the form of " - <publication>"

* 9.20 Each item has a 1–2 sentence annotation in a new paragraph explaining its specific value

* 9.21 When an item qualifies via mechanism or therapeutic category (9.13) rather than naming the intervention, the annotation names the shared mechanism or target explicitly (e.g. "the ghrelin receptor GHSR-1a, which GHRP-2 activates").

* 9.22 The new paragraph for the annotation is separated from the title by a blank line

* 9.23 If content from one or more of the priority experts could not be found, a brief note, visible to the user, at the end of the section, explains why

* 9.24 Each annotation is at most 35 words


## 10. Grokipedia

* 10.1 grokipedia.com was searched directly for the intervention with a web fetch
* 10.2 A statement by the author about the search is placed inside an HTML comment at the start of the section, naming what the search returned

* 10.3 If the document states that no Grokipedia article exists, an independent direct search of grokipedia.com by the auditor confirms that none exists

`The auditor must independently verify the claimed absence by searching grokipedia.com directly, loading the site's search results for the intervention with a web fetch. The item fails only when the auditor retrieves an article the document says does not exist. Absence is confirmed only by search results that list no article — a failed fetch, an error page or a bot wall is not absence, and where the document cites an article this item is N/A.`


* 10.4 If an article exists, a link to the Grokipedia article is provided
* 10.5 Suffixes in the link title, such as " — <sitename>", are removed from the link title

* 10.6 If an article exists, the link points to the Grokipedia article, not to a search view, research feed, subpage, or FAQ entry

* 10.7 If an article exists, a 1–2 sentence annotation explains its specific value (in a new paragraph)

* 10.8 If no article exists, this is explicitly stated
* 10.9 The section has no introductory text (besides the invisible HTML comment on the search)

* 10.10 Each annotation is at most 35 words


## 11. Examine

* 11.1 examine.com was searched directly for the intervention with a web fetch and with a web search for `<intervention> site:examine.com` (`site:` written into the query)
* 11.2 A statement by the author about the search is placed inside an HTML comment at the start of the section, naming what the search returned

* 11.3 If the document states that no Examine article exists, an independent direct search of examine.com by the auditor confirms that none exists

`The auditor must independently verify the claimed absence by searching examine.com directly, loading the site's search results for the intervention with a web fetch, and with a web search for "<intervention> site:examine.com" ("site:" written into the query). The item fails only when the auditor retrieves an article the document says does not exist. Absence is confirmed only by search results that list no article — a failed fetch, an error page or a bot wall is not absence, and where the document cites an article this item is N/A.`


* 11.4 If an article exists, a link to the Examine article is provided
* 11.5 The link title is the title of the Examine article
* 11.6 Suffixes in the link title, such as " — <sitename>", are removed from the link title

* 11.7 If an article exists, the link points to the Examine article, not to a search view, research feed, subpage, or FAQ entry

* 11.8 If an article exists, a 1–2 sentence annotation explains its specific value (in a new paragraph)

* 11.9 If no article exists, this is explicitly stated
* 11.10 If the intervention is a prescription drug and no article was found, this is noted with an explanation (e.g., "Examine.com does not typically cover prescription medications")

* 11.11 The section has no introductory text (besides the invisible HTML comment on the search)

* 11.12 Each annotation is at most 35 words


## 12. ConsumerLab

* 12.1 consumerlab.com was searched directly for the intervention with a web fetch
* 12.2 A statement by the author about the search is placed inside an HTML comment at the start of the section, naming what the search returned

* 12.3 If the document states that no ConsumerLab article exists, an independent direct search of consumerlab.com by the auditor confirms that none exists

`The auditor must independently verify the claimed absence by searching consumerlab.com directly, loading the site's search results for the intervention with a web fetch. The item fails only when the auditor retrieves an article the document says does not exist. Absence is confirmed only by search results that list no article — a failed fetch, an error page or a bot wall is not absence, and where the document cites an article this item is N/A.`


* 12.4 If an article exists, a link to the ConsumerLab article is provided
* 12.5 The link title is the title of the ConsumerLab article
* 12.6 Suffixes in the link title, such as " — <sitename>", are removed from the link title

* 12.7 If an article exists, the link points to the ConsumerLab article, not to a search view, research feed, subpage, or FAQ entry

* 12.8 If an article exists, a 1–2 sentence annotation explains its specific value (in a new paragraph)

* 12.9 If no article exists, this is explicitly stated
* 12.10 If the intervention is a prescription drug and no article was found, this is noted with an explanation (e.g., "ConsumerLab does not typically cover prescription medications")

* 12.11 The section has no introductory text (besides the invisible HTML comment on the search)

* 12.12 Each annotation is at most 35 words

## 13. Systematic Reviews

* 13.1 A real-time PubMed search was performed for the intervention with "systematic review OR meta-analysis"
* 13.2 Selection was prioritized by citation count (if available), study size, publication date (recent preferred), and relevance

`The auditor must perform an independent PubMed search (e.g., using "fh_pubmed_search_articles") for "systematic review OR meta-analysis" of the intervention to verify that no relevant paper is overlooked. Also use "fh_citing_articles" for the main trials the ER cites, with types "meta-analysis" and "systematic review".`

* 13.3 If results exist, the section starts with a one-sentence description of its contents
* 13.4 If NO results exist, the one-sentence description of the section's contents is omitted

* 13.5 Up to 5 papers are listed
* 13.6 Papers are presented in a bulleted list, not a numbered list
* 13.7 All papers listed are relevant to the specific intervention being analyzed
* 13.8 All papers listed are actually a systematic review or meta-analysis (not a narrative review or primary study)

* 13.9 Where the intervention involves a trade-off, the listed papers include at least one on the claimed effect and at least one on the principal risk, cost, or forgone benefit, where the literature provides a systematic review or meta-analysis for each. Where it does not, the section states which is unrepresented.

* 13.10 Each result has a 1–2 sentence annotation explaining its specific value (in a new paragraph)
* 13.11 The new paragraph for the annotation is separated from the title by a blank line

* 13.12 If no results exist, a statement follows the exact format: "No systematic reviews or meta-analyses for \<intervention> were found on PubMed as of \<current date>."

* 13.13 Each annotation is at most 25 words

* 13.14 If the intervention is a combination and no systematic review or meta-analysis covers the combination, reviews of a single agent may be listed only if the annotation states that the paper is about that agent alone

## 14. Mechanism of Action

* 14.1 The primary biological pathways or mechanisms are explained
* 14.2 The explanation is appropriately concise but sufficient for a non-specialist to understand
* 14.3 Relevant pathway names and acronyms are properly explained per glossary rules
* 14.4 Where competing mechanistic explanations exist for or against the intervention, both are presented
* 14.5 If the intervention is a pharmacological compound, state its key pharmacological properties: half-life, selectivity, tissue distribution, and metabolism (primary pathway and relevant enzymes, e.g., CYP3A4)

* 14.6 If the intervention is a combination, the reason the agents are given together is stated — additive, synergistic, or sequential
* 14.7 If the intervention is a combination, the mechanism of the combined effect is explained

* 14.8 If the intervention is a combination, the pharmacological consequences of co-administration are stated (e.g., a shared metabolic pathway, overlapping half-lives, an additive effect on a shared physiological target)

* 14.9 The mechanism section is 150–250 words


## 15. Historical Context & Evolution

* 15.1 The original intended use of the intervention is discussed
* 15.2 The reasons it came to be considered for health optimization are explained
* 15.3 When historical research is discussed, the actual findings are described — not just the reception or critique of the research
* 15.4 Historical research is not dismissed with labels such as "debunked," "discredited," or "disproven" — the evidence for and against is presented, and the reader can assess the current standing
* 15.5 When describing the evolution of scientific opinion, the section does not frame the current consensus as the final word — it notes what changed and why, including what new evidence emerged on either side
* 15.6 If the section does not apply to the intervention, this is briefly noted

* 15.7 The historical context is 150–250 words


## 16. Expected Benefits

* 16.1 Each item is a distinct outcome. The same outcome is not restated at a different granularity, split by population or endpoint, or repeated under another evidence level; where two items share a mechanism and an endpoint, they are merged.
* 16.2 Content is framed for the target audience (see 1.13), not as population-level outcomes.

* 16.3 Each item is assigned a "Level of Evidence" grade
* 16.4 Only the following four levels are used exactly: High, Medium, Low, Speculative
* 16.5 No hybrid or intermediate levels are used (e.g., no "Low-Medium" or "Medium-High")

* 16.6 The evidence level reflects the class of evidence behind the item. High: a human clinical endpoint (symptoms, events, function) or a clinical surrogate validated against outcomes in people (e.g., blood pressure, LDL, HbA1c, bone mineral density, eGFR, a named validated scale), shown in trials from more than one independent research group, and the annotation names those groups (e.g., by lead author). Medium: the same class of outcome in a single trial, in trials from one research group, or in consistent observational data from studies with a comparison group. Low: human data that are uncontrolled (e.g., case series, case reports), indirect, or outweighed by contrary evidence. Speculative: no human outcome data — in-vitro assays, animal work, and unvalidated biomarkers (e.g., MIC or zone assays, MDA, SOD, total antioxidant capacity) cap here regardless of how consistent they are.

`Who was studied belongs in the annotation, not in the grade. A replicated human HbA1c or blood-pressure finding in a disease population may be High; an MIC, MDA, SOD, or "total antioxidant capacity" finding is Speculative.`

* 16.7 Indirect evidence is graded at most Low, and the annotation names the mismatch. Evidence is indirect when what was studied differs from the intervention in dose (e.g., full-dose trials for a microdose), form (e.g., whole food or extract for a purified compound), route, or compound (e.g., a parent compound, an analogue, or the body's own levels of the substance), or when the intervention was tested only together with another treatment.
* 16.8 If the intervention is a combination, each item states whether the cited evidence tested the combination or only one of its agents, naming the agent. A benefit established for one agent is delivered by the combination and keeps the grade its evidence supports; this is not indirect evidence under 16.7 on that ground alone. A claim that the combination achieves more than either agent alone rests on evidence testing the two together and is graded on that evidence.

* 16.9 Each item's evidence grade is appropriate, given the cited studies and data
* 16.10 No items are overstated relative to their evidence level
* 16.11 No items are understated relative to their evidence level

* 16.12 A dedicated search for the intervention's benefit profile was performed using clinical and expert sources before writing this section. The search also covered studies of any design that found no effect or the opposite effect.

* 16.13 A statement by the author about the search is placed inside an HTML comment at the start of the section.

* 16.14 All major known benefits of the intervention are addressed (no significant omissions)

`The auditor should perform an in-depth search using all available search tools (a web search, see "Web search", and "fh_pubmed_search_articles") for benefits the section leaves out. A benefit is major if its evidence would be graded High, it is an approved indication, a systematic review or meta-analysis of human studies finds it, or, for a [goal] other than Health & Longevity, it bears directly on [goal] with evidence graded Low or higher. When [goal] is Health & Longevity, a benefit seen only in the treatment of an acute illness, in hospital or in intensive care (e.g., a shorter intensive care stay after surgery, less kidney injury from contrast dye) is major only if its evidence would be graded High or it is an approved indication; a systematic review or meta-analysis alone does not make it major. A fail names the missing benefit and its evidence. Other omitted benefits are listed in the Comments column, not in `## Issues`, without failing the item.`

* 16.15 Where evidence is directly conflicted, a "⚠️ Conflicted" flag appears directly after the item name in the title (not in the annotation)
* 16.16 Where evidence is directly conflicted, the conflict is explained in the annotation text, and the annotation's last sentence states the net reading of the conflict in one sentence.
* 16.17 If a randomized trial or a higher-tier review (e.g., Cochrane) measured the same benefit for the same intervention and found no effect or the opposite effect, at least one of them is cited in the item with its result, the item carries the ⚠️ Conflicted flag (16.15), and the item is graded on the stronger evidence. If the contrary evidence is stronger, the item is graded at most Low.

`The auditor should search for randomized trials and higher-tier reviews of each benefit that found no effect or the opposite effect. Use "fh_citing_articles" for the trial the item rests on, with types "meta-analysis", "systematic review" and "randomized controlled trial", to find such trials and reviews. Contrary evidence counts only if it tested the benefit as the item claims it: the same outcome, in a population the item's claim covers. A trial too small to detect the effect at the size or rate the item reports is listed in the Comments column, not weighed. Strength: a systematic review or meta-analysis outranks single trials; among trials, the larger; several consistent trials outrank one of the same size. If the item already cites contrary evidence and carries the ⚠️ Conflicted flag, a further contrary trial fails the item only if it would change the item's grade. A fail names the paper and what adding it changes. Other contrary trials are listed in the Comments column, not in `## Issues`, without failing the item.`

* 16.18 Items are grouped by evidence level
* 16.19 The groups are presented in the order: High, Medium, Low, Speculative
* 16.20 The group High is presented as "### High 🟩 🟩 🟩"
* 16.21 The group Medium is presented as "### Medium 🟩 🟩"
* 16.22 The group Low is presented as "### Low 🟩"
* 16.23 The group Speculative is presented as "### Speculative 🟨"
* 16.24 All four evidence-level headings (High, Medium, Low, Speculative) are present.

`A missing heading is a fail even when the skip is justified.`

* 16.25 Under an evidence-level heading with no items, one sentence names the class of evidence that falls short. That sentence is not an H4 item and has no Magnitude line.

`Example: "No benefit reaches High: the human trials are small uncontrolled series, and the antimicrobial data are in-vitro MIC assays." A because-line that only says evidence is limited, without naming the evidence class, is a fail.`

* 16.26 The actual item titles are presented in H4
* 16.27 The actual item levels are not shown on a per-item basis
* 16.28 If a benefit does not bear on [goal], it carries a "⭕️ Not Central to [goal]" flag directly after the item name in the title (not in the annotation), and the annotation states what it does bear on

* 16.29 Each item includes an annotation paragraph between the H4 title and the Magnitude line
* 16.30 The annotation is 2–5 sentences and at most 90 words for High and Medium, 50 for Low, 35 for Speculative

* 16.31 The annotation covers what the benefit is, the proposed mechanism (if relevant), the evidence basis (e.g., "meta-analysis of 20 RCTs", "large observational cohort"), and any contextual nuance (limitations, population specifics, conflicting findings)
* 16.32 The annotation is preceded and followed by a blank line
* 16.33 Speculative items also include an annotation; if no controlled studies exist, it notes the basis is mechanistic or anecdotal only

* 16.34 Each item (except Speculative) includes a "**Magnitude:** " line giving the first of the following that the literature supports: an actual outcome as a figure (effect size, absolute or relative risk, prevalence, score change, or change per unit of exposure); otherwise the direction plus the conditions under which it holds (e.g., "prevalence rises steeply above 2 mg/L"), together with a statement that the literature reports no outcome figure.
* 16.35 If the literature supports neither, the line begins exactly "**Magnitude:** Not quantified in available studies." and continues with one sentence stating why the literature gives none (e.g., no controlled trial has measured this outcome; only case reports exist)
* 16.36 When the cited source is a controlled study, the Magnitude figure is the difference between the intervention and comparison groups (e.g., "5.0 points more than placebo"), with its 95% CI where the source reports one.
* 16.37 A figure from a study without a comparison group is labeled "no control group".
* 16.38 When a controlled study reports only the change within each group, both groups' figures are given and the line says "not compared between groups".
* 16.39 A relative figure is accompanied by absolute figures (e.g., event rates in both groups, events per 1,000, NNT) only when the source reports them; otherwise none are given. Absolute figures are never calculated.
* 16.40 Items classified as "Speculative" do NOT include a magnitude line
* 16.41 The magnitude line is preceded by a blank line

* 16.42 Magnitude values are plausible and consistent with known clinical data

* 16.43 Each item is verifiable by the sources cited or by independent lookup
* 16.44 Each item (except Speculative) cites at least one PubMed link in the item

* 16.45 If the intervention is a combination, the section states whether any benefit of the agents given together has been tested, and if none has, says so


## 17. Benefit-Modifying Factors

* 17.1 Genetic polymorphisms that may modify benefits are discussed where relevant (e.g., variants affecting drug transport, metabolism, or disease susceptibility)
* 17.2 Baseline biomarker levels are discussed as a factor influencing benefits
* 17.3 Known sex-based differences in benefits are discussed
* 17.4 Pre-existing health conditions that may influence benefits are discussed
* 17.5 Age-related considerations are discussed (including for those at the older end of the target range)
* 17.6 Each factor is presented as a bulleted item with a short bold label followed by a descriptive explanation

* 17.7 If none of the above is relevant to the intervention, it is briefly stated

* 17.8 Each factor is at most 45 words


## 18. Potential Risks & Side Effects

* 18.1 Each item is a distinct outcome. The same outcome is not restated at a different granularity, split by population or endpoint, or repeated under another evidence level; where two items share a mechanism and an endpoint, they are merged.
* 18.2 Content is framed for the target audience (see 1.13), not as population-level outcomes.

* 18.3 Each item is assigned a "Level of Evidence" grade
* 18.4 Only the following four levels are used exactly: High, Medium, Low, Speculative
* 18.5 No hybrid or intermediate levels are used (e.g., no "Low-Medium" or "Medium-High")

* 18.6 The evidence level reflects the class of evidence behind the item. High: a human clinical endpoint (symptoms, events, function, documented adverse events) or a clinical surrogate validated against outcomes in people (e.g., blood pressure, LDL, HbA1c, bone mineral density, eGFR, a named validated scale), shown in trials from more than one independent research group, and the annotation names those groups (e.g., by lead author). Medium: the same class of outcome in a single trial, in trials from one research group, or in consistent observational data from studies with a comparison group. Low: human data that are uncontrolled (e.g., case series, case reports), indirect, or outweighed by contrary evidence. Speculative: no human outcome data — in-vitro cytotoxicity, animal work, and unvalidated biomarkers cap here regardless of how consistent they are.

`Who was studied belongs in the annotation, not in the grade. A replicated human adverse-event finding in a disease population may be High; an in-vitro cytotoxicity or unvalidated biomarker shift is Speculative.`

* 18.7 Indirect evidence is graded at most Low, and the annotation names the mismatch. Evidence is indirect when what was studied differs from the intervention in dose (e.g., full-dose trials for a microdose), form (e.g., whole food or extract for a purified compound), route, or compound (e.g., a parent compound, an analogue, or the body's own levels of the substance), or when the intervention was tested only together with another treatment. Exception: a harm shown for the same compound at a higher dose, or for the same delivery vehicle (e.g., an AAV vector) with a different payload, may be graded up to Medium if the annotation states the gap.
* 18.8 If the intervention is a combination, each item states whether the cited evidence tested the combination or only one of its agents, naming the agent. A risk established for one agent is carried by the combination and keeps the grade its evidence supports; this is not indirect evidence under 18.7 on that ground alone. A claim that the combination is riskier than either agent alone rests on evidence testing the two together and is graded on that evidence.

* 18.9 Each item's evidence grade is appropriate given the cited studies and data
* 18.10 No items are overstated relative to their evidence level
* 18.11 No items are understated relative to their evidence level

* 18.12 A dedicated search for the intervention's side effect profile was performed using a drug reference source (e.g., prescribing information, drugs.com, Mayo Clinic) before writing this section. The search also covered studies of any design that found no excess risk or a lower risk.

* 18.13 A statement by the author about the search is placed inside an HTML comment at the start of the section.

* 18.14 All major known risks and side effects of the intervention are addressed (no significant omissions).
* 18.15 If the intervention is a combination, the risks arising from co-administration of its agents are addressed in addition to each agent's own risks.

`The auditor should perform an in-depth search using all available search tools (a web search, see "Web search", and "fh_pubmed_search_articles") for risks and side effects the section leaves out. A risk is major if its evidence would be graded Medium or High, it is stated in the prescribing information or label, or it is serious (death, hospitalization, or lasting harm) with human evidence, case reports included. A fail names the missing risk and its evidence. Other omitted risks are listed in the Comments column, not in `## Issues`, without failing the item.`

* 18.16 Where evidence is directly conflicted, a "⚠️ Conflicted" flag appears directly after the item name in the title (not in the annotation)
* 18.17 Where evidence is directly conflicted, the conflict is explained in the annotation text, and the annotation's last sentence states the net reading of the conflict in one sentence.
* 18.18 If a randomized trial or a higher-tier review (e.g., Cochrane) measured the same risk for the same intervention and found no excess risk or a lower risk, at least one of them is cited in the item with its result, the item carries the ⚠️ Conflicted flag (18.16), and the item is graded on the stronger evidence. If the contrary evidence is stronger, the item is graded at most Low.

`The auditor should search for randomized trials and higher-tier reviews of each risk that found no excess risk or a lower risk. Use "fh_citing_articles" for the trial the item rests on, with types "meta-analysis", "systematic review" and "randomized controlled trial", to find such trials and reviews. Contrary evidence counts only if it tested the risk as the item claims it: the same outcome, in a population the item's claim covers. A trial too small to detect the effect at the size or rate the item reports is listed in the Comments column, not weighed. Strength: a systematic review or meta-analysis outranks single trials; among trials, the larger; several consistent trials outrank one of the same size. If the item already cites contrary evidence and carries the ⚠️ Conflicted flag, a further contrary trial fails the item only if it would change the item's grade. A fail names the paper and what adding it changes. Other contrary trials are listed in the Comments column, not in `## Issues`, without failing the item.`

* 18.19 Items are grouped by evidence level
* 18.20 The groups are presented in the order: High, Medium, Low, Speculative
* 18.21 The group High is presented as "### High 🟥 🟥 🟥"
* 18.22 The group Medium is presented as "### Medium 🟥 🟥"
* 18.23 The group Low is presented as "### Low 🟥"
* 18.24 The group Speculative is presented as "### Speculative 🟨"
* 18.25 All four evidence-level headings (High, Medium, Low, Speculative) are present.

`A missing heading is a fail even when the skip is justified.`

* 18.26 Under an evidence-level heading with no items, one sentence names the class of evidence that falls short. That sentence is not an H4 item and has no Magnitude line.

`A because-line that only says evidence is limited, without naming the evidence class, is a fail.`

* 18.27 The actual item titles are presented in H4
* 18.28 The actual item levels are not shown on a per-item basis

* 18.29 Each item includes an annotation paragraph between the H4 title and the Magnitude line
* 18.30 The annotation is 2–5 sentences and at most 90 words for High and Medium, 50 for Low, 35 for Speculative

* 18.31 The annotation covers what the risk is, the proposed mechanism (if known), the evidence basis (e.g., "clinical trials", "FDA information", "post-marketing reports"), and any contextual nuance (severity, reversibility, at-risk populations, comparison to other agents in the class)
* 18.32 The annotation is preceded and followed by a blank line
* 18.33 Speculative items also include an annotation; if no controlled data exist, it notes the basis is mechanistic or from isolated reports

* 18.34 Each item (except Speculative) includes a "**Magnitude:** " line giving the first of the following that the literature supports: an actual outcome as a figure (effect size, absolute or relative risk, prevalence, score change, or change per unit of exposure); otherwise the direction plus the conditions under which it holds (e.g., "prevalence rises steeply above 2 mg/L"), together with a statement that the literature reports no outcome figure.
* 18.35 If the literature supports neither, the line begins exactly "**Magnitude:** Not quantified in available studies." and continues with one sentence stating why the literature gives none (e.g., no controlled trial has measured this outcome; only case reports exist)
* 18.36 When the cited source is a controlled study, the Magnitude figure is the difference between the intervention and comparison groups (e.g., "5.0 points more than placebo"), with its 95% CI where the source reports one.
* 18.37 A figure from a study without a comparison group is labeled "no control group".
* 18.38 When a controlled study reports only the change within each group, both groups' figures are given and the line says "not compared between groups".
* 18.39 A relative figure is accompanied by absolute figures (e.g., event rates in both groups, events per 1,000, NNH) only when the source reports them; otherwise none are given. Absolute figures are never calculated.
* 18.40 An adverse-event rate is given together with the rate in the placebo or comparison group. If the source has no comparison group, the line says so.
* 18.41 Items classified as "Speculative" do NOT include a magnitude line
* 18.42 The magnitude line is preceded by a blank line

* 18.43 Magnitude values are plausible and consistent with known clinical data

* 18.44 Each item is verifiable by the sources cited or by independent lookup
* 18.45 Each item (except Speculative) cites at least one PubMed link in the item


## 19. Risk-Modifying Factors

* 19.1 Genetic polymorphisms that may modify risk or side effects are discussed where relevant (e.g., variants affecting drug transport, metabolism, or disease susceptibility)
* 19.2 Baseline biomarker levels are discussed as a factor
* 19.3 Known sex-based differences in risks and side effects are discussed
* 19.4 Pre-existing health conditions that may influence risks and side effects are discussed
* 19.5 Age-related considerations are discussed (including for those at the older end of the target range)
* 19.6 Each factor is presented as a bulleted item with a short bold label followed by a descriptive explanation

* 19.7 If none of the above is relevant to the intervention, it is briefly stated

* 19.8 Each factor is at most 45 words


## 20. Key Interactions & Contraindications

* 20.1 A dedicated search for published human interaction and pharmacokinetic studies of the intervention was performed before writing this section.

`The auditor should perform an independent search (e.g., "fh_pubmed_search_articles" for the intervention with "drug interaction" OR "pharmacokinetics") to verify that no relevant interaction study is overlooked.`

* 20.2 A statement by the author about the search is placed inside an HTML comment at the start of the section.

* 20.3 Common prescription drug interactions are listed

* 20.4 Over-the-counter medication interactions are listed

* 20.5 Supplement interactions are listed

* 20.6 Supplements known to have additive effects with the intervention are included (e.g., supplements that also lower blood pressure when evaluating an antihypertensive)

* 20.7 Other intervention interactions are discussed where applicable

* 20.8 Populations who should avoid this intervention are listed under the exact bolded label "**Populations who should avoid [intervention]:**", followed by a bulleted list. The label is never omitted, renamed, or merged into another list.

* 20.9 If no population should avoid the intervention, the "**Populations who should avoid [intervention]:**" label is present with the single item "None identified".

* 20.10 For drug or supplement interventions: when listing a drug class, include representative named drugs in parentheses (e.g., "CYP3A4 inhibitors (ketoconazole, ritonavir, grapefruit juice)")

* 20.11 Each interaction states the clinical consequence (e.g., severe hypotension, increased bleeding risk).

* 20.12 A severity label is written only for an absolute contraindication or an "Avoid"

`"Caution" and "Monitor" are not written as labels: every listed interaction warrants them, and the consequence together with the mitigating action (20.22) carries that information.`

* 20.13 Interactions are listed in two groups under the exact bolded labels "**Documented interactions:**" and "**Theoretical interactions (inferred from mechanism, not studied in humans):**", in that order, each followed by a bulleted list. The labels are never omitted, renamed, or merged into another list.

* 20.14 The two interaction labels are placed before the "**Populations who should avoid [intervention]:**" label.

* 20.15 If an interaction group has no items, its label is present with the single item "None identified".

* 20.16 Each interaction under the documented label rests on a product label, a regulator, or a human interaction or pharmacokinetic study, cited.

* 20.17 No item under the documented label carries a "(theoretical)" marker

* 20.18 Each interaction under the theoretical label names the mechanism it is inferred from (e.g., shared CYP3A4 metabolism, additive serotonergic activity, additive blood pressure lowering).

* 20.19 Each interaction under the theoretical label has no human interaction or pharmacokinetic study, product label or regulator behind it.

* 20.20 No item under the theoretical label is an absolute contraindication

* 20.21 Where a human study tested a pairing and found no interaction, that finding is listed under the documented label, cited and phrased as no interaction found, instead of a mechanistic concern

* 20.22 If a mitigating action is known (dose reduction, timing separation, monitoring schedule), it is stated

* 20.23 Populations to avoid include specific thresholds or classifications where a source gives them (e.g., "recent MI (<90 days)", "Child-Pugh Class C", "NYHA Class IV") — not only general categories

* 20.24 Each population to avoid rests on a product label, a regulator, a guideline, or human evidence of harm in that group, cited. Where none exists, the item names the mechanism it is inferred from and says that it is inferred (e.g., "inferred from the pulmonary vasoconstriction of low oxygen; no human data")

`A trial's exclusion criteria are not a source for this item: they protect the trial, not the patient, and are often unrelated to the intervention's risk.`

* 20.25 Each interaction is at most 45 words

* 20.26 If the intervention is a combination, effects arising only from co-administration of its agents belong under 14.8 and 18.15, not here. This section covers interactions with substances and conditions outside the intervention


## 21. Risk Mitigation Strategies

* 21.1 Practical risk mitigation strategies are provided
* 21.2 The strategies are specific to the risks identified in the Risks section
* 21.3 The strategies are actionable by the target audience (see 1.13)
* 21.4 Each strategy is presented as a bulleted item beginning with a short bold label, followed by descriptive explanation (e.g., "**Low starting dose with slow titration:** protocols typically begin at 2.5 mg daily, increasing to 5 mg after 1–2 weeks if tolerated")
* 21.5 Strategies include specific parameters where applicable: doses, frequencies, thresholds, timeframes, or quantitative targets (e.g., "dose escalation of 250–500 mg every 1–2 weeks", "annual eGFR monitoring")
* 21.6 A threshold — a measured value at which use is supposed to be stopped, paused, or reduced, or medical advice is to be sought (e.g., "stop if ALT exceeds 3× the upper limit of normal") — is cited where a source gives it.
* 21.7 The section states once, at its start, that parameters without a citation reflect common practice (e.g., "Doses and timings below follow common practice unless cited.").
* 21.8 Each strategy explicitly states the risk or consequence it mitigates (by naming the risk or describing what the strategy prevents)

* 21.9 Each strategy is at most 40 words


## 22. Therapeutic Protocol

* 22.1 A standard protocol is described as used by leading practitioners.
* 22.2 If the intervention is a combination, the protocol is one regimen: the dose of each agent, their ratio, and their timing relative to each other
* 22.3 Where competing therapeutic approaches exist (e.g., conventional vs. integrative), the main alternatives are presented without framing one as the default.
* 22.4 Where sources differ on a parameter (e.g., dose), each value is given with its source.
* 22.5 Each dose is cited to its source (e.g., a clinical guideline, a trial regimen, the product label, or a named practitioner).
* 22.6 The section states once, at its start, that other parameters without a citation (e.g., timing, cycling, titration steps) reflect common practice.
* 22.7 Where possible, the expert or clinic that popularized each approach is cited
* 22.8 Best time of day for the intervention is discussed

* 22.9 For supplements/medications: the expected half-life of the compound in the human body is discussed
* 22.10 For supplements/medications: whether to take as a single dose or split doses is discussed

* 22.11 Genetic polymorphisms that may influence protocol or dose choice are discussed (e.g., APOE4, MTHFR, COMT, pharmacogenetically relevant variants)
* 22.12 Known sex-based differences in response, dosing, or efficacy are discussed
* 22.13 Age-related considerations are discussed (including for those at the older end of the target range)
* 22.14 Baseline biomarker levels are discussed as a factor influencing response
* 22.15 Pre-existing health conditions that may influence response are discussed
* 22.16 Each protocol item is presented as a bulleted item with a short bold label followed by descriptive explanation

* 22.17 Each item is at most 40 words


## 23. Discontinuation & Cycling

* 23.1 Whether the intervention is meant to be lifelong or short-term is addressed.
* 23.2 If the intervention is a combination, whether the agents are stopped together or separately is addressed
* 23.3 Known withdrawal effects (if any) are discussed
* 23.4 Tapering-off protocol is discussed (if applicable)
* 23.5 Whether cycling is recommended for maintaining efficacy is addressed
* 23.6 Each discontinuation or cycling consideration is presented as a bulleted item with a short bold label followed by descriptive explanation

* 23.7 Each item is at most 40 words

## 24. Sourcing and Quality

* 24.1 Source, purity, and formulation considerations are addressed.
* 24.2 If the intervention is a combination, source, purity, and formulation considerations are addressed for each agent
* 24.3 What to look for is explained (e.g., third-party testing, specific nutrient forms)
* 24.4 Reputable brands or compounding pharmacies are mentioned where relevant
* 24.5 If the section is not applicable to the intervention, this is briefly noted
* 24.6 Each sourcing consideration is presented as a bulleted item with a short bold label followed by descriptive explanation

* 24.7 Each item is at most 45 words



## 25. Practical Considerations

* 25.1 Time to effect is discussed: how long does it typically take to observe benefits?
* 25.2 Common pitfalls are discussed: what mistakes do people commonly make?
* 25.3 Regulatory status is addressed if applicable (e.g., off-label use, FDA regulation)
* 25.4 Cost and accessibility are briefly noted if the intervention is exceptionally expensive or difficult to access
* 25.5 Each consideration is presented as a bulleted item with a short bold label followed by descriptive explanation (e.g., "**Time to effect:**")

* 25.6 Each item is at most 45 words


## 26. Interaction with Foundational Habits

* 26.1 Interaction with sleep is analyzed (e.g., Can it disrupt sleep? Improve sleep quality?)
* 26.2 Interaction with nutrition is analyzed (e.g., Best with a specific diet? Depletes nutrients?)
* 26.3 Interaction with exercise is analyzed (e.g., Blunts hypertrophy? Timing around workouts?)
* 26.4 Interaction with stress management is analyzed (e.g., Affects cortisol or stress response?)
* 26.5 Each interaction is presented as a bulleted item with a bold label (Sleep, Nutrition, Exercise, Stress management) followed by a descriptive explanation
* 26.6 Each interaction states the direction of the interaction (direct, indirect, none, potentiating, blunting)
* 26.7 Each interaction states the proposed mechanism where known
* 26.8 Each interaction states specific practical considerations where applicable (e.g., foods to include or avoid, timing relative to dosing, technique variants, named studies)

* 26.9 Each item is at most 55 words


## 27. Monitoring Protocol & Defining Success

* 27.1 Baseline labs and tests are specified (what to do before starting).
* 27.2 If the intervention is a combination, the baseline labs and tests include any test required by a single agent
* 27.3 Ongoing labs and tests are specified with monitoring frequency.
* 27.4 If the intervention is a combination, the ongoing labs and tests include any test required by a single agent
* 27.5 Lab tests are presented in a table with the following columns: Biomarker, Optimal Functional Range, Why Measure It?, Context/Notes
* 27.6 An optimal functional range is given only when a source can be named (e.g., a guideline, a trial, or a named practitioner); the source is named in the cell and cited in the Context/Notes column.
* 27.7 Where the cell gives an optimal functional range, the standard reference range is included in the Context/Notes column.
* 27.8 Where no source names an optimal functional range, the cell gives the standard reference range, marked "(standard reference range)".
* 27.9 A guideline or treatment target, a diagnostic or screening cutoff, a risk category or a questionnaire score band (e.g., blood pressure below 120/80 mm Hg, LDL below 100 mg/dL) is not a standard reference range and is never marked "(standard reference range)"; the cell gives it with its source, and the Context/Notes column cites it.
* 27.10 Where no source names an optimal functional range, no standard reference range exists, and no guideline target, cutoff, risk category or score band applies, the cell says "No established target" followed by what to track instead (e.g., change from the individual's own baseline).

* 27.11 The "Why Measure It?" column provides extremely concise explanations
* 27.12 Each biomarker is either a safety check (a result that stops or changes use) or a marker the intervention is expected to change.

`A biomarker that is neither is omitted (e.g., general health or longevity panels, or markers the ER itself says the intervention does not affect).`

* 27.13 For each biomarker, the "Why Measure It?" column says whether it is a safety check or a marker the intervention is expected to change.
* 27.14 The Context/Notes column covers relevant details such as fasting requirements, best paired tests, and time-of-day considerations
* 27.15 Qualitative markers are discussed (e.g., sleep quality, energy levels, cognitive clarity)

* 27.16 Baseline testing is introduced with a descriptive statement outside the biomarker table (not only implied by the table's contents)
* 27.17 Ongoing monitoring is introduced with a cadence statement specifying timepoints (e.g., "at 1 week, 4 weeks, then every 3–6 months" or "every 6–12 months")
* 27.18 Qualitative markers are presented as a bulleted list

* 27.19 If the section is not applicable to the intervention, this is briefly noted

* 27.20 The baseline and ongoing narrative outside the biomarker table is 100–150 words


## 28. Emerging Research

* 28.1 Content is framed for the target audience (see 1.13), not as population-level outcomes.

* 28.2 Major ongoing clinical trials are mentioned (e.g., from clinicaltrials.gov)

`Ongoing trials are found with "fh_clinicaltrials_search_studies" (the intervention, status ongoing); each one mentioned is linked by its NCT ID (5.6).`

* 28.3 Areas of future research that could change current understanding are noted
* 28.4 Emerging research is presented from all relevant directions — studies that could strengthen and studies that could weaken the case for the intervention are both included

* 28.5 Ongoing trials are presented with a descriptive title or aim, the NCT ID as a hyperlink (or a note if no NCT ID exists), and key details such as participant count, phase, or primary endpoint where available
* 28.6 Each ongoing trial states what a positive and a null result would change in the conclusion.
* 28.7 A trial whose registered completion date has passed is shown with its status (e.g., "completed 2025, no results published"), not as ongoing.
* 28.8 If a trial has published results, they are reported.

`Use "fh_clinicaltrials_get_study_record" for the trial's result publications, and "fh_citing_articles" for its main publication to find later follow-up publications.`

* 28.9 If a trial has published results that bear on a benefit or risk, they are also cited in that benefit or risk item (16.17 / 18.18).
* 28.10 Future research areas reference specific studies or meta-analyses by author/year with a hyperlink where relevant published evidence exists
* 28.11 Emerging Research entries are presented as bulleted items beginning with a short bold label

* 28.12 For clinicaltrials.gov links: the NCT ID resolves to a trial related to the intervention

`Use "fh_clinicaltrials_get_study_record" to retrieve the study record for the NCT ID and check that the study title, condition, and intervention relate to the ER's claim.`

* 28.13 Each item is at most 55 words


## 29. Conclusion

* 29.1 The conclusion is a cohesive summary of the document as a whole
* 29.2 It is framed for the target audience (see 1.13)
* 29.3 It reflects what the intervention is, the main benefits, the main risks and considerations
* 29.4 If the intervention is a combination, the conclusion addresses the agents given together, not each agent separately
* 29.5 It reflects on the overall quality of the evidence base
* 29.6 It names any conflict of interest identified in the document

* 29.7 It is 150–250 words
* 29.8 It is consistent with the evidence levels assigned in the Benefits and Risks sections
* 29.9 Where evidence is uncertain, the conclusion conveys that uncertainty

* 29.10 It DOES NOT introduce new evidence or claims not previously discussed
* 29.11 It DOES NOT use acronyms that would require glossary expansion or technical classifications that require specialist knowledge, uses plain-language terms instead

`For the conclusion section, the test is not whether a word looks technical, but whether a non-specialist would use it unprompted and know its exact meaning — this also catches ordinary-looking clinical-register words (e.g., "adjunct" → "add-on", "hormetic" → "brief beneficial stress", "potentiate" → "strengthen", "modality" →  "type/method").`

* 29.12 It DOES NOT cite specific trials (names, years, sample sizes, p-values)
* 29.13 It DOES NOT cite effect sizes, relative risks, or statistical results

* 29.14 It DOES NOT use prescriptive or advisory language — it summarizes evidence, not what anyone should do
* 29.15 It DOES NOT address the reader directly

* 29.16 It DOES NOT force a pro-vs-con structure or equal treatment of competing positions
* 29.17 It DOES NOT state what further evidence is needed or what should be done
* 29.18 It DOES NOT frame its takeaway around an average-risk or general population
* 29.19 It DOES NOT close on generic cautions that apply to a population the reader is not part of
* 29.20 It DOES NOT characterize any position on the intervention as the accepted, mainstream, or settled view
* 29.21 It DOES NOT frame one position as the default and the other as requiring extra justification

* 29.22 The conclusion section ends with a line stating "**\[Top]\(#top) - \[Benefits]\(#expected-benefits) - \[Risks]\(#potential-risks--side-effects) - \[Protocol]\(#therapeutic-protocol)**"
* 29.23 The ending line is preceded by a blank line

`The checklist items for the motivation section come after all other content sections, although the motivation section itself is the first section of the document. The motivation is written last, after all other sections are completed, so that it accurately reflects the full scope of the review.`

## 30. Motivation

* 30.1 The motivation section is located after the title and frontmatter but before all other sections
* 30.2 A statement by the author that the section was only written after the rest of the document was written to have the full scope of the topic is placed inside an HTML comment

* 30.3 The section provides a brief overview of the topic
* 30.4 The section covers the essential aspects of the topic
* 30.5 The section is a concise, accessible introduction
* 30.6 The purpose and focus of the document are clearly explained
* 30.7 The motivation does NOT jump to conclusions or preempt the analysis results
* 30.8 The motivation does NOT state or imply the direction of any result (e.g., "matched", "outperformed", "reduced", "caused fewer side effects", "linked to better…"), with or without numbers
* 30.9 The motivation does NOT characterize any position on the intervention as the accepted, mainstream, or settled view — it presents the debate neutrally

* 30.10 Where relevant, the motivation connects the intervention to the health and longevity lens of the target audience (see 1.13)

* 30.11 The motivation consists of three paragraphs
* 30.12 First paragraph explains in plain language what the intervention is and why it is of interest
* 30.13 Second paragraph gives additional context — e.g., historical use, prevalence, or a single headline finding that motivates the review — stated as what was studied or why it drew interest, never as its outcome
* 30.14 The final paragraph is a crisp statement of what this review examines and why
* 30.15 The final paragraph does not use evaluative or advisory language — it states what the review
  examines, not what anyone should do

* 30.16 The motivation is 150–200 words

* 30.17 DOES NOT use acronyms that would require glossary expansion or technical classifications that require specialist knowledge, uses plain-language terms instead

`For the motivation section, the test is not whether a word looks technical, but whether a non-specialist would use it unprompted and know its exact meaning — this also catches ordinary-looking clinical-register words (e.g., "adjunct" → "add-on", "hormetic" → "brief beneficial stress", "potentiate" → "strengthen", "modality" →  "type/method").`

* 30.18 DOES NOT parenthetically define standard terms (e.g., "CRP (C-reactive protein, a general marker of systemic inflammation)")
* 30.19 Parenthetical alternate names are acceptable when introducing the intervention. E.g., "Niacin (vitamin B3)"
* 30.20 DOES NOT cite specific trials (names, years, sample sizes, p-values)
* 30.21 DOES NOT cite effect sizes, relative risks, or statistical results
* 30.22 DOES NOT contain exhaustive mechanism-of-action descriptions; a single sentence on the primary mechanism is sufficient
* 30.23 DOES NOT list every health domain the intervention touches, mentions the most notable 2–3 at most
* 30.24 DOES NOT mention specific influencers, podcasters, or biohackers (e.g., "Peter Attia recommends…")

* 30.25 The motivation section ends with a line stating "**\[Benefits]\(#expected-benefits) - \[Risks]\(#potential-risks--side-effects) - \[Protocol]\(#therapeutic-protocol) - \[Conclusion]\(#conclusion)**"
* 30.26 The ending line is preceded by a blank line

## 31. Claim Verification

`This section scores the ## Claim Verification table of step 4 and the label and trial rows of the ## Source Library table of step 3. When [claim_check] is off (step 1), items 31.1–31.3 are N/A, their comment the [verify_error].`

* 31.1 The `## Claim Verification` table has one row for every claim of the ER and every library source it is cited to, in document order, each with a `Result`
* 31.2 No row of the `## Claim Verification` table has `Result` 🔴
* 31.3 Rows with `Result` 🟡 are named by their line numbers in the Comments column of this item; this item always passes
* 31.4 Every cited drug label has a `## Source Library` row with `Full Text` 🟢 and no error; N/A if the ER cites no drug label
* 31.5 Every cited trial record has a `## Source Library` row with `Full Text` 🟢 and no error; N/A if the ER cites no trial record

`Each failing row of 31.2, 31.4 or 31.5 is one ## Issues entry with its line number, the claim (or the label or NCT ID) and the source. Its fix follows from the row's Comment:`

| Row's `Comment` contains        | Fix in the Issues entry                                                                                 |
| ------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `corrected`                     | Read the corrections (`fh_library_read` with section "Corrections"): replace a figure a correction replaced with the corrected one, else correct the claim to what the source states; citation stays |
| `no abstract and no full text`  | The source holds nothing to verify: cite another source for the claim                                   |
| an error (label or trial row)   | The error as given                                                                                      |
| anything else                   | Correct the claim to what the source states, or remove that source's citation                          |


## 32. End of Document

* 32.1 The document does not include content past the conclusion

`DO NOT remove the <section> tags below. They are used for internal linking and must remain in place`

<section id="iterations" markdown="1"></section>

`DO NOT add any extra text to the heading of the Issues section.`
`The heading must be exactly as given below: "## Issues " followed by [audit_date] reformatted as %m/%d/%Y %H:%M (e.g., "## Issues 10/24/2026 14:30")`

## Issues [audit_date reformatted as '%m/%d/%Y %H:%M']

`List any issues identified during the audit here. Format described in the "Documentation" section.`
