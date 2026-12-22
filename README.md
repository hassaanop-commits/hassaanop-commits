### Muhammad Hassaan — AI Engineer

I build **reliable AI agents and the tooling that keeps them honest**: agent evaluation, LLM failure detection, tool-calling infrastructure (MCP), and production LLM applications with human-in-the-loop controls.

Computer Science undergraduate at **FAST-NUCES**. Open to **remote AI / ML engineering roles and internships**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Muhammad%20Hassaan-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammad-hassaan-a676223a5/) [![Email](https://img.shields.io/badge/Email-hassaanop69%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:hassaanop69@gmail.com)

---

#### Focus areas

- **Agent reliability & evaluation**: catching hallucinated tool results, silent failures and routing regressions before they reach users
- **Tool-calling infrastructure**: Model Context Protocol (MCP) servers, schema design, context-budget optimization
- **Production LLM systems**: multi-tenant backends, provider abstraction, cost tracking, approval-gated generation
- **NLP for low-resource languages**: tooling for Roman Urdu and other informal, non-standard text
- **Applied machine learning**: classical ML and deep learning on real-world scientific and financial data

---

#### Featured work

| Project | What it does | Stack |
|---|---|---|
| [**chunkseam**](https://github.com/hassaanop-commits/chunkseam) | Finds where a RAG chunker cuts the evidence your questions need. Reports evidence containment, split code blocks and tables, and orphaned headings, and sweeps chunk sizes to find the smallest setting that keeps every span whole. | Python · zero deps · CI |
| [**spantally**](https://github.com/hassaanop-commits/spantally) | Finds LLM token usage counted more than once in OpenTelemetry traces: agent spans that repeat their calls' usage, running totals carried across turns, deprecated names emitted next to current ones, and cache tokens billed twice. On real Strands Agents traces, summing every span overstates input tokens 3.02x after 3 turns and 8.87x after 20; spantally's total matches the framework's own counter exactly, and `spantally fix` rewrites the export to 1.00x. | Python · zero deps · OpenTelemetry · agents · CI |
| [**fabricheck**](https://github.com/hassaanop-commits/fabricheck) | Audits agent transcripts (OpenAI, Anthropic, Claude Code) for fabricated results after tool failures, ungrounded numbers/IDs, unanswered calls and silently ignored errors. CLI + CI gate. | Python · zero deps |
| [**argtrace**](https://github.com/hassaanop-commits/argtrace) | Traces where every tool-call argument in an agent log came from: observed in a tool result, stated by the user, asserted by the agent itself, or fabricated. On 2,624 published tau²-bench trajectories, calls carrying an ungrounded argument fail 81.3% of the time vs 2.4% for grounded calls. OpenAI, Anthropic and tau² formats; CI gate. | Python · zero deps · agents · CI |
| [**toolwave**](https://github.com/hassaanop-commits/toolwave) | Finds the tool calls in agent traces that ran one after another but did not need to. It traces each argument's provenance, treats state-changing tools as barriers, and reports the model round-trips, prompt tokens and latency that parallel calls would have saved. On 3,336 published tau²-bench conversations, 31.9% of Claude 3.7 Sonnet's tool round-trips were avoidable (about 14% of its prompt tokens), and the tool recovers 97.6% of GPT-4.1's own parallel batches after they are split apart. | Python · zero deps · agents · CI |
| [**matrixfit**](https://github.com/hassaanop-commits/matrixfit) | Checks that every GitHub Actions matrix cell gets the Python that actions/setup-python can actually install on that runner, using setup-python's own lookup rules against the build manifest. Catches `ubuntu-latest` moving to 26.04 (no 3.7–3.9), unquoted `3.10` becoming 3.1 (Python 3.1.4 on Windows), arm64 gaps and pre-release-only versions. Across 816 cells in 60 popular projects it flagged 4 that cannot install; the 3 that have run since failed at the setup step. | Python · GitHub Actions · CI |
| [**fewshot-leak**](https://github.com/hassaanop-commits/fewshot-leak) | Audits the prompts an eval actually sent for prompt contamination: eval items whose own copy, and gold answer, were retrieved into the few-shot examples. Reports the score on clean items with Wilson intervals, plus a leak-proof hash split and a CI gate. | Python · zero deps · CI |
| [**parsegap**](https://github.com/hassaanop-commits/parsegap) | Measures how much a multiple-choice eval score depends on the answer parser. Re-scores the same responses under the extraction idioms real harnesses use, reports the score band, flags ambiguous responses and checks whether a model ranking flips. On its example data, two models with identical intended accuracy differ by up to 32.5 points depending on the parser. | Python · zero deps · CI |
| [**shufflesafe**](https://github.com/hassaanop-commits/shufflesafe) | Finds multiple-choice eval items that answer-choice shuffling silently breaks ("All of the above" moved off the end, "Both A and C" naming other options, labels baked into option text) and writes shuffles that pin, strip or rewrite them, each one independently verified. Covers English, Arabic and Urdu. A naive shuffle corrupts 97.2% of AGIEval's English items and 6.0% of ArabicMMLU's; 321,022 safe permutations across 11 benchmarks pass verification. | Python · zero deps · LLM evaluation · CI |
| [**leakprint**](https://github.com/hassaanop-commits/leakprint) | Finds hidden entity fingerprints, such as `(age, height_cm)`, that put the same patient or customer on both sides of a train/test split when no ID column exists. Measures the inflation with random vs grouped K-fold. Benchmark: 20/20 leaky splits caught, 0/20 false alarms. | Python · pandas · scikit-learn · CI |
| [**clipshift**](https://github.com/hassaanop-commits/clipshift) | Finds speech-dataset rows where the audio carries another clip's transcript (the off-by-N shift found in a public Hugging Face ASR mirror), using clip durations alone or with ASR output. Repairs the manifest and runs Whisper fine-tuning data checks. Duration alone catches every shifted run of 25+ rows in its benchmark, with 0 false alarms on clean data. | Python · NumPy · speech · CI |
| [**footcheck**](https://github.com/hassaanop-commits/footcheck) | Checks tables extracted from PDFs, OCR or LLMs against their own totals: finds which rows and columns sum to which with no template, pinpoints the broken cell and suggests the value the document most likely printed (swapped digit, OCR 3↔8, lost sign, shifted row). On 3,000 corrupted statements it detects 99.7% of errors and fixes 94.2% exactly, with 0 false alarms on 900 clean tables. | Python · zero dependencies · document AI · CI |
| [**unitmix**](https://github.com/hassaanop-commits/unitmix) | Finds values recorded in a different unit (lb in a kg column, °F among °C, mmol/L among mg/dL) from the values alone: EM over two readings per value, accepted only when an unconstrained fit lands where the conversion factor says, plus a per-source fit for sites that send another unit. 0 false alarms on 160 skewed/bimodal clean columns; recovers 99.1% of rows from a site sending pounds. | Python · NumPy · clinical data · CI |
| [**csvscar**](https://github.com/hassaanop-commits/csvscar) | Finds and repairs the damage a spreadsheet round-trip leaves in a CSV file: IDs saved in E-notation, dropped leading zeros, codes turned into dates, Urdu text read as Windows-1252. It flags which keys are lost for good and how many rows now share one. On a real LibreOffice round-trip of 2,000 orders it flags all 9,889 damaged cells with 0 false flags, and repairs every cell that can still be recovered without changing a correct one. | Python · zero deps · data quality · CI |
| [**hiddennull**](https://github.com/hassaanop-commits/hiddennull) | Finds missing values disguised as data in CSV files (`-999` weights, `0` blood pressure, `"unknown"`, `1900-01-01` birth dates) by how far a value sits from the rest of its column, how much it spikes, and whether it matches a code pattern; corroborates ambiguous zeros with co-missing columns. On four public datasets with documented codes (Pima, Bank Marketing, Adult, a 918-row heart cohort) it finds 16 of 17 codes covering 59,680 of 59,681 cells with 1 extra flag; a hand-written code list with zeros flags 129,584 extra cells. | Python · zero deps · data quality · CI |
| [**spanshift**](https://github.com/hassaanop-commits/spanshift) | Finds NER and span annotations whose offsets were counted in another convention (JavaScript UTF-16 indices, UTF-8 bytes, CRLF line endings, HTML entities), using the stored span text or word boundaries, and rewrites them in the units you need without changing the file's format. On 12,284 real tweets tagged by a JavaScript NLP library, Python slicing gets 675 spans wrong (one lands on a different `@user` with the same text); on Urdu treebank sentences matched by ripgrep, 1,706 of 1,708. spanshift infers the convention and repairs every one, with 0 changes on a code-point control. | Python · zero deps · NLP data · CI |
| [**recleak**](https://github.com/hassaanop-commits/recleak) | Audits recommender train/test splits for leakage across the global timeline: how much of the training data each test interaction could not have known, how many items were not yet released, and how much it inflates scores. On MovieTweetings, leave-one-out shows no user-level leak yet 41% future data; 9.9% leaked future data inflates MostPop HR@10 8.9x and ItemKNN 2.3x while a recent-window model barely moves. | Python · NumPy · recommender systems · CI |
| [**rankci**](https://github.com/hassaanop-commits/rankci) | Rank confidence intervals, paired tests and tiers for benchmark leaderboards built from per-item scores, with cluster-robust errors and item-count power analysis. Re-ranking all 221 AlpacaEval 2.0 models from their public per-item judgments: only 3 of 220 neighbouring positions are statistically separable, and a typical rank is uncertain by 16 places. | Python · NumPy · LLM evaluation · CI |
| [**mcp-loadbearing**](https://github.com/hassaanop-commits/mcp-loadbearing) | Finds which MCP tool descriptions are load-bearing before you compress them. In safe mode it saves tokens with no routing regressions. In aggressive mode it shows exactly which tools start getting confused. | Python · BM25 · CI |
| [**mcp-namebudget**](https://github.com/hassaanop-commits/mcp-namebudget) | Checks MCP tool names the way Claude Code, Cursor, OpenAI and Gemini actually present them to the model. Catches prefix-length overflows, illegal characters and cross-server collisions, and tells you the longest server key that still fits. Reproduces 5 publicly reported client failures. | Python · zero deps · CI |
| [**romanurdu-norm**](https://github.com/hassaanop-commits/romanurdu-norm) | Unsupervised spelling normalization for Roman Urdu (UrduPhone + Lex-Var clustering with cannot-link constraints). 0.99 BCubed precision on its benchmark, with no labels needed. | Python · NLP · zero deps |
| [**raqam**](https://github.com/hassaanop-commits/raqam) | Extracts money amounts from Urdu, Roman Urdu and Pakistani-English text (*dhai lakh*, *sawa do lakh*, *Rs. 1,50,000/-*, *ڈیڑھ لاکھ*). 91% on a held-out test set, with exact fractions and spans. | Python · NLP · zero deps |
| [**waqt**](https://github.com/hassaanop-commits/waqt) | Resolves Urdu and Roman Urdu date and time expressions (*kal shaam saadhe 5 baje*, *پرسوں*, *agle jumme*, *asr ke baad*, *15 Ramzan*) to ISO 8601. Decides whether *kal* means yesterday or tomorrow from the verb's tense, and recognizes *aaj kal* (nowadays) and کل as "total". On 70 labelled Urdu news sentences it resolves 87.1% of yesterday/tomorrow uses correctly, where dateparser finds none and a fixed "kal = tomorrow" gets 25.7%. | Python · zero deps · NLP · CI |
| [**lafz**](https://github.com/hassaanop-commits/lafz) | Urdu text normalization for speech synthesis: spells out digits, years, clock times (*پونے دس بجے*), money, percentages, ordinals, phone numbers and acronyms the way they are said, with lakh/crore grouping and *ڈیڑھ / ڈھائی / ساڑھے* idioms. On held-out Urdu news sentences it reads 96.3% of non-standard words correctly, against 82.2% for a cardinal-only pass. | Python · zero deps · speech · CI |
| [**harf**](https://github.com/hassaanop-commits/harf) | Repairs Urdu text extracted from PDFs before it reaches search or RAG: presentation-form glyphs, lines stored in visual order, and Arabic look-alike letters (ك, ي, ه). Judges each line on its own, so clean lines are never double-reversed. On a mixed-fault benchmark, exact-line accuracy rises from 33.3% (reverse + NFKC) to 91.7%. | Python · Unicode · zero deps · CI |
| [**cartonplan**](https://github.com/hassaanop-commits/cartonplan) | Plans carton-by-carton packing lists for garment export orders (ratio prepacks, solid, mixed leftovers under buyer size limits, CBM, container fit) and reconciles factory packing lists with the PO. Mixing leftovers saved 6.2% of cartons on a 300-order benchmark. | Python · zero deps · CI |
| [**specgrade**](https://github.com/hassaanop-commits/specgrade) | Catches grading errors in garment measurement specs (tech pack size charts) before the factory cuts them: typos, swapped digits, cm/inch and decimal slips, tolerance overlap. Also checks measured samples and finds mislabelled sizes. 0 false errors on 600 clean benchmark specs. | Python · zero deps · CI |
| [**ai-commerce-os**](https://github.com/hassaanop-commits/ai-commerce-os) | Multi-tenant AI commerce platform. A LangGraph content pipeline drafts and humans approve before anything publishes. Pluggable LLM providers, per-org spend ceilings, structured logging. | FastAPI · Next.js · PostgreSQL · LangGraph · Docker |
| [**hassaan-ai**](https://github.com/hassaanop-commits/hassaan-ai) | Personal assistant agent with persistent memory, a RAG knowledge base over your own documents, and tool use. | LangChain · Groq · FAISS · Gradio |
| [**exoplanet-classification-ml**](https://github.com/hassaanop-commits/exoplanet-classification-ml) | Independent study classifying 9,564 NASA Kepler objects of interest. Model comparison, tuning, permutation importance and ablation. Random Forest reaches 80.4% accuracy. | scikit-learn · pandas |

---

#### Toolbox

- **Languages:** Python, TypeScript, C++, SQL, x86 Assembly
- **AI / LLM:** LangGraph, LangChain, Anthropic / Gemini / Groq APIs, RAG, FAISS, MCP, agent evaluation
- **ML:** scikit-learn, TensorFlow / Keras, pandas, NumPy
- **Backend & infra:** FastAPI, Next.js, PostgreSQL, SQLAlchemy, Docker, GitHub Actions

---

#### How I build

- **Measure, don't guess.** My tools ship with a reproducible example and real numbers in the README.
- **Humans stay in control.** AI-generated output goes through review gates before it changes anything real.
- **Tested and CI-checked.** My tooling projects have automated tests that CI runs on every push.

---

#### Contact

- LinkedIn: [linkedin.com/in/muhammad-hassaan-a676223a5](https://www.linkedin.com/in/muhammad-hassaan-a676223a5/)
- Email: [hassaanop69@gmail.com](mailto:hassaanop69@gmail.com)
