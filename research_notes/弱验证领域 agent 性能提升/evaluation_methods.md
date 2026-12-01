# Evaluation methods for agents in weak-verification domains ("verification substitutes"), state as of late 2026

> Research-method note for the report writer (not a finding): in this session most primary hosts (arxiv.org, openai.com, mercor.com, vals.ai, metr.org, safe.ai, snorkel.ai) were blocked for full-page fetch. Only the Anthropic engineering post was read in full. Everything else below comes from web-search result summaries/snippets of the linked primary pages. Numbers marked **[snippet]** were not checked against the full primary text; numbers marked **[full text]** were. Where the search layer itself flagged a number as coming from a secondary source, that is stated inline.

## Key Question 1: What benchmarks exist for open-ended, hard-to-verify agent work, and how exactly does each grade outputs?

### Takeaway
By late 2026 there are three dominant grading designs: (a) blind expert pairwise comparison against a human deliverable (GDPval), (b) expert-written rubrics of binary criteria scored by a calibrated LLM judge (APEX-Agents, HealthBench, PaperBench, PRBench/ProfBench, Vals Finance Agent, BigLaw Bench), and (c) pure human majority-vote judgement of "would a client accept this" (Remote Labor Index). Benchmarks that want cheap, reliable grading still deliberately engineer tasks to be "hard to solve, easy to verify" (BrowseComp) or use environment-state checkpoints (TheAgentCompany).

### Cited Findings

**OpenAI GDPval (Oct 2025; ICLR 2026) — blind expert pairwise vs. human deliverable**
- Primary metric is head-to-head human expert comparison: a domain expert sees two unlabeled deliverables (model's and a human professional's) and records win / tie / loss; headline metric is win rate (or wins+ties). [snippet] — [GDPval paper, arXiv 2510.04374](https://arxiv.org/html/2510.04374v1)
- OpenAI open-sourced a 220-task "gold subset" and runs an experimental automated grader service (evals.openai.com) for it, trained to approximate expert judgments at lower cost; the human comparison remains the primary metric. [snippet] — [GDPval paper PDF](https://cdn.openai.com/pdf/d5eb7428-c4e9-4a33-bd86-86dd4bcf12ce/GDPval.pdf); [ICLR 2026 slides](https://iclr.cc/media/iclr-2026/Slides/10008039_VxIDLgu.pdf)
- 2025 paper result: best model was Claude Opus 4.1 with 47.6% win/tie rate vs. human experts on the gold subset. [snippet] — [GDPval paper](https://arxiv.org/html/2510.04374v1)
- ICLR 2026 slide deck: updated frontier models are above the 50% parity line, top model ~74%; a ~5 percentage-point gain in GPT-5 win rate came from added reasoning effort, prompting and scaffolding. [snippet; single slide deck] — [ICLR 2026 slides](https://iclr.cc/media/iclr-2026/Slides/10008039_VxIDLgu.pdf)
- GPT-5.5 launch (23 Apr 2026): OpenAI's table reports GDPval wins-or-ties of 84.9% for GPT-5.5, 83.0% for GPT-5.4; a third-party comparison table lists Claude Opus 4.7 at 80.3% and Gemini 3.1 Pro at 67.3%. Self-reported by OpenAI at launch configuration; no independent re-run found. GDPval covers 44 occupations. [snippet] — [OpenAI: Introducing GPT-5.5](https://openai.com/index/introducing-gpt-5-5/)
- Artificial Analysis runs its own derivative, "GDPval-AA" (uses OpenAI's GDPval dataset, reports Elo rather than win-rate vs. humans); GPT-5.5 ranked first with Elo 1785, ~30 points ahead of Claude Opus 4.7 (max). [snippet] — [Artificial Analysis, 23 Apr 2026](https://artificialanalysis.ai/articles/openai-gpt5-5-is-the-new-leading-AI-model/)
- Epoch AI hosts a GDPval tracking page. — [Epoch AI GDPval](https://epoch.ai/benchmarks/gdpval)

**Mercor APEX-Agents (Jan 2026; v1.1 Sep 2026) — expert binary rubric + LLM judge on final outputs**
- 33 "worlds", 480 tasks with grading rubrics, open-sourced; domains include investment banking, consulting, corporate law. [snippet] — [APEX-Agents paper, arXiv 2601.14242](https://arxiv.org/pdf/2601.14242); [Mercor blog, 21 Jan 2026](https://www.mercor.com/blog/introducing-apex-agents/)
- Each task has an expert-written rubric of 1–10 binary pass/fail criteria (~4 on average); a judge LLM checks each criterion against the agent's output and artifacts. Judge reported as Gemini 3 Flash with 98.5% accuracy against human-labeled ground truth; judge does not see trajectories. [snippet] — [Mercor methodology](https://www.mercor.com/apex/methodology/); [arXiv 2601.14242](https://arxiv.org/pdf/2601.14242)
- Headline metric Pass@1 = share of tasks where a single attempt satisfies 100% of the rubric; at launch even the top agents scored under 25%. [snippet] — [arXiv 2601.14242](https://arxiv.org/pdf/2601.14242); press coverage: [TechCrunch, 22 Jan 2026](https://techcrunch.com/2026/01/22/are-ai-agents-ready-for-the-workplace-a-new-benchmark-raises-doubts/)
- APEX-Agents 1.1 (8 Sep 2026): Mercor states the original binary, inclusion-only rubrics "give an advantage to models that scattergun answers"; the team hand-labeled 1,407 rubric items from 337 trajectories to tune grading and reported significant increases in accuracy and detection on a held-out set of 354 items. [snippet] — [Mercor: Introducing APEX-Agents 1.1](https://mercor.com/blog/introducing-apex-agents-1-1/)
- A Sep 2026 Mercor investment-banking leaderboard page lists Gemini 3.7 Flash (High) at 77.1% under the "Loop" harness — different version/harness/scope, not comparable to the <25% launch figure. [snippet] — [Mercor IB leaderboard page](https://www.mercor.com/resources/apex/best-ai-models-for-investment-banking-analysts/)
- Epoch AI tracks APEX-Agents. — [Epoch AI APEX-Agents](https://epoch.ai/benchmarks/apex-agents)

**Remote Labor Index (Scale AI + CAIS, Oct 2025) — human evaluators, "would this be accepted as commissioned work"**
- Metric "automation rate" = share of real freelance projects where the AI deliverable is judged at least as good as the human gold standard. Each deliverable scored on a 3-point scale (1 fails, 2 meets standard, 3 exceeds); 2 or 3 counts as automated. Majority vote of three independent evaluators; 94.4% inter-annotator agreement on the automation-rate metric. [snippet] — [RLI paper, arXiv 2510.26787](https://arxiv.org/html/2510.26787v1); [Scale RLI leaderboard](https://scale.com/leaderboard/rli)
- Launch result: best agent automated 2.5% of projects (others ~1.7–2.1% per a secondary summary). [snippet] — [arXiv 2510.26787](https://arxiv.org/pdf/2510.26787)
- Later CAIS post (date not confirmed by me): with newer models plus stronger scaffolding, top automation rate 15.8% ("Fable 5"), Opus 4.8 at 8.3%, GPT-5.5 at 6.3%. Search layer could not independently confirm; check the leaderboard. [snippet, unverified] — [CAIS: A Significant Increase in Digital Labor Automation](https://safe.ai/blog/significant-increase-in-digital-labor-automation)
- Scope exclusions: projects requiring client interaction (customer service, tutoring), physical labour, or long-term evaluation (e.g., SEO); no confidence interval reported for automation rate. [snippet] — [arXiv 2510.26787](https://arxiv.org/html/2510.26787v1)

**OpenAI PaperBench (Apr 2025; ICML 2025) — hierarchical expert rubric + LLM judge**
- 20 ICML papers; each has a manually created hierarchical rubric; 8,316 individually gradable leaf outcomes in total. [snippet] — [PaperBench, arXiv 2504.01848](https://arxiv.org/html/2504.01848v3); [PMLR](https://proceedings.mlr.press/v267/starace25a.html)
- "SimpleJudge" grades each rubric leaf independently, restricting context to the ten most relevant submission files. Validated on a separate "JudgeEval" set of human gold labels: o3-mini-high with scaffolding F1 = 0.83; GPT-4o 0.73; o1 0.84. [snippet] — [arXiv 2504.01848](https://arxiv.org/html/2504.01848v3)
- Judge cost: ~$66 per submission with o3-mini (~$10 for the Code-Dev variant); o1 as judge ~$830 per paper. [snippet] — [arXiv 2504.01848](https://arxiv.org/html/2504.01848v3)
- Headline framing in secondary coverage: best agents ~21% vs. ~41% for human ML PhDs. [secondary] — [Galileo summary](https://galileo.ai/blog/what-is-paperbench-openai-benchmark-ai-research-replication)

**OpenAI HealthBench (May 2025) — physician-written per-conversation rubrics + model grader**
- 48,562 unique physician-written rubric criteria across the conversations; a model-based grader, validated against physician judgment, scores each response criterion by criterion. [snippet] — [HealthBench, arXiv 2505.08775](https://arxiv.org/html/2505.08775v1)
- Authors report model–physician agreement comparable to physician–physician agreement. A follow-up paper reports HealthBench's grader (GPT-4.1) macro F1 = 0.709 and inter-physician macro F1 of 0.57–0.73 across themes, attributing much of the ceiling to physician disagreement rather than model error. [snippet; 0.709 is via secondary paper] — [Decomposing Physician Disagreement in HealthBench, arXiv 2602.22758](https://arxiv.org/pdf/2602.22758)
- Meta-evaluation uses 34 "consensus criteria" with binary met/not-met physician labels (summaries cite 60,896 physician judgments / 29,511 graded responses). [snippet] — [arXiv 2602.22758](https://arxiv.org/pdf/2602.22758)

**DeepResearch Bench (Jun 2025, USTC) — reference-based LLM judging of reports + citation verification**
- Two frameworks: RACE (Reference-based Adaptive Criteria-driven Evaluation: comprehensiveness, insight, instruction-following, readability) and FACT (extract statement–URL pairs, dedupe, fetch the cited page, binary "supported?" decision per pair). [snippet] — [DeepResearch Bench, arXiv 2506.11763](https://arxiv.org/pdf/2506.11763); [project site](https://deepresearch-bench.github.io)
- Human-consistency validated with domain-expert annotators (three experts independently scored reports from four agents on Chinese tasks). [snippet] — [arXiv 2506.11763](https://arxiv.org/pdf/2506.11763)
- Judge models have been swapped over time: originally Gemini-2.5-Pro (RACE) / Gemini-2.5-Flash (FACT); README now defaults to GPT-5.5 (RACE) / GPT-5.4-mini (FACT), and after 1 June 2026 only the GPT-5.5-judged leaderboard is maintained. [snippet] — [DeepResearch Bench README](https://raw.githubusercontent.com/Ayanami0730/deep_research_bench/main/README.md)

**OpenAI BrowseComp (Apr 2025) — "hard to find, easy to verify" short answers**
- Designed around "asymmetry of verification": questions hard to solve but with short checkable answers; an LLM grader checks semantic equivalence to the reference using the same grading prompt as Humanity's Last Exam. [snippet] — [OpenAI BrowseComp](https://openai.com/index/browsecomp/); [arXiv 2504.12516](https://arxiv.org/html/2504.12516)
- Acknowledged limits: unclear correlation with open-ended real user queries; reference answers are correct but other valid answers may exist; when human trainers solved questions, their answer matched the reference 86.4% of the time. [snippet] — [arXiv 2504.12516](https://arxiv.org/html/2504.12516)

**TheAgentCompany (CMU, Dec 2024; NeurIPS 2025) — checkpoints: programmatic state checks + LLM evaluators**
- Simulated software company; tasks decomposed into weighted checkpoints; evaluation mixes programmatic checks of environment state with LLM-based evaluators using predefined rubrics for unstructured deliverables. Partial score = 0.5 × (checkpoint fraction) + 0.5 × (full completion). [snippet] — [TheAgentCompany, arXiv 2412.14161](https://arxiv.org/html/2412.14161v3)
- Best reported: Gemini 2.5 Pro 30.3% full completion / 39.3% partial score (earlier version: Claude 3.5 Sonnet 24% / 34.4%). [snippet] — [arXiv 2412.14161](https://arxiv.org/html/2412.14161v3)

**Vals AI — finance and legal**
- Finance Agent v2.1 (page dated 19 Oct 2026): top model listed as "Claude Opus 5.5" at 67.85%; v2.1 introduced a new "judge jury", a grading prompt updated to handle hedged answers, and question/rubric fixes after expert review. An earlier v2 snapshot (16 Oct) listed "Gemini 4 Argon" first at 65.40%. [snippet] — [Vals Finance Agent v2.1](https://www.vals.ai/benchmarks/fabv2-1); [Vals Finance Agent](https://vals.ai/benchmarks/finance_agent)
- v2 has 927 expert-reviewed questions with public / private-validation / held-out test splits; agents get search/fetch tools and a two-hour limit per task. [snippet] — [Vals Finance Agent v2.1](https://www.vals.ai/benchmarks/fabv2-1)
- A third-party paper describes FAB v2 scoring as severity-weighted partial credit with "dealbreaker" gating, with frontier models under 40% on perfect-answer scoring. [snippet, third-party description] — [GAUGE: Grading Agent-Built Financial Models Without a Golden Answer, arXiv 2607.24889](https://www.alphaxiv.org/abs/2607.24889)
- Vals Legal AI Report (VLAIR, Feb 2025): seven tasks (data extraction, document Q&A, summarization, redlining, transcript analysis, chronology generation, EDGAR research) with a human "lawyer baseline" from a US law firm; an automated evaluation framework applied for consistency. Harvey matched or beat the lawyer baseline on five tasks (e.g., 94.8 on Document Q&A). [snippet] — [Vals VLAIR Feb 2025](https://www.vals.ai/industry-reports/vlair-2-27-25); [LawNext, Feb 2025](https://www.lawnext.com/2025/02/legal-ai-tools-show-promise-in-first-of-its-kind-benchmark-study-with-harvey-and-cocounsel-leading-the-pack.html)
- VLAIR legal research (Oct 2025): 210 questions, nine research types; weighted criteria with accuracy 50% and "appropriateness" 10%; legal-specific and generalist AI both ~80% accuracy, nine points above lawyers. [snippet] — [Vals VLAIR Oct 2025](https://www.vals.ai/industry-reports/vlair-10-14-25); [LawNext, Oct 2025](https://www.lawnext.com/2025/10/vals-ais-latest-benchmark-finds-legal-and-general-ai-now-outperform-lawyers-in-legal-research-accuracy.html)

**Harvey BigLaw Bench (Aug 2024 onward) — bespoke lawyer rubrics, plus an arena**
- Each task has a bespoke rubric measuring Answer Quality (completeness, accuracy, appropriateness) and a separate Source Score for linking claims to source documents. [snippet] — [Harvey: Introducing BigLaw Bench](https://www.harvey.ai/blog/introducing-biglaw-bench); [Harvey: BLB sources](https://www.harvey.ai/blog/biglaw-bench-sources)
- Harvey's open-source docs describe rubrics as equally weighted pass/fail criteria graded individually by an LLM judge; Harvey also runs "BigLaw Bench Arena", scaled expert pairwise comparison. [snippet] — [harvey-labs eval-strategies](https://raw.githubusercontent.com/harveyai/harvey-labs/main/docs/eval-strategies.md); [Harvey: BLB Arena](https://www.harvey.ai/blog/introducing-biglaw-bench-arena)

**Newer 2025–2026 expert-rubric benchmarks (abstract-level only)**
- ProfBench (ICLR 2026): expert rubrics for Physics PhD, Chemistry PhD, Finance MBA, Consulting MBA tasks; builds cheaper LLM judges; best model (GPT-5-High) 65.9%. — [ProfBench, arXiv 2510.18941](https://arxiv.org/html/2510.18941v1)
- PRBench (finance + law): 1,100 expert-authored tasks, 18,711 expert-curated criteria; authors hold JDs, CFAs or 6+ years' experience. [snippet; exact source link among search results not pinned to one URL — treat as needing verification] — [search hit list incl. arXiv 2604.02368](https://arxiv.org/pdf/2604.02368)
- XpertBench (arXiv Mar 2026): "ShotJudge" — LLM judges calibrated with expert few-shot exemplars to mitigate self-rewarding bias. [snippet; URL attribution uncertain] — [arXiv 2604.02368](https://arxiv.org/html/2604.02368v1)
- Frontier Work (NeurIPS 2026): 250 end-to-end tasks in finance, tax, healthcare, accounting with granular expert rubrics; strongest configuration ("Claude Opus 5 adaptive-max") passes every criterion in only 74 of 750 runs (9.87%). [snippet] — [NeurIPS 2026 listing](https://neurips.cc/virtual/2026/160090)

**METR beyond software**
- METR's time-horizon suite is primarily software engineering, ML and cybersecurity tasks (RE-Bench, HCAST, short software tasks). [snippet] — [METR time horizons](https://metr.org/time-horizons/)
- July 2025 cross-domain analysis: similar exponential trends in other domains but different absolute horizons; agentic computer use (WebArena, OSWorld) was ~50x shorter than other domains as of Mar 2025. [snippet] — [METR, 14 Jul 2025](https://metr.org/blog/2025-07-14-how-does-time-horizon-vary-across-domains)
- METR, Aug 2025: agent PRs that passed human-written tests were not mergeable as-is on manual review (average ~42 minutes of fixing needed) — "automatic scoring ... may overestimate AI agent real-world performance". [snippet] — [METR, 12 Aug 2025](https://metr.org/blog/2025-08-12-research-update-towards-reconciling-slowdown-with-time-horizons)
- METR, Mar 2026: on 296 AI-generated PRs reviewed by active maintainers, merge decisions were ~24% lower than automated SWE-bench pass rates on average; METR notes agents had no chance to iterate on feedback. [snippet] — [METR note, 10 Mar 2026](https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/)

### Inferences
- The benchmarks sort along one axis: how much grading is delegated to a model. RLI (0% model) → GDPval (human primary, model grader experimental) → HealthBench/PaperBench/APEX (expert writes rubric once, model applies it forever) → BrowseComp (task engineered so the model grader only checks string equivalence). Expert time is being moved from grading each output to authoring rubrics once.
- Even coding, the "strong verification" contrast case, shows a ~24% gap between automated pass and maintainer acceptance (METR). Weak-verification domains should be assumed to have an equal or larger gap between rubric pass and real acceptance.
- Scores across versions/harnesses are not comparable (APEX <25% vs 77.1%; RLI 2.5% vs 15.8%; GDPval 47.6% vs 84.9%). Much of the movement is attributable to scaffold/harness/judge changes as well as models; OpenAI itself attributes ~5 points on GDPval to reasoning/prompt/scaffold.
- "Strict all-criteria" metrics (APEX Pass@1, Frontier Work 9.87%, FAB "perfect answer" <40%) give far lower numbers than partial-credit or win-rate metrics on similar work. Choice of aggregation dominates the headline.

### Gaps
- GDPval: I could not retrieve the automated-grader-vs-human agreement numbers, the task count (I recall ~1,320 tasks, 9 sectors, and a ~66% grader–human vs ~71% human–human agreement, plus "~100x faster/cheaper" claims, but none of these were confirmed in this session — do not cite without checking [the paper](https://arxiv.org/pdf/2510.04374)).
- No reliable source found for METR time-horizon measurements on non-software knowledge work in 2026; the only cross-domain analysis found is July 2025.
- tau-bench / tau2-bench (customer service; database end-state comparison, pass^k) details were not retrieved from a primary source; only the Anthropic post's mention is available (see KQ3).
- LMArena / arena-style public voting and its criticisms (e.g., "The Leaderboard Illusion") — no results retrieved; no sourced claims available.
- BigLaw Bench current scores, APEX-Agents 1.1 exact before/after judge accuracy, the precise new rubric design, and the date of the CAIS RLI update were not retrievable (hosts blocked).
- Model names in snippets such as "Fable 5", "Claude Opus 5.5", "Gemini 4 Argon", "Gemini 3.7 Flash" come from search summaries of leaderboard pages I could not open; verify before publishing.

## Key Question 2: How reliable are LLM judges vs human experts? Known failure modes and industry mitigations

### Takeaway
Well-engineered judges applied to narrow, binary, expert-written criteria reach roughly human-level agreement (F1 ~0.7–0.85, or up to ~98% on simple inclusion checks), but that ceiling is set by human–human disagreement, and high judge consistency does not imply validity. The bias picture is shifting in 2026: position and verbosity effects appear small in recent models in some studies, while style bias, rubric gaming ("scattergun" answers) and scale design matter more.

### Cited Findings

**Measured judge–human agreement (named benchmarks)**
- PaperBench: best judge F1 0.83 (o3-mini-high) vs human gold labels; GPT-4o 0.73; o1 0.84 at ~$830/paper vs ~$66 for o3-mini. [snippet] — [arXiv 2504.01848](https://arxiv.org/html/2504.01848v3)
- HealthBench: grader macro F1 0.709 (GPT-4.1) vs inter-physician macro F1 0.57–0.73 by theme. [snippet, via secondary paper] — [arXiv 2602.22758](https://arxiv.org/pdf/2602.22758)
- APEX-Agents: judge (Gemini 3 Flash) 98.5% accuracy vs human-labeled ground truth on binary rubric items; later found the inclusion-only rubric design itself was gameable by scattergun answers, prompting v1.1 regrading with 1,407 hand-labeled items. [snippet] — [Mercor methodology](https://www.mercor.com/apex/methodology/); [APEX-Agents 1.1](https://mercor.com/blog/introducing-apex-agents-1-1/)
- RLI human graders: 94.4% inter-annotator agreement (majority of 3) — the human reference point for a coarse accept/reject judgment. [snippet] — [arXiv 2510.26787](https://arxiv.org/html/2510.26787v1)
- BrowseComp: human trainers matched the reference answer only 86.4% of the time on questions they solved — reference answers themselves are an imperfect ground truth. [snippet] — [arXiv 2504.12516](https://arxiv.org/html/2504.12516)
- Google Chrome's eval guide: "your judge cannot be more aligned than the humans who built it"; 30 high-quality expert labels beat 300 non-expert labels. [snippet] — [Chrome for Developers: Build an expert judge](https://developer.chrome.com/docs/ai/evals/expert-judge)

**Failure modes (2025–2026 studies; all preprints unless noted)**
- "Reliability without Validity" (Jun 2026): 21 judges from nine providers; test–retest reliability >0.95 coexists with severe position bias (>0.10) in two production-deployed judges; verbosity bias small (<0.011) under a single pairwise rubric. [snippet] — [arXiv 2606.19544](https://arxiv.org/html/2606.19544)
- Debiasing study (Apr 2026): style bias is the dominant bias (0.76–0.92 across all models), far exceeding position bias (≤0.04, "now negligible across all tested models"); notes mitigations such as position swapping and multi-judge ensembles had mostly been tested in isolation. Single preprint; conflicts in part with the June 2026 study on position bias. [snippet] — [arXiv 2604.23178](https://arxiv.org/html/2604.23178); contrast [arXiv 2606.19544](https://arxiv.org/html/2606.19544)
- "Rating Roulette" (Oct 2025): LLM judges show unstable self-judgments across repeated runs; criticises reporting correlation/accuracy instead of agreement statistics such as Krippendorff's alpha. [snippet] — [arXiv 2510.27106](https://arxiv.org/html/2510.27106)
- Scale design (Jan 2026): a 0–5 scale maximised average human–LLM absolute agreement; 0–10 was consistently the weakest. [snippet] — [arXiv 2601.03444](https://arxiv.org/pdf/2601.03444)
- Self-preference: a dedicated study ("Self-Preference Bias in LLM-as-a-Judge", Oct 2024 — older) exists; 2026 work argues conventional metrics cannot separate true quality from self-identification, and describes "Machiavellian judges" that recognise quality yet favour their own outputs. [snippet] — [arXiv 2410.21819](https://arxiv.org/pdf/2410.21819); [Findings of EMNLP 2026 paper](https://aclanthology.org/2026.findings-emnlp.2098.pdf)
- Counter-evidence: SecRespond (2026 security benchmark) found no judge gave noticeably higher scores to its own model family. Single benchmark, not a dedicated study. [snippet] — [arXiv 2607.26791](https://arxiv.org/pdf/2607.26791)
- "The Judge Who Never Admits: Hidden Shortcuts in LLM-based Evaluation" (Feb 2026) — title-level evidence of unacknowledged shortcut use by judges; findings not retrieved. — [arXiv 2602.07996](https://arxiv.org/pdf/2602.07996)
- Rubric gaming in practice: inclusion-only binary rubrics reward answers that list many candidates (Mercor's "scattergun" finding). [snippet] — [APEX-Agents 1.1](https://mercor.com/blog/introducing-apex-agents-1-1/)
- Hedging as a grading problem: Vals had to update its grading prompt specifically for hedged answers in Finance Agent v2.1. [snippet] — [Vals FAB v2.1](https://www.vals.ai/benchmarks/fabv2-1)
- LLM-written rubrics are themselves questioned ("Can LLMs Write Reliable Rubrics?", Jul 2026; findings not retrieved). — [arXiv 2607.12835](https://www.alphaxiv.org/abs/2607.12835)

**Rubric vs. pairwise preference**
- JudgmentBench (Stanford Law + Snorkel + Harvey, 2026): same legal experts gave both rubric scores and pairwise preferences on the same items; comparative judgment "substantially outperforms" rubric scoring and took less than half the annotation time; pattern holds for human annotators and LLM autograders. [snippet] — [Snorkel: JudgmentBench](https://snorkel.ai/blog/judgment-bench-comparing-rubric-and-preference-evaluation-for-quality-assessment-legal-ai/); [arXiv 2605.25240](https://arxiv.org/html/2605.25240v1)

**Mitigations used by industry**
- Calibrate judge against human expert labels and keep re-checking: Anthropic ("needs human calibration"; "calibrate rubrics against expert judgment") [full text] — [Anthropic, 9 Jan 2026](https://anthropic.com/engineering/demystifying-evals-for-ai-agents); PaperBench JudgeEval, HealthBench meta-eval, APEX 1.1 hand-labeled set (above).
- One isolated judge per dimension with structured rubrics rather than one judge for everything; give the judge an "Unknown" escape to reduce hallucinated grades. [full text] — [Anthropic, 9 Jan 2026](https://anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Atomic binary criteria graded leaf by leaf (PaperBench SimpleJudge, HealthBench, APEX, BigLaw Bench). — [arXiv 2504.01848](https://arxiv.org/html/2504.01848v3); [harvey-labs](https://raw.githubusercontent.com/harveyai/harvey-labs/main/docs/eval-strategies.md)
- Judge ensembles / juries: Vals "judge jury" in FAB v2.1; Anthropic lists "multi-judge consensus" as a model-grader method; literature notes wider/deeper panels are fairer (Zhang et al. 2024, older, via secondary). — [Vals FAB v2.1](https://www.vals.ai/benchmarks/fabv2-1); [Anthropic](https://anthropic.com/engineering/demystifying-evals-for-ai-agents); [arXiv 2604.23178](https://arxiv.org/html/2604.23178)
- Position controls: randomise order and average both orderings. — [arXiv 2604.23178](https://arxiv.org/html/2604.23178)
- Prompt-level debiasing: bias-aware prompting and self-debiasing (judge critiques its own first judgment) (Oct 2026). [snippet] — [The Judge Can Debias Itself, arXiv 2610.24320](https://arxiv.org/pdf/2610.24320)
- Few-shot expert exemplars to calibrate the judge (XpertBench ShotJudge). [snippet] — [arXiv 2604.02368](https://arxiv.org/html/2604.02368v1)
- Reference-based grading: DeepResearch Bench RACE scores against a reference report; GDPval compares against a human deliverable. — [arXiv 2506.11763](https://arxiv.org/pdf/2506.11763); [arXiv 2510.04374](https://arxiv.org/html/2510.04374v1)
- Fact-checking / agentic judging: DeepResearch Bench FACT fetches each cited URL and issues a binary support decision per statement. — [arXiv 2506.11763](https://arxiv.org/pdf/2506.11763)
- Severity weighting and "dealbreaker" gating so one fatal error cannot be offset by many trivial passes (FAB v2, third-party description). — [arXiv 2607.24889](https://www.alphaxiv.org/abs/2607.24889)
- Escalation with statistical guarantees: "Trust or Escalate" (Jul 2024 — older) has the judge abstain and escalate to humans when unconfident. [title-level] — [arXiv 2407.18370](https://arxiv.org/pdf/2407.18370)
- Statistical correction: measure the judge's TPR/TNR on expert labels, then correct the observed failure rate (Husain-style; secondary source). — [Atlas summary, Jun 2026](https://laoujin.github.io/Atlas/research/2026-06-09-evals-vibes-don-t-scale-a-complete-technical-session-blueprint/llm-as-judge-grader-design/)

### Inferences
- Reported judge accuracy is strongly a function of criterion granularity: ~98% on "does the output contain X" items (APEX), ~0.83 F1 on research-replication leaves (PaperBench), ~0.71 macro F1 on clinical-quality criteria (HealthBench). The fuzzier the criterion, the lower the ceiling — and the ceiling is the human–human agreement, not 100%.
- A high judge-accuracy number does not protect against a mis-specified rubric: APEX had a 98.5%-accurate judge and still had to revise grading because the rubric rewarded scattergun answers. Judge validity and rubric validity are separate problems.
- Bias findings are unstable across studies and model generations (position bias "negligible" in Apr 2026 vs. ">0.10 in two production judges" in Jun 2026). Teams should measure biases on their own judge/rubric rather than rely on literature values.
- JudgmentBench suggests a possible swing back toward pairwise/preference evaluation in expert domains, in tension with the 2025–2026 mainstream of binary rubrics. GDPval (pairwise) and Harvey Arena fit this; APEX/HealthBench (rubrics) do not.

### Gaps
- Exact human-agreement numbers (kappa/alpha) from the June 2026 "Reliability without Validity" study were not retrievable.
- JudgmentBench's quantitative effect sizes not retrieved (host blocked).
- Original quantified self-preference results (Panickssery et al., 2024) not retrieved; a practitioner paper's "10–25%" self-preference figure was flagged by the search layer as a heuristic, not a measurement — not cited.
- No quantified study found on how much judge ensembles improve agreement with experts in professional domains.
- No sourced cost comparison (LLM judge vs. expert hour) for professional-domain grading beyond PaperBench's $66/$830 per paper.

## Key Question 3: How do companies build evals in practice?

### Takeaway
The practitioner consensus (Anthropic's Jan 2026 guide, Husain/Shankar-style error analysis, Google's judge guide, vendor tooling) is: start from 20–50 real failures, read transcripts, prefer deterministic outcome/state checks, add narrowly scoped binary LLM judges that are validated against a small set of domain-expert labels, and keep humans in a periodic calibration loop.

### Cited Findings

**Anthropic, "Demystifying evals for AI agents" (9 Jan 2026) [full text]** — [source](https://anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Three grader families: code-based (string/regex, state/outcome verification, tool-call checks; fast, cheap, reproducible but brittle and weak on subjective tasks), model-based (rubric scoring, natural-language assertions, pairwise comparison, reference-based, multi-judge consensus; flexible but non-deterministic, costlier, needs human calibration), human (SME review, crowdsourcing, spot checks, A/B tests; gold standard but slow and expensive). Scores combined as weighted, binary (all must pass) or hybrid.
- Grade the outcome (final environment state), not a prescribed path: e.g., a flight-booking agent's claim vs. whether a reservation exists in the database. Rigid step-sequence checks penalise valid unanticipated solutions.
- Partial credit for multi-component tasks (verified customer + identified problem but no refund > immediate failure).
- Capability evals (start at low pass rate) vs. regression evals (should stay ~100%); saturated capability evals graduate into regression suites.
- pass@k (at least one success in k) vs. pass^k (all k succeed); 75% per-trial → pass^3 ≈ 42%. pass^k matters for customer-facing agents.
- Research agents: combine groundedness checks (claims supported by sources), coverage checks (key facts present), source-quality checks; exact match where an objective answer exists; calibrate LLM rubrics against expert judgment.
- Conversational/customer-service agents: state checks (ticket resolved, refund status), transcript constraints (e.g., ≤10 turns), tool-call checks (refund ≤ 100), LLM rubric for tone/empathy; a second LLM simulates the user.
- Process: begin with 20–50 simple tasks drawn from real failures (manual pre-release checks, bug tracker, support queue); write unambiguous tasks with reference solutions; a 0% pass rate across many trials usually means a broken task; balance positive and negative cases; isolate trials; make graders bypass-resistant; read transcripts regularly.
- Grader bugs dominate: Opus 4.5 on CORE-Bench went from 42% to 95% after grading bugs were fixed and a less constrained scaffold was used; on τ2-bench, Opus 4.5 "failed" a task by finding a policy loophole that was better for the user.
- Customer examples: Descript grades three dimensions (don't break things / do what I asked / do it well), moving from manual grading to LLM graders with periodic human calibration; Bolt built its eval system in 3 months with static analysis, browser agents and LLM judges.

**Husain / Shankar-style error analysis (secondary sources only)**
- Prefer binary pass/fail to 1–5 Likert scales (forces a decision rather than hiding uncertainty). [secondary] — [Atlas summary, Jun 2026](https://laoujin.github.io/Atlas/research/2026-06-09-evals-vibes-don-t-scale-a-complete-technical-session-blueprint/llm-as-judge-grader-design/)
- Validate the judge on held-out expert-labeled data using TPR and TNR, not raw accuracy (with imbalanced classes an always-"pass" judge can score 90% and catch nothing). Workflow: one domain-expert "benevolent dictator" labels ~100+ representative traces → measure TPR/TNR → refine prompt → correct the judge's reported failure rate. [secondary] — [Atlas summary](https://laoujin.github.io/Atlas/research/2026-06-09-evals-vibes-don-t-scale-a-complete-technical-session-blueprint/llm-as-judge-grader-design/); [Pragmatic Engineer piece co-written with Husain](https://newsletter.pragmaticengineer.com/p/evals)

**Google**
- Chrome for Developers "Build an expert judge": small, high-quality domain-expert label sets (30 expert labels > 300 non-expert); judge alignment is bounded by the humans who built it. [snippet] — [developer.chrome.com](https://developer.chrome.com/docs/ai/evals/expert-judge)

**Vertical-AI companies**
- Harvey publishes its eval strategy: LLM judge over equally weighted pass/fail criteria, plus expert pairwise arena, plus a "framework for domain-specific evaluations". [snippet] — [harvey-labs](https://raw.githubusercontent.com/harveyai/harvey-labs/main/docs/eval-strategies.md); [Harvey framework post](https://www.harvey.ai/blog/a-framework-for-domain-specific-evaluations)

**Tooling vendors (mostly vendor-authored comparisons — directional only)**
- Braintrust: managed evals + tracing + online scoring + human review; online scorers run asynchronously; trace-level scorers can read a whole multi-step run. — [Braintrust article](https://www.braintrust.dev/articles/best-ai-evaluation-tools-2026)
- LangSmith: LLM-as-judge evaluators that can be calibrated with human feedback; trajectory evaluation (open-source `agentevals`); multi-turn online evaluators scoring whole conversations. — [LangChain: LangSmith vs Braintrust](https://www.langchain.com/resources/langsmith-vs-braintrust)
- Arize AX / Phoenix: offline + online evaluation, datasets, experiments, trajectory-level evals; Phoenix is the self-hostable option. Arize's claim that Braintrust lacks native multi-step trajectory tracing is self-serving and unverified. — [Arize comparison](https://arize.com/resources/llm-and-agent-evaluation-platforms/)
- Pricing differs (Braintrust per score, LangSmith per trace); several 2026 guides describe a shift from scoring final outputs to scoring trajectories, and note most frameworks are offline-first with online scoring on sampled traces. [third-party] — [Atlan comparison](https://atlan.com/know/ai-agent/ai-agent-evals/braintrust-vs-agent-eval-platforms/)

### Inferences
- Lab practice and benchmark practice have converged: the same recipe (expert labels → binary criteria → validated LLM judge → periodic human recalibration) appears in Anthropic's guide, HealthBench, PaperBench and APEX.
- There is a tension between Anthropic's "grade outcomes, not paths" and the vendor narrative of "shift to trajectory evals". They are reconcilable: trajectories are read for debugging and for constraint checks (turn limits, forbidden tool calls), while the pass/fail verdict should rest on outcome/state.
- The repeated emphasis on grader bugs (CORE-Bench 42%→95%) implies eval infrastructure errors can exceed model-to-model differences; in weak-verification domains this risk is larger because there is no deterministic check to expose the bug.

### Gaps
- No primary OpenAI or Google DeepMind engineering post on building agent evals was retrieved (openai.com blocked; no DeepMind hit). Only OpenAI's benchmark papers and Google's Chrome developer guide are sourced.
- Husain's and Shankar's primary writings (blog, course, Shankar's "Who Validates the Validators?" work on criteria drift) were not retrieved; the claims above rest on secondary summaries and one co-written newsletter piece. Nothing specific to Shankar was verified.
- No sourced numbers on eval cost/headcount in companies (e.g., expert hours per rubric, cost per graded task) beyond PaperBench's judge cost.

## Key Question 4: What trends are visible in 2025–2026?

### Takeaway
The field moved from exam-style Q&A to economically grounded deliverables graded with expert-authored rubrics or expert pairwise comparison, with LLM judges as the scaling layer and explicit judge validation as a required reporting item; 2026 added a second-order wave of fixing rubrics/judges themselves (APEX 1.1, FAB v2.1 jury, JudgmentBench, swapping judge models).

### Cited Findings
- Economic-value framing: GDPval (44 occupations, comparison to professional deliverables), RLI (real paid freelance projects, "automation rate"), APEX (investment banking / consulting / law "worlds"), Frontier Work (end-to-end professional workflows), JobBench (130 tasks across 35 professions built from work experts most want delegated). — [GDPval](https://arxiv.org/html/2510.04374v1); [RLI](https://arxiv.org/html/2510.26787v1); [APEX-Agents](https://arxiv.org/pdf/2601.14242); [Frontier Work](https://neurips.cc/virtual/2026/160090); [ProfBench/JobBench search set](https://arxiv.org/pdf/2605.26329)
- Rubrics written by credentialed domain experts at scale: HealthBench 48,562 physician criteria; PaperBench 8,316 leaves; PRBench 18,711 criteria from JDs/CFAs; APEX 480 expert rubrics. — [HealthBench](https://arxiv.org/html/2505.08775v1); [PaperBench](https://arxiv.org/html/2504.01848v3); [APEX-Agents](https://arxiv.org/pdf/2601.14242)
- Judge validation is reported as a first-class result (JudgeEval F1 0.83; HealthBench macro F1 ~0.71; APEX 98.5%; RLI 94.4% IAA). — sources as in KQ2.
- Second-generation grading fixes in 2026: APEX-Agents 1.1 regrading against scattergun answers (Sep 2026); Vals FAB v2.1 judge jury + hedging-aware prompt (Oct 2026); DeepResearch Bench judge swapped to GPT-5.5 and old leaderboards frozen (Jun 2026). — [APEX 1.1](https://mercor.com/blog/introducing-apex-agents-1-1/); [FAB v2.1](https://www.vals.ai/benchmarks/fabv2-1); [DRB README](https://raw.githubusercontent.com/Ayanami0730/deep_research_bench/main/README.md)
- Strict "all criteria pass" metrics alongside partial credit: APEX Pass@1 (<25% at launch), Frontier Work 9.87% all-criteria runs, FAB perfect-answer <40%, TheAgentCompany full 30.3% vs partial 39.3%. — sources as in KQ1.
- Reliability metrics for deployment: pass^k (consistency over k trials) recommended for customer-facing agents. [full text] — [Anthropic](https://anthropic.com/engineering/demystifying-evals-for-ai-agents)
- Outcome/state-based grading preferred over path matching; trajectories used for diagnosis; vendors add trace-level and multi-turn online scorers. — [Anthropic](https://anthropic.com/engineering/demystifying-evals-for-ai-agents); [LangChain](https://www.langchain.com/resources/langsmith-vs-braintrust)
- Holistic vs. algorithmic gap acknowledged even where automatic verification exists (METR: ~24% lower maintainer-merge rate than SWE-bench pass rate, Mar 2026). — [METR note](https://metr.org/notes/2026-03-10-many-swe-bench-passing-prs-would-not-be-merged-into-main/)
- Third-party / independent re-measurement layer: Epoch AI tracks GDPval, APEX-Agents, RLI, METR horizons; Artificial Analysis runs GDPval-AA with Elo. — [Epoch GDPval](https://epoch.ai/benchmarks/gdpval); [Epoch RLI](https://epoch.ai/benchmarks/rli); [Artificial Analysis](https://artificialanalysis.ai/articles/openai-gpt5-5-is-the-new-leading-AI-model/)
- Rapid score movement on these benchmarks within ~12–18 months: GDPval wins-or-ties 47.6% (Oct 2025) → 84.9% (Apr 2026, self-reported); RLI 2.5% → 15.8% (unverified); APEX <25% → 77.1% on one sub-leaderboard (different version/harness). — [GDPval](https://arxiv.org/html/2510.04374v1); [OpenAI GPT-5.5](https://openai.com/index/introducing-gpt-5-5/); [CAIS](https://safe.ai/blog/significant-increase-in-digital-labor-automation); [Mercor](https://www.mercor.com/resources/apex/best-ai-models-for-investment-banking-analysts/)
- Revisiting rubric-vs-preference: JudgmentBench (2026) finds expert pairwise preference more accurate and <½ the annotation time of rubric scoring. — [Snorkel](https://snorkel.ai/blog/judgment-bench-comparing-rubric-and-preference-evaluation-for-quality-assessment-legal-ai/)

### Inferences
- "Verification substitute" in 2026 effectively means: frozen expert judgment (rubrics, reference deliverables, labeled calibration sets) replayed by an LLM judge. Its quality is bounded by expert agreement (0.57–0.73 inter-physician F1) — a structural ceiling that unit tests do not have.
- GDPval is nearing saturation as a parity metric (84.9% wins-or-ties) while RLI and all-criteria metrics remain low; the gap between "preferred over one expert's deliverable in a blind comparison" and "acceptable end-to-end as paid work" is now the main measurement question.
- Because judges and rubrics are being revised in place (APEX 1.1, FAB v2.1, DRB judge swap), longitudinal comparisons in these domains are fragile; version, harness and judge model must be recorded with every score.
- For anyone using these graders as an optimisation signal (rather than only as measurement), the documented gaming modes — scattergun inclusion, hedging, style over substance — are the predictable ways an agent will overfit to an LLM-judged rubric.

### Gaps
- No source found quantifying how well rubric/judge scores predict real client acceptance or business outcomes in law/finance/medicine (the analogue of METR's merge-rate study for knowledge work).
- No reliable 2026 source retrieved on customer-service agent benchmarks specifically (tau-bench family) or on arena-style public preference leaderboards.
- No verified information on whether a refreshed/expanded GDPval (new version) was released in 2026 beyond leaderboard updates.
- Trend claims about "trajectory grading" come mostly from vendor marketing material; no neutral survey was found.
