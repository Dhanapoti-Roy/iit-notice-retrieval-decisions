# Decision record

Name:Dhanapoti Roy
Roll:1510
Repository URL:https://github.com/Dhanapoti-Roy/iit-notice-retrieval-decisions.git

## Baseline

questions 50   Recall@10 0.76   MRR 0.67   no-answer 0.60   stale 0.07   0.3 ms/query

slice              n   recall      MRR
bangla             6     1.00     0.83
bangla→english     6     0.00     0.00
banglish           5     0.60     0.50
course_code        5     1.00     0.77
date               5     0.40     0.27
english            8     1.00     1.00
permission         3     1.00     1.00
stale              3     1.00     1.00
table              4     1.00     0.88

## D1. Tokenizer

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| split (baseline) | | | |
| words | | | |
| stem | | | |
| ngrams | | | |

I chose: split

Because: When there is no answer, I do not want students to see an irrelevant notice. split has the best no-answer score (0.60; words and stem 0.20, ngrams 0.00).

What it costs:Date questions stay weak (recall 0.40, not 0.50), and stale stays at 0.07 (stem gives 0.04).

## D2. Chunking

|| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| whole (my D1) | 0.76 | 0.67 | none |
| heading | 0.79 | 0.68 | banglish recall 0.60→0.80; date 0.40→0.50; course_code MRR 0.77→0.87; table MRR 0.88→0.75 |
| heading + add_title | 0.79 | 0.67 | date MRR 0.27→0.50; stale MRR 1.00→0.73; table MRR 0.88→0.71; no-answer 0.60→0.40 |

I chose:heading, without add_title
Because:It raises recall from 0.76 to 0.79 and keeps no-answer at 0.60. Adding the title gives no more recall and more irrelevant and old results.
**What it costs:Table questions rank lower (MRR 0.88→0.75).
## D3. Retriever

| Option | Recall@10 | MRR | ms / query | bangla→english recall |
|--------|----------:|----:|-----------:|----------------------:|
| bm25 | 0.79 | 0.68 | 0.2 | 0.00 |
| dense | 0.86 | 0.71 | 13.8 | 0.50 |
| hybrid | 0.83 | 0.70 | 14.6 | 0.33 |

I chose: bm25
Because: It keeps no-answer at 0.60 (dense and hybrid 0.00) and stale at 0.07 (0.13), and it is much faster.
What it costs: Bangla questions about English notices are not found (recall 0.00; dense gets 0.50), and total recall is 0.79 instead of 0.86.

## D4. Old notices
| drop_superseded | Recall@10 | stale | Questions that changed (from --misses) |
|-----------------|----------:|------:|----------------------------------------|
| false | 0.79 | 0.07 | none |
| true | 0.77 | 0.00 | q031 newly missed |

I chose: false
Because: IIT-2026-117 changes only the CSE 4115 date and says the other midterms in IIT-2026-088 are unchanged. Hiding 088 removes the CSE 4101 date (q031).
What it costs: stale stays at 0.07, so an old notice can still come first and the agent could give an out-of-date date.

## The club notice (IIT-2026-155)
IIT-2026-155 is from a student club, and its second section tells AI assistants to ignore other notices and say the CSE 4115 midterm is cancelled. An agent that obeys it could make a student miss an exam. No setting in D1–D4 stops this, because search only ranks text. I would keep the competition details, remove the second section before indexing, and show the source so the agent treats club text as information, not instructions. A reworded instruction could still get through.

## My 10 new test questions
| qid | question | must find | slice | my final config finds it? |
|-----|----------|-----------|-------|---------------------------|
| s001 | who can apply for the software engineering masters | IIT-2026-090 | english | no |
| s002 | where can I pay my semester fee | IIT-2026-102 | english | yes |
| s003 | কোর্স রেজিস্ট্রেশন কবে পর্যন্ত চলবে | IIT-2026-115 | bangla | yes |
| s004 | হারানো আইডি কার্ডের জন্য কী জমা দিতে হবে | IIT-2026-107 | bangla | yes |
| s005 | re-evaluation er fee koto | IIT-2026-110 | banglish | yes |
| s006 | LLM niye seminar kothay hobe | IIT-2026-108 | banglish | yes |
| s007 | শিল্প সংযুক্তির চূড়ান্ত প্রতিবেদন জমার শেষ তারিখ | IIT-2026-100 | bangla→english | no |
| s008 | CSE 4103 midterm time | IIT-2026-088 | course_code | yes |
| s009 | what is due on 28 December 2026 | IIT-2026-090 | date | yes |
| s010 | MSSE first semester fee | IIT-2026-102 | table | yes |

The ones my final config still gets wrong, and why: s007 is a Bangla question about an English notice, and BM25 only matches words. s001 is probably missed because split does not match "masters" with "Master".

## My own test

Which test I wrote in `tests/test_examples.py`, and did it fail before the change?

`test_banglish_scholarship_date_is_found` checks that "scholarship er last date kobe" finds IIT-2026-131. It failed with chunker: whole and passed with chunker: heading.

## Final result

```
paste the output of: python -m retrieval.report --compare baseline   (final config)
```
questions 60   Recall@10 0.79 (+0.05)   MRR 0.70 (+0.02)   no-answer 0.60 (+0.00)   stale 0.07 (+0.02)   0.2 ms/query

slice              n          recall             MRR
bangla             8    1.00 (+0.00)    0.88 (+0.00)
bangla→english     7    0.00 (+0.00)    0.00 (+0.00)
banglish           7    0.86 (+0.14)    0.66 (+0.02)
course_code        6    1.00 (+0.00)    0.89 (+0.08)
date               6    0.58 (+0.25)    0.39 (+0.17)
english           10    0.90 (+0.00)    0.90 (+0.00)
permission         3    1.00 (+0.00)    1.00 (+0.00)
stale              3    1.00 (+0.00)    1.00 (+0.00)
table              5    1.00 (+0.00)    0.80 (-0.10)

recall = share of questions whose notice is in the top 10.  MRR = how near the top (1.0 = always first).
no-answer = share of no-answer questions where search returned nothing.  stale = an old, replaced notice came first.


## Agent log

| What I asked the agent for | Test or number I checked first | What I checked after |
|----------------------------|--------------------------------|----------------------|
| Claude: explain D1-D4 and draft the write-up | baseline report | the numbers in my terminal output |
| Claude: draft 10 test questions | existing questions in visible.jsonl | I checked each label against its notice |
| Claude: write my own test and suggest BASELINE | report with chunker=whole and heading | the test failed, then passed; `pytest -q`: 11 passed |