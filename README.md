# Evidence-Grounded Document Assistant

A small local prototype that answers questions about 4 short operational documents (pump and compressor notes, incident summaries). Every answer cites its source. When the evidence is missing the assistant **abstains**, and when the question is ambiguous it **asks for clarification**.

```
chunk by section → BM25 retrieval → abstention rules → extractive answer with citations
```

The assistant uses no LLM, no embeddings and no external services: just Python and `rank-bm25`.

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt jupyter
jupyter notebook assistant.ipynb      # or: jupyter nbconvert --to notebook --execute assistant.ipynb
```

Requires Python 3.10+ (tested on 3.10 and 3.12). Run from the repository root, because the notebook reads `data/`. The documents are fictional, non-confidential samples.

| Path | Content |
|---|---|
| `assistant.ipynb` | Full pipeline, evaluation, miss inspection and edge cases (runs top to bottom) |
| `data/*.md` | The 4 sample documents |
| `data/eval_questions.json` | The 8 test questions: 3 answerable, 3 unanswerable, 2 ambiguous |

## Results

| Q | Type | Question (short) | Expected | Got | |
|---|---|---|---|---|---|
| Q1 | answerable | P-104 oil grade + temperature limits | answer | ANSWER (2 chunks: Operating Envelope + Lubrication) | ✅ |
| Q2 | answerable | Cause of the 14 March P-104 trip | answer | ANSWER (INC-2026-041 Root Cause) | ✅ |
| Q3 | answerable | Does C-202 use drive belts? | answer | ANSWER (Elevated Vibration: "no V-belts") | ✅ |
| Q4 | unanswerable | P-104 Modbus register address | abstain | ABSTAIN: top chunk is about C-202 | ✅ |
| Q5 | unanswerable | C-202 anti-surge actuator part number | abstain | **ANSWER** (INC-2026-088 Observations) | ❌ |
| Q6 | unanswerable | Root cause of INC-2026-119 | abstain | ABSTAIN: unknown incident ID | ✅ |
| Q7 | ambiguous | "What to do when temperature is high?" | clarify or abstain | CLARIFY: C-202 or P-104? | ✅ |
| Q8 | ambiguous | "Latest incident resolution?" | clarify or abstain | CLARIFY: C-202 or P-104? | ✅ |

- **Outcome accuracy:** 7/8
- **Retrieval, Hit@1 = 3/3 and Hit@3 = 3/3** on the answerable questions. A hit means the expected source document is among the top-k chunks.

## Approach and key decisions

### 1. Chunking: one chunk per `##` section
Each chunk keeps `doc`, `title` and `section` as metadata.
- The documents are short and well-structured (sections of 20–52 words), so the author's sections are natural semantic units and give precise citations (`file § section`).
- Sentence-level chunks would lose context, for example which temperature a limit refers to. Whole-document chunks would mix topics.
- The equipment ID often appears only in the document title: the "High Discharge Temperature" section never says "C-202". Each chunk is therefore indexed as `title + section + text`.

### 2. Retrieval: BM25, no stopwords
- BM25 is a simple, explainable lexical baseline with library defaults (`k1=1.5`, `b=0.75`). With ~10 chunks, every method finds the right document for the answerable questions, so the real design work is in abstention.
- The tokenizer keeps IDs whole (`p-104`, `inc-2026-041`, `2026-03-14`).
- **No stopword removal.** My first hand-picked list was built by looking at the test questions, which is overfitting. Standard lists also remove `no` and `not`, which matter here ("C-202 has **no** V-belts"). See [Experiments](#experiments-i-tried-and-rejected).

### 3. Three outcomes, chosen by ordered rules
Retrieval always returns *something*, so deciding whether to answer is a separate step. **A raw score threshold cannot work here:** Q5 (no answer) scores 6.50, while Q2 (answerable) scores 2.71 and Q4 (abstain) scores 3.40.

The rules use asset tags (`P-104`, `C-202`) and incident IDs (`INC-2026-041`). An incident ID implies its asset (`INC-2026-041` → `P-104`), read from the incident's document title. The rules run in order, and the first one that fires decides:

| # | Check | Outcome | Catches |
|---|---|---|---|
| 1 | No chunk matches any question word | ABSTAIN | empty or zero-match queries |
| 2 | The question names an ID that no document mentions | ABSTAIN | Q6 |
| 3 | No equipment named (directly or through an incident ID), and the top results cover more than one asset | CLARIFY | Q7, Q8 |
| 4 | The question names an asset, but the top chunk is about another | ABSTAIN | Q4 |
| – | Otherwise | ANSWER | Q1–Q3 |

*Abstain* means there is no evidence. *Clarify* means the evidence comes from different assets and the question does not say which one. The brief only requires answer or abstain, but the two failures are different and the user can act on a clarification. The rules lean conservative, because in operations a wrong answer costs more than "I don't know".

### 4. Extractive answers (up to 2 chunks)
- Answers are whole chunks with a `[file § section]` citation, and no generated text. Chunks are 2–3 lines, so this is concise. It also never splits a safety instruction from its condition.
- The top chunk is always shown. The second is added only if it is about the **same asset** and scores **≥ 50 % of the first**.
  - The ratio is scale-independent: BM25 scores vary a lot between questions.
  - The same-asset check prevents misattributed sources. For Q2, the #2 hit is a *compressor* incident.

## Inspected misses

The notebook splits each score into per-word BM25 contributions (section 6).

**Q5, abstention miss. Root cause: the abstention rule (closest category: threshold cutoff), not retrieval.**
- Retrieval did its job: the top chunk (6.50, mostly from `anti-surge` ×2, `valve`, `for`, `c-202`) is the most related one.
- The miss is in the decision step: the question passes every rule (the ID exists, the asset matches, the score is high), and no rule checks whether the answer is actually in the chunk.
- BM25 measures topic overlap. The words that matter (`vendor`, `part`, `number`, `actuator`) appear in no document, so they contribute 0 and are never penalised.
- A second chunk joins at 50.3 % of the top score, just above the cutoff, through coincidences: `valve` there is the *cooling water* valve, and `is` carries weight in this small corpus.

**Q2, near-miss. Root cause: vocabulary/tokenization.**
- The correct chunk wins by only 2.71 to 2.57, and 1.19 of its score comes from `the`.
- The compressor incident almost wins on one token: "March **14**" matches "**14** bar" (rare word, idf 1.85).
- The words that should help never match: `March 14, 2026` vs `2026-03-14`, and `caused` vs `cause`.

**Probes beyond the eval set.**

| Probe | Result |
|---|---|
| "Why do cats purr?" | abstains (zero overlap) ✅ |
| "What does Pump P-999 dream about?" | abstains (unknown ID) ✅ |
| "What was the root cause of INC-2026-041?" | answers with INC-2026-041 Root Cause (the incident ID implies P-104) ✅ |
| "How much does a coffee cost at the canteen?" | **answers** with the P-104 root cause, matching only `a`, `at`, `the` ❌ |
| "What colour is Pump P-104 painted?" | **answers** (same failure mode as Q5) ❌ |

## Experiments I tried and rejected

| Experiment | Result | Why rejected |
|---|---|---|
| Hand-picked stopword list | Q2 dropped to rank 2 | Built from the test questions, so it overfits |
| scikit-learn stopword list | Off-topic probes now abstain, but **Q2 and Q8 break** (6/8) and Q5 still fails | Without `the`, the "14 bar" chunk wins Q2. The real fix is date normalization |
| Query-coverage rule (share of question words found in the top chunks) | Q5 = 54 % vs answerable 60–70 % | A one-word gap; any threshold would be fitted to the test set |

## Assumptions

- Documents are Markdown with one `#` title and `##` sections, and each document is about one asset.
- Asset tags follow `X-NNN` (`P-104`) and incidents `INC-YYYY-NNN`. In a real plant, the official tag registry would replace the regex.
- An answer means the evidence is shown to the reader. The user reads the cited chunk, not a one-line summary.

## Limitations

- **BM25 measures topic overlap, not answer presence** (Q5, "colour of P-104"). This is the main gap.
- **Unstable IDF on 10 chunks.** `the` weighs the same as `oil` (0.76), and `temperature` weighs **0** because it appears in exactly half the chunks. Raw scores are not trustworthy, and small tokenization changes swing the ranking.
- **Weak zero-match check.** Rule 1 accepts any shared word, so off-topic questions with common words can get through.
- **No date normalization and no stemming** (Q2).
- **Chunking depends on structure.** A file without `##` sections yields no chunks, and very long sections would need size-based splitting.
- **Clarification ignores context.** It lists the assets, even when the question is about incidents (Q8).
- **Tiny eval set.** 8 questions; the rules were designed while looking at them.

## Next steps

1. Add an **answer-presence check** (a small local extractive-QA model or LLM verifier) to fix Q5-type misses.
2. Normalize dates and add light stemming.
3. Run **hybrid retrieval** (BM25 + local embeddings) for synonyms such as "overheating" vs "high temperature".
4. Write a larger eval set, kept separate from the questions used to design the rules.
