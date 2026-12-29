# Case study: how much of a support team's message sorting can be automated?

**Customer service operations · Automation**

> Practice project on a public dataset of banking questions. Not client work.

## The answer

**About 90% of messages can be sorted automatically, with 95.4% of them sorted correctly. A person should handle the rest.**

- **Don't automate everything.** Without a safety net, accuracy falls to 91.2%.
- **The hand-over works.** The messages it passes to a person are the ones it would often get wrong.
- **It costs little to run.** It works on a laptop with no paid API, and no message leaves the machine.

## The business question

Small support teams read every message just to decide who should answer it. How much of that can a computer do safely? I broke that into three questions:

1. How often is automatic sorting right?
2. Can it tell when it is unsure?
3. Where should the line between computer and person sit?

## What I found

Tested on 3,080 messages the model had never seen, across 77 topics:

| | Share of messages | Sorted correctly |
|---|---|---|
| Everything automated, no safety net | 100% | 91.2% |
| **Sorted automatically (chosen setting)** | **89.6%** | **95.4%** |
| Passed to a person | 10.4% | the model would have got only 55.5% right |

![Accuracy against share automated](images/automation_tradeoff.png)

## The options

| Option | For | Against |
|---|---|---|
| A person reads everything | No automatic mistakes | All the reading stays with the team |
| Automate everything | No reading | 91.2% right |
| **Automate the confident ones (my pick)** | 89.6% of messages sorted, 95.4% right | A person still reads about 1 in 10 |

A small free LLM is another choice, but it didn't beat this model. In [a separate test](https://github.com/Chaitanya040702/llm-vs-classic-ml-triage) on 770 of these messages, this model got 93.0% right and the LLM's best was 87.5%. That sample was slightly easier than the full test. A bigger LLM might do better.

## What I recommend

1. Collect the team's own past messages, labelled by topic, and retrain on them.
2. Set the hand-over point again on those messages.
3. Run it beside the team first and compare its answers with theirs before it routes anything.
4. Review the confident mistakes regularly and merge topics that overlap.

## Risks

| Risk | What it could change | How to check |
|---|---|---|
| It is still wrong on about 1 in 20 automatic messages, 128 in this test ([list](results/confident_mistakes.csv)) | Some customers reach the wrong person | Sample its answers and make re-routing easy |
| Some topics overlap. "Verify my identity" and "why verify identity" are the most confused pair ([list](results/most_confused_topics.csv)) | More mistakes on those topics | Merge or rewrite them |
| It learned from English banking questions only. A Hinglish message ("mera card kho gaya hai") got the wrong topic, but with low confidence, so it went to a person | Accuracy could drop elsewhere | Test on the team's own messages |

## How I did it

1. Each message is broken into 2 to 5 letter pieces (TF-IDF). In a quick comparison this beat whole words, 89% to 87%.
2. Logistic regression gives every topic a probability. The highest one is the confidence.
3. The hand-over point was chosen on training data only: the lowest confidence that keeps automatic answers at least 95% right.
4. Six training messages that also appeared in the test file, or were repeats, were removed. The test file was used once.

It runs on a laptop with no paid API and no message leaving the machine.

## Try it

```bash
pip install -r requirements.txt
python src/download.py
python src/train.py
python triage.py "my card got stolen in Goa pls block it"
```

```
topic         lost_or_stolen_card
confidence                   0.82
action        route automatically
```

`python triage.py messages.csv` sorts a whole file (it needs a column called `text`).

## Tests

`pytest` checks the hand-over rule, the removal of leaked messages and the routing.

## Data

Banking77: Casanueva et al. (2020), *Efficient Intent Detection with Dual Sentence Encoders*. [PolyAI](https://github.com/PolyAI-LDN/task-specific-datasets), CC BY 4.0. Downloaded by the script, not stored here.
