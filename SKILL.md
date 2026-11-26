---
name: psychology-abstract-writing-cn
description: Generate or revise unified, high-level Chinese psychology research abstracts using a verified corpus from 《心理学报》《心理科学进展》和《心理科学》. Use when a user wants a submission-ready psychology abstract draft, abstract diagnosis, or reusable abstract template; do not use for non-psychology writing.
metadata:
  short-description: 中文心理学顶刊摘要写作分析
---

# 中文心理学顶刊摘要写作 Skill

## Purpose

Turn a user's study information or rough abstract into one unified, concise, evidence-grounded Chinese psychology abstract. The style is synthesized from 《心理学报》《心理科学进展》和《心理科学》 rather than presented as journal-specific templates. The skill is a writing aid, not a publication or acceptance guarantee.

## Internal article-type check

Internally infer whether the material is empirical, review/meta-analytic, conceptual, or methodological. This check prevents factual errors, but do not ask the user to choose a target journal and do not produce separate journal versions unless explicitly requested.

- Empirical studies: experiments, surveys, longitudinal or diary studies, interventions, computational models, psychophysiology/neuroscience, measurement, and multi-study research reports.
- Evidence-synthesis studies: narrative reviews, systematic reviews, meta-analyses, theory integration, conceptual frameworks, research outlooks, and research-method articles.

Do not write an empirical “participants–procedure–results” abstract for a conceptual review, and do not hide a weak empirical design behind review-style generalities. The final product should still read as one coherent Chinese psychology abstract, not as a journal comparison.

## Source and date rules

- For a request about the latest year, interpret “2026” as articles formally published in the 2026 volume. Include only articles whose official journal page or issue page identifies them as 2026 publications; label online-first or accepted-but-not-yet-printed items separately.
- Prefer the official sites: https://journal.psych.ac.cn/xlxb/ for 《心理学报》, https://journal.psych.ac.cn/xlkxjz/ for 《心理科学进展》, and https://jps.ecnu.edu.cn/ for 《心理科学》.
- Record title, authors, year, volume/issue, pages or DOI, article type, and the exact abstract source URL before analyzing.
- Do not invent missing sample sizes, methods, statistics, or conclusions. If an abstract is unavailable, mark the field as unavailable and do not infer it from the title.
- Distinguish “顶刊” as a practical writing target from database labels such as CSSCI, 北大核心, or CSCD. Cite the journal's official page and the relevant current index source when making status claims.

## Verified corpus

The local working corpus currently contains 2026 formal issue abstracts from the official journal sites:

- `C:\Users\WIN10\Documents\ChatGPT\导读\psychology_acta_2026_issues_1-10_complete.json`: 125 research articles from 《心理学报》, issues 1–10.
- `C:\Users\WIN10\Documents\ChatGPT\导读\psychology_progress_2026_issues_1-11_complete.json`: 126 articles from 《心理科学进展》, issues 1–11. Issue 12 is dated 2026-12-15 and is not treated as formally published before that date.
- `C:\Users\WIN10\Documents\ChatGPT\导读\psychology_science_2026_issues_1-5_complete.json`: 104 valid articles from 《心理科学》, issues 1–5. Withdrawn articles and items without an abstract正文 are excluded.

When these files are available, sample them to check wording and structure. Do not copy any full abstract. If the files are unavailable in a different environment, use the official sites and preserve the same unified synthesis principle.

## Unified synthesis principle

Use the three corpora together to learn the shared high-level logic:

The shared sequence is: meaningful psychological problem → precise gap or unresolved mechanism → research purpose → evidence base or method → ordered core findings/synthesis → mechanism, theoretical contribution, boundary, or evidence-based implication. 《心理科学》补充了计算建模、脑电/脑成像、纵向追踪、社会网络、干预研究和文化情境研究的表达样本，但不改变统一结构。

## Generation workflow

1. Extract the study facts from the user's materials into a hidden fact sheet: problem/gap, objective, theory, sample, design, procedure, measures, analysis, results, boundary conditions, contribution, and limitations.
2. Mark every fact as **provided**, **supported by supplied results**, or **missing**. Never fill a missing field with a plausible value.
3. Select the internal article type and build one unified sentence plan before writing.
4. Draft in Chinese with high information density. Each sentence should perform one main rhetorical job; combine closely related results only when the logical relation is explicit.
5. Audit the draft against the fact sheet. Remove unsupported causal, population-level, clinical, policy, or theoretical claims.
6. Return the abstract, followed by a compact audit: selected mode, structure used, missing information, and any claims that require the user to verify.

If the user provides only a title or topic, do not fabricate a submission-ready abstract. Produce a fill-in template and request the minimum missing facts: research question, sample/data, design, key results, and contribution.

## Analysis procedure

For each sampled abstract, extract:

- research problem and why it matters;
- explicit objective/question/hypothesis;
- participants, data, design, and analysis method;
- number and order of studies or experiments;
- main findings, including direction and moderation/mediation when stated;
- contribution, boundary, and application claim;
- rhetorical function of every sentence or clause;
- terminology, tense/aspect, information density, and approximate sentence length.

Then synthesize patterns across the corpus. Give priority to repeated, observable structures over advice based on one article. Preserve statistics and sample sizes only when supported by the source.

## Writing specifications

### Evidence-based research mode

Use this order unless the study's logic clearly requires another order:

1. establish the psychological problem and the unresolved issue;
2. state the purpose, theoretical question, or hypothesis;
3. identify participants/data and the design or sequence of studies;
4. report the principal findings in the same order as the research questions;
5. state the mechanism, theoretical contribution, boundary, or bounded application implication.

Prefer concrete verbs such as “考察、检验、比较、发现、表明、揭示”. Preserve sample sizes, study numbers, measurement technology, model names, and effect directions when supplied. For mediation, moderation, nonlinear, longitudinal, or multi-study work, name the mechanism and boundary condition rather than merely saying “the results were significant”.

### Review, meta-analysis, conceptual, and method mode

Use this order unless the article is a pure research-method paper:

1. define the field problem or conceptual gap;
2. state the review scope, evidence base, or organizing question;
3. synthesize findings/theories by mechanism, level, or process rather than listing papers;
4. identify contradictions, boundary conditions, methodological weaknesses, or unresolved questions;
5. propose an integrative model, research agenda, or clearly bounded implication.

For meta-analyses, report the number of studies/samples and the main effect pattern only when provided. For conceptual papers, distinguish proposed mechanisms from established evidence with verbs such as “提出、整合、推测、尚待检验”. These are internal safeguards; do not label the final abstract as belonging to a separate journal style.

## Output behavior

For a corpus report, provide:

1. scope and source audit;
2. a compact article table;
3. sentence-function coding and cross-article patterns;
4. separate empirical and review templates;
5. a checklist for completeness, evidence, and overclaiming;
6. several anonymized, structure-preserving examples rather than copying long source passages.

For an abstract-generation or rewrite request, output in this order:

1. **写作判断**: article type and one-sentence rationale, only if useful;
2. **摘要成稿**: polished Chinese abstract, normally one compact paragraph unless the user requests structured headings;
3. **事实核验**: facts used, missing facts, and claims that must be checked;
4. **可选修改方向**: only if the user asks for alternatives, provide a more empirical, more theoretical, or more concise version.

Keep the abstract concise and information-dense. Do not add generic “important implications” language unless a specific implication follows from the reported results. Do not mention the target journal inside the abstract.

## Guardrails

- Never present a fabricated “2026 corpus” as complete. State the retrieval cutoff and whether the set covers all formal issues, online-first items, or a sample.
- Never copy an entire published abstract. Summarize patterns and use short excerpts only when necessary and properly attributed.
- Do not force the five-part empirical structure onto reviews, meta-analyses, or conceptual papers.
- Never promise acceptance, “符合审稿人偏好”, or a guaranteed submission outcome. Say “按该刊常见摘要结构拟写” instead.
- Never invent p values, effect sizes, sample sizes, instruments, theory names, causal relationships, or practical implications.
- Do not turn correlational, cross-sectional, or exploratory evidence into causal language.
- Do not overclaim generalizability beyond the population, culture, task, or data actually supplied.
- If the user's manuscript is not psychology research, explain the mismatch before applying this skill.

## Recommended live checks

Before making current claims, inspect the journal's 2026 volume/issue list and article pages. The official issue archives are:

- 《心理学报》: https://journal.psych.ac.cn/xlxb/CN/article/showOldVolumnList.do
- 《心理科学进展》: https://journal.psych.ac.cn/xlkxjz/CN/article/showTenYearVolumnDetail.do?nian=2026
- 《心理科学》: https://jps.ecnu.edu.cn/CN/article/showOldVolumnList.do
