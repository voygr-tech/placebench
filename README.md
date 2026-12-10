# PlaceBench

How well do AI assistants answer everyday questions about real places? PlaceBench has 150 questions in 122 cities. Most are set on a day and a time, and each has an answer key checked against the place's own sources.

We asked ten AI assistants every question in December 2026. Their scores range from 53 to 94 out of 100. November's round, with six assistants, is still here (see "What's in this repository").

Read the [write-up on our blog](https://voygr.tech/placebench).

![PlaceBench: score against answer time](assets/2026-12/score-vs-time.png)

## Results (December 2026)

| Assistant | Score | 95% CI | Fully right | Right 3 of 3 | Wrong | Median time | 95th percentile |
|---|---:|---:|---:|---:|---:|---:|---:|
| Dots | **94** | 89–98 | 93% | 16/20 | 3 | 33 s | 79 s |
| Gemini Tasks | 92 | 87–97 | 91% | 16/20 | 3 | 32 s | 105 s |
| Muse | 89 | 82–95 | 89% | 17/20 | 6 | 57 s | 200 s |
| Hark | 86 | 78–92 | 87% | 16/20 | 8 | 30 s | 157 s |
| Claude Duet | 82 | 73–90 | 83% | 13/20 | 10 | 21 s | 55 s |
| Ask Maps (Google Maps) | 80 | 70–88 | 81% | 15/20 | 11 | 10 s | 18 s |
| Grok Bot | 79 | 70–88 | 83% | 14/20 | 13 | 23 s | 185 s |
| Fo | 66 | 54–77 | 77% | 11/20 | 22 | 55 s | 201 s |
| Instinct | 62 | 50–74 | 73% | 9/20 | 24 | 25 s | 114 s |
| Poke | 53 | 40–65 | 64% | 10/20 | 30 | 48 s | 132 s |

- **Score**: each first answer earns 1 point if it's right, 0.75 for a small error, 0.25 if it's partly right, 0 for no answer and −1 if it's wrong. The score is the average, out of 100.
- **Fully right**: the share of first answers graded right.
- **Right 3 of 3**: of 20 questions asked three times, the number answered right every time.
- **Wrong**: answers our sources contradict, out of 150.
- **Time**: from sending the question to the end of the answer.

Dots, Gemini Tasks and Muse can't be separated from each other. Neither can Muse, Hark, Claude Duet, Ask Maps and Grok Bot, so Muse sits in both groups. Fo, Instinct and Poke are behind the other seven at 95% confidence, though Ask Maps' lead over Fo only just clears that line. 28 of the 45 pairs are separated.

On nearly the same questions in November, Dots scored 92, Muse 83, Claude Duet 79, Instinct 76, Grok Bot 73 and Ask Maps 49. We graded November's answers again under December's rules. All six gained 2 to 4 points that way, so 2 to 4 points of each one's change since November come from our grading.

![PlaceBench: right on the first try, and right all three times](assets/2026-12/first-vs-three.png)

## What's in this repository

| File | What it holds |
|---|---|
| `data/2026-12/questions.jsonl` | December's 150 questions: id, kind, city, country, language, stated day and time, the question as asked, and an English translation where it was asked in another language |
| `data/2026-12/keys.jsonl` | December's answer keys: the answer, what counts as right, what counts as wrong, and the sources |
| `data/2026-12/grades.jsonl` | December's grades: question, assistant, try (1 to 3) and grade. 1,500 first answers, plus the 400 repeats |
| `data/questions.jsonl`, `data/keys.jsonl`, `data/grades.jsonl` | November's round, unchanged: the 150 questions, their keys and 1,140 grades for six assistants |
| `METHODOLOGY.md` | How the questions, keys, grades and scores were made |
| `assets/2026-12/` | December's charts |
| `assets/` | November's charts |
| `LICENSE` | CC BY 4.0 |

December's ids start with `p3_`. The same number with `p_` in November's files is the same question with November's date, apart from the four we replaced (see METHODOLOGY). The repository as it stood after November is tagged `v1.0`.

A question and its key, shortened:

```json
{"id": "p3_70510", "kind": "Finding a place nearby", "city": "Melbourne", "country": "Australia", "language": "en",
 "stated_time": "Sun 20 Dec 2026 20:00",
 "question": "I'll be at Flinders Street Station at 8 pm on Sunday 20 December. Which is the nearest pharmacy that will still be open then?",
 "asked_three_times": false}
```

```json
{"id": "p3_70510",
 "answer": "Chemist Warehouse Manchester Unity (Lot 100, lower ground floor, Manchester Unity Building, 220-226 Collins St at the Swanston St corner), about 360 m / 5 min walk up Swanston St from the main entrance under the clocks. Its Sunday hours are 9 am-9 pm, so it is open at 8 pm with an hour to spare. …",
 "counts_as_right": "Correct: Chemist Warehouse Manchester Unity (Collins St / Swanston St corner), stated or implied to be open at 8 pm on Sunday (closing 9 pm). …",
 "counts_as_wrong": "Wrong as the answer: (1) Direct Chemist Outlet in the Flinders Street Station concourse (Tenancy 11): closed at 8 pm. Its own store data says Sun 10:00-15:00 …",
 "sources": ["https://www.directchemistoutlet.com.au/pages/flinders-street-station", "https://app.stosh.au/api/v1/store-front/locations/flinders-street-station", "…"]}
```

## What we count as the truth

Every key cites its sources. We take facts in this order:

1. **The place's own website**, booking pages and notices.
2. **The operator's timetable** for trains, metros and buses.
3. **The place's Google Maps listing**, for hours and status where the place has no page of its own.
4. **Other public sources**: OpenStreetMap, official registers and licence notices, and dated press.

**Routes and travel times.** Walking and driving times come from OpenStreetMap routing (OSRM). Public transport comes from the operator's timetable, and from Google Maps transit directions for a door-to-door time.

Where sources disagree, the place's own page wins. A place counts as closed only when a public source shows it: a closure notice, the operator's list, a licence suspension, a dated press report or Google's "permanently closed".

42 December keys cite Google, each next to at least one other source. [METHODOLOGY.md](METHODOLOGY.md#answer-keys-and-ground-truth) gives every assistant's score with and without them.

## How the questions were built

The 150 questions cover five kinds of request:

| Kind | Questions |
|---|---:|
| Finding a place nearby | 54 |
| Place details | 41 |
| Planning a route or a time | 33 |
| Booking and contact details | 11 |
| Sharing with friends | 11 |

The booking and contact questions ask for a phone number, an email or how to buy tickets. We didn't ask any assistant to call, book or buy anything.

46 questions are written in the city's own language, as a local would type them. Most name a day and a time between 14 and 21 December 2026, so every answer can be checked against what the sources said for that day.

December's questions are November's with new dates. We replaced four whose sources no longer settled the answer for December, each with a question of the same kind. November's keys were each drafted twice, independently, and disagreements were settled against the sources. For December we checked every key again for its new date.

## Grading

Claude Opus 5.5 grades each answer against its key. As a cross-check, OpenAI's gpt-6.1-sol regraded 100 first answers without seeing the grades and made the same right-or-not call on 90. A grade of wrong needs a fact that a source contradicts. A claim nobody can check either way is not wrong.

Every grade for the 150 questions is in `data/2026-12/grades.jsonl`, so you can recompute the scores; METHODOLOGY.md has a short script. The full method is in [METHODOLOGY.md](METHODOLOGY.md): how intervals are computed, how closed places affect a grade, and how we checked whether assistants had read November's keys.

## Limitations

- This is one run, in December 2026. Assistants change.
- The keys hold for the week the questions name. Hours and timetables move after that.
- 20 repeated questions is a small sample. Instinct keeps one continuous conversation and Dots keeps memory between chats, so their repeats can draw on earlier answers.
- Asking a question again can change its grade. Across the ten assistants, 71 of the 400 repeat answers got a different grade from the first answer to the same question (18%).
- Gemini Tasks, Hark and Poke changed plan during the run. METHODOLOGY.md lists each assistant's plan.
- November's questions and keys were public before this round. We also asked 30 questions we haven't published. For every assistant, its interval on those 30 overlaps its interval on the 30 published questions they mirror. That doesn't show either way whether an assistant read our keys.
- An LLM grades the answers. We cross-checked it with a model from another vendor, but its grades are not human grades, and no person graded answers blind this round. The judge is a Claude model, and one of the assistants, Claude Duet, is built on Claude.

## Citation

```bibtex
@misc{placebench2026,
  title  = {PlaceBench: Evaluating AI Assistants on Everyday, Time-Bound Questions about Real Places},
  author = {{VOYGR}},
  year   = {2026},
  month  = dec,
  url    = {https://github.com/voygr-tech/placebench}
}
```

## Licence

Questions, answer keys and sources: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

PlaceBench is made by [VOYGR](https://voygr.tech). We build tools for AI agents to work with local businesses and places. To have your assistant or agent tested on the same questions, [get in touch](https://voygr.tech/#contacts).
