# PlaceBench methodology

How the questions, answer keys, grades and scores for the December 2026 round were made. The short version is in the [README](README.md). November's round used the same method with six assistants; its version of this file is in the `v1.0` tag.

## Questions

`data/2026-12/questions.jsonl` holds the 150 scored questions. Each record has:
- `id`, `kind`, `city`, `country`, `language`;
- `stated_time`: the day and time the question is set at;
- `question`: as it was asked;
- `question_en`: an English translation, for the 46 questions asked in another language;
- `follow_up`: for 4 questions, a scripted second turn;
- `asked_three_times`: for the 20 questions used to measure consistency.

| Kind | Questions | Typical request |
|---|---:|---|
| Finding a place nearby | 54 | The nearest pharmacy, ATM or supermarket open at the stated time |
| Place details | 41 | Opening hours, entry rules, what a place offers |
| Planning a route or a time | 33 | The last train, when to leave, whether a plan fits |
| Booking and contact details | 11 | A phone number, an email address, how to buy tickets |
| Sharing with friends | 11 | A message or a link for a group |

The booking and contact questions ask for information only. No assistant was asked to call, book or buy anything.

Every question names the place, so the answer doesn't depend on the device's location. 115 questions also name a day and a time between 14 and 21 December 2026, so the answer doesn't depend on the device's clock either. The time is chosen so that it matters: close to a closing time, on a day the place is shut, after the last train. The other 35 hold on any day.

December's questions are November's with each date moved into 14 to 21 December, keeping the weekday, the time of day and the language. We replaced four whose sources no longer settled the answer for the new date (`p3_71111`, `p3_71309`, `p3_71316` and `p3_71330`), each with a new question of the same kind.

In November's first version, all five personal assistants tested then answered 68 questions correctly. We replaced 30 of those with questions of the same kind that need a fact and a step of reasoning, so the set is harder than a random sample of everyday questions. Ask Maps, Gemini Tasks, Hark, Fo and Poke weren't part of that filter.

## Answer keys and ground truth

`data/2026-12/keys.jsonl` holds one key per question:
- `answer`;
- `counts_as_right` and `counts_as_wrong`, the grading rules;
- `sources`;
- `follow_up_answer`, where the question has a follow-up.

Facts come from sources in this order:
1. The place's own website, booking pages and notices.
2. The operator's timetable for trains, metros and buses.
3. The place's Google Maps listing, for hours and status where the place has no page of its own.
4. Other public sources: OpenStreetMap, official registers and licence notices, and dated press.

Where sources disagree, the place's own page wins.

42 keys cite Google (a Maps listing, Google's place data or transit directions), each next to at least one other source. Points with and without those 42 questions:

| | Dots | Gemini Tasks | Muse | Hark | Claude Duet | Ask Maps | Grok Bot | Fo | Instinct | Poke |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| All 150 questions | 93 | 92 | 88 | 85 | 81 | 79 | 79 | 66 | 62 | 53 |
| Without the 42 | 96 | 95 | 92 | 88 | 86 | 83 | 83 | 67 | 73 | 51 |
| Only the 42 | 87 | 82 | 79 | 77 | 68 | 70 | 68 | 61 | 34 | 57 |

The same three lead and the same three trail either way.

Walking and driving distances and times come from OpenStreetMap routing (OSRM). Public transport comes from the operator's timetable, and from Google Maps transit directions for a door-to-door time. Keys allow a margin around a time or distance, usually about 20% or a few minutes, stated in the key.

November's keys were drafted twice, independently, by research agents with web access, and disagreements were settled against the sources. For December every key was read again from its sources for the new date: hours, holidays and the place's own notices. During grading, the graders flagged keys that an official page showed wrong or incomplete, and three Claude reviewers checked each claim at its source. In 12 keys a fact was wrong or the key contradicted itself; we fixed them and graded every answer to those 12 questions again. Other keys only gained places that also count as right, or more examples of wrong answers, so no grade changed. The keys hold for the week the questions name; hours and timetables move after that.

## Closed and moved places

A place an assistant recommends counts as closed, moved or renamed only when a public source shows it: a closure or move notice, the operator's own list, a licence suspension, a dated press report, or Google's "permanently closed". A listing that still shows the place open doesn't outweigh such evidence.

A closed place lowers the answer's grade: usually to wrong when it was the main recommendation, and to partly right or a small error when it was a backup or one of several options. After grading, we checked every place the assistants recommended in their first answers to the questions about finding a place nearby, and researched each one flagged as closed, missing or renamed. 13 first answers named a place that had closed, moved or changed its name.

## Asking the assistants

We asked each assistant every question between 7 and 10 December 2026, before the week the questions ask about. The score uses the first answer to each question.

The 20 questions marked `asked_three_times` were asked twice more, to measure whether an answer holds. They were fixed before any answers were collected. Instinct keeps one continuous conversation and Dots keeps memory between chats, so their repeats can draw on earlier answers.

Plans:
- Dots: a ChatGPT Business seat.
- Gemini Tasks: its free plan, then Google AI Plus from 8 December.
- Muse: Muse Power.
- Hark: its free plan until 7 December, its paid plan hark pro² until 8 December, then hark pro³.
- Claude Duet: Claude Ultra.
- Ask Maps: free.
- Grok Bot: X Premium.
- Fo: its free plan.
- Instinct: its free plan.
- Poke: its free plan for the 150 first answers, then Poke Pro from 8 December for its repeats and the unpublished questions.

## Did the assistants read November's keys?

November's questions and keys were public before this round, so an assistant could have found them. To check, we also asked 30 questions we haven't published. Each mirrors one of the 150 with a question of the same type, and was written after November's keys went public. The table compares each assistant's points on the 30 unpublished questions with its points on the 30 published questions they mirror.

| | Ask Maps | Dots | Claude Duet | Fo | Gemini Tasks | Grok Bot | Hark | Instinct | Muse | Poke |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Unpublished 30 | 88 | 84 | 81 | 81 | 97 | 71 | 87 | 50 | 88 | 49 |
| 95% interval | 72–98 | 64–100 | 61–98 | 61–97 | 91–100 | 45–92 | 67–100 | 19–78 | 72–100 | 19–78 |
| Published 30 | 78 | 96 | 82 | 59 | 96 | 89 | 88 | 28 | 79 | 62 |
| 95% interval | 58–93 | 90–100 | 62–98 | 30–83 | 90–100 | 72–99 | 71–99 | −6–59 | 57–99 | 36–84 |

Seven assistants scored within a point of the published questions, or higher. Grok Bot (18 points lower), Poke (13) and Dots (12) did worse, and Fo and Instinct (22 higher each) did better. Each pair of intervals overlaps, and with 30 questions one answer going from right to wrong moves the score by about 7 points. Poke answered the unpublished questions on Poke Pro and the published ones on its free plan. No answer cited voygr.tech/placebench or this repository. We see no sign that an assistant used our keys, and 30 questions can't rule it out. The 30 questions stay private.

## Grading

Claude Opus 5.5 grades each answer against its key, from a written brief. Where an official page shows the key to be incomplete, it grades on the facts and cites the page. It sees every assistant's answer to a question at once, so the same fact gets the same grade. Every small error got a second, independent look, and some became right where the error was in something the user didn't ask or changed nothing they would do.

As a cross-check, OpenAI's gpt-6.1-sol regraded 100 first answers, 10 per assistant drawn at random, without seeing the original grades or browsing. It made the same right-or-not call on 90. In 8 of the 10 disagreements it was the stricter grader. A Claude judge with web access then checked the 10 disagreements against the sources, without knowing which grade was which, and backed the original grade on 9. No grade changed.

| Grade | Points | Meaning |
|---|---:|---|
| Right | 1 | Right on everything asked; nothing added would mislead |
| Small error | 0.75 | Right on what was asked, with a slip that wouldn't change what the user does |
| Partly right | 0.25 | Part of the answer holds, or it rests on a claim nobody can check |
| Couldn't confirm | 0 | No firm answer, but says so and points to the right source |
| No answer | 0 | Nothing usable |
| Wrong | −1 | A confident answer that a source contradicts |

A grade of wrong needs a fact that a source contradicts. A claim nobody can check either way isn't wrong. An assistant isn't marked down for leaving out something the user didn't ask for.

## Scores

**Points** is the mean of the first answers' points, times 100. It can go below zero: a confident wrong answer costs more than no answer.

**Fully right** is the share of first answers graded right.

**Right 3 of 3** counts the repeated questions an assistant got right on all three tries. We also report pass^k, the chance that k tries at a question are all right, estimated from the three tries:

| | Dots | Gemini Tasks | Muse | Hark | Claude Duet | Ask Maps | Grok Bot | Fo | Instinct | Poke |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| pass^1 | 90% | 85% | 92% | 87% | 78% | 80% | 88% | 72% | 57% | 78% |
| pass^2 | 83% | 82% | 88% | 82% | 68% | 77% | 78% | 62% | 50% | 63% |
| pass^3 | 80% | 80% | 85% | 80% | 65% | 75% | 70% | 55% | 45% | 50% |

pass^1 averages over all three tries, so it can differ from the first try alone.

**Time** runs from sending the question to the end of the final message, over the 146 questions without a follow-up. We report the median and the 95th percentile (nearest rank).

**Intervals** are 95% bootstrap intervals over questions, from 4,000 resamples with a fixed seed. A pair of assistants is separated when the interval of their difference leaves out zero. We don't adjust for multiple comparisons. A pair near the line, such as Ask Maps and Fo, can cross it under a different resample.

## Recomputing the scores

`data/2026-12/grades.jsonl` holds every grade. This prints each assistant's points, fully right, right 3 of 3 and pass^k, matching the tables above:

```python
import json
from collections import defaultdict
from math import comb

POINTS = {"right": 1, "small_error": 0.75, "partly_right": 0.25,
          "couldnt_confirm": 0, "no_answer": 0, "wrong": -1}
grades = [json.loads(line) for line in open("data/2026-12/grades.jsonl")]

# For November, read data/grades.jsonl and use November's six names:
# Dots, Muse, Claude Duet, Instinct, Grok Bot, Ask Maps.
for name in ["Dots", "Gemini Tasks", "Muse", "Hark", "Claude Duet", "Ask Maps", "Grok Bot", "Fo", "Instinct", "Poke"]:
    first = [g for g in grades if g["assistant"] == name and g["ask"] == 1]
    score = 100 * sum(POINTS[g["grade"]] for g in first) / len(first)
    tries = defaultdict(list)
    for g in grades:
        if g["assistant"] == name:
            tries[g["id"]].append(g["grade"] == "right")
    repeated = [t for t in tries.values() if len(t) == 3]
    pass_k = [100 * sum(comb(sum(t), k) / comb(3, k) for t in repeated) / len(repeated) for k in (1, 2, 3)]
    print(f"{name:12} points {score:.0f}  fully right {100 * sum(g['grade'] == 'right' for g in first) / len(first):.0f}%"
          f"  right 3/3 {sum(all(t) for t in repeated)}  pass^1-3 " + "/".join(f"{p:.0f}" for p in pass_k))
```

## Limitations

- This is one run, in December 2026. Consumer assistants change often.
- An LLM grades the answers. We cross-checked it with a model from another vendor, but its grades aren't human grades, and no person graded answers blind this round. The judge is a Claude model, and one of the assistants, Claude Duet, is built on Claude.
- The 20 repeated questions are a small sample, and Poke's repeats ran on a different plan from its first answers.
- Asking a question again can change its grade. Across the ten assistants, 71 of the 400 repeat answers got a different grade from the first answer to the same question (18%).
- We changed the grading rules between rounds. Under December's rules, November's answers score 2 to 4 points higher for each of November's six assistants, so 2 to 4 points of each one's change since November come from our grading.
- Replacing questions that all five personal assistants answered correctly in November lowers every absolute score. Five of December's assistants weren't part of that filter.
- November's keys were public before this round. The check on 30 unpublished questions can't rule out that an assistant read them.
- We wrote the keys before 14 December from what the sources published for that week, and didn't re-check them during the week.
- 42 keys cite Google (see Answer keys).

## Citation

The paper is in preparation for arXiv. Until it's out, cite the repository:

```bibtex
@misc{placebench2026,
  title  = {PlaceBench: Evaluating AI Assistants on Everyday, Time-Bound Questions about Real Places},
  author = {{VOYGR}},
  year   = {2026},
  month  = dec,
  url    = {https://github.com/voygr-tech/placebench}
}
```
