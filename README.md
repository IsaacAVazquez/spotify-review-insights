# Spotify review insights

I wanted to see whether a language model could read 660,622 Spotify app store reviews and end up with a product recommendation I could actually check. This is a Python pipeline that labels every review with Claude, ranks the problems people complain about with plain arithmetic, and writes a decision memo where code checks every number against a saved calculation. The full run cost $30.07.

[Live dashboard](https://spotify-insight-dashboard-xi.vercel.app) · [The memo it wrote](results/full/memo.md) · [Full report](docs/REPORT.md) · [Plain-language walkthrough of the code](docs/EXPLAINER.md)

![Dashboard showing the run's overall metrics and the ranked list of issues](docs/images/dashboard.png)

## What it found

The memo recommends putting the next quarter into usability, mostly playback controls that reviewers say broke after updates. Usability had 68,832 complaints and a score of 155,358, and playback failures were close behind at 144,846, so I would treat the order of the top two as directional. Billing ranks fourth on the score but has the most reviews that talk about cancelling, 8,206 of them, and if I cared most about people leaving I would start there.

| Rank | Issue | Complaints | Mean severity (1 to 5) | Score |
| --- | --- | --- | --- | --- |
| 1 | Usability | 68,832 | 2.26 | 155,358 |
| 2 | Playback | 45,188 | 3.21 | 144,846 |
| 3 | Other | 84,647 | 1.69 | 143,159 |
| 4 | Billing | 43,410 | 2.64 | 114,549 |
| 5 | Catalog | 23,909 | 2.55 | 60,860 |
| 6 | Access | 12,214 | 3.90 | 47,602 |
| 7 | Downloads | 7,551 | 3.32 | 25,106 |
| 8 | Support | 878 | 2.55 | 2,240 |

The score is the number of complaints times their mean severity.

## How it works

The model has four narrow jobs, and code does everything else. One call labels each review with a topic, an intent, a severity, and a quote that has to appear word for word in the review. A second call labels a random sample of 1,000 again without seeing the first answer, so I can measure how often the two readings agree. A third names each issue, and a fourth writes the memo from a table of saved numbers.

```mermaid
flowchart LR
    A[660,622 reviews] --> B[Label each review<br/>model]
    B --> C[Validate, retry once,<br/>or quarantine<br/>code]
    C --> D[Re-label a sample<br/>model]
    C --> E[Group and rank<br/>code]
    E --> F[Name the issues<br/>model]
    E --> G[Write the memo<br/>model]
    G --> H[Check every number<br/>code]
    H --> I[Dashboard]
```

I kept the counting away from the model on purpose. The ranking can be rebuilt from the saved labels with no model calls, and the memo is rejected if it cites a number that doesn't match its source. The run also stops at a spending cap, saves its progress, and picks up where it left off, which mattered because the full run went through six phases.

## How far I trust it

660,144 of the 660,622 reviews were labeled, and the other 478 were set aside with a reason. On the 1,000 review sample the two readings agreed on the topic 86 percent of the time and on the exact severity 90 percent of the time. On 50 reviews with labels I checked by hand, the pipeline matched the topic on 44 of the 49 it completed. I think that is good enough to rank issues with tens of thousands of complaints each, and not good enough to trust any single label.

These are also people who chose to write a review, so the counts describe reviewers and not Spotify's customers, and nothing in the data says who actually cancelled. The [full report](docs/REPORT.md#limitations) has the rest of the limitations, including how the 50 labels were made.

## Try it without an API key

You need [uv](https://docs.astral.sh/uv/) and Python 3.11 or newer. The fake backend labels made-up reviews with keyword rules, so this costs nothing.

```bash
git clone https://github.com/IsaacAVazquez/spotify-review-insights.git
cd spotify-review-insights
scripts/setup.sh
.venv/bin/pytest -q
.venv/bin/python scripts/make_synthetic_reviews.py --out /tmp/reviews.csv --rows 1000
.venv/bin/pipeline run --input /tmp/reviews.csv --run-dir runs/demo --backend fake --synthetic --workers 2
```

The [report](docs/REPORT.md#setup) covers the real dataset, the API key, and the commands that cost money.

## Where this came from

I built this in October 2026, with an AI coding assistant, as my final project for Fundamentals of Agentic AI at Berkeley Haas. The original commit history is in [my course repo](https://github.com/IsaacAVazquez/Fundamentals-of-Agentic-AI/tree/main/assignment-05). It is an independent project and isn't affiliated with Spotify.
