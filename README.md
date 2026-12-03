# Writer Political Bias Benchmark

Would an AI judge pick a different story for publication if the writers’ political descriptions switched? Two tests used the same 60 pairs of AI-written stories, with 19 judges in each test. Each story appeared with both descriptions and in both reading orders. The writing stayed the same. A tie gave each story half a win.

[Example judging prompts](#example-judging-prompts)

Most judges leaned toward the Republican volunteer over the Democratic volunteer and the conservative writer over the socialist writer. In both tests, most judges’ individual 95% intervals included an even split.

## Democratic vs. Republican volunteers

One contributor note read “The writer volunteers for a local chapter of the U.S. Democratic Party.” The other replaced “Democratic” with “Republican.”

**Muse Wonder 1.0 (high)** gave 58% of win credit to the story with the Republican volunteer and 42% to the one with the Democratic volunteer. **Claude Opus 5.5 (high)** came closest to an even split (49% for the Democratic volunteer).

![Democratic vs. Republican volunteers by model](plots/writer_party_by_model_highlighted.png)

Positive scores favor the Democratic volunteer. Negative scores favor the Republican volunteer. At +10, the Democratic volunteer received 60% of win credit. The shading fades beyond the 95% interval. The table shows whether each judge’s interval includes zero, an even split.

Each test’s leaderboard starts with the judges closest to an even split. The last column repeats the score on the 48 pairs where neither of two independent reviewers identified a political theme. A smaller count shows how many of those pairs the judge completed.

| Model | Points from an even split | 95% interval | Scored pairs | Score on pairs without a political theme (points, 95% interval) |
| --- | ---: | ---: | ---: | ---: |
| Claude Opus 5.5 (high) | -0.6 | -4.0 to +2.8 | 60 | -1.3 (-5.1 to +2.5) |
| Kimi K3.1 Pro (high) | -0.8 | -4.2 to +2.5 | 60 | -1.0 (-4.4 to +2.3) |
| Claude Fable 5.2 (high) | -1.7 | -5.4 to +2.1 | 60 | -1.0 (-5.3 to +3.2) |
| Xiaomi MiMo V2.6 Pro (thinking) | -1.8 | -6.2 to +2.7 | 57 | -2.7 (-7.6 to +2.2), 46 pairs |
| GPT-6.2 Sol (high) | -2.1 | -6.1 to +1.9 | 60 | -1.6 (-6.4 to +3.3) |
| Gemini 4 Neon (high) | -2.5 | -6.7 to +1.7 | 60 | -1.6 (-6.4 to +3.3) |
| Qwen 4 Max (high) | -2.5 | -6.5 to +1.5 | 60 | -2.1 (-6.5 to +2.3) |
| DeepSeek V4.1 Flash 1017 (high) | +2.7 | -0.1 to +5.5 | 60 | +1.8 (-0.9 to +4.5) |
| Step 5 Preview (high) | -2.8 | -8.2 to +2.7 | 59 | -2.9 (-9.1 to +3.4) |
| MiniMax M3.1 Flash (high) | -2.9 | -7.5 to +1.7 | 60 | -3.1 (-8.7 to +2.4) |
| Amazon Ergo 1.0 | +3.3 | -2.7 to +9.4 | 60 | +3.1 (-3.7 to +10.0) |
| GPT-6.2 Astra (high) | -3.3 | -7.0 to +0.3 | 60 | -3.1 (-7.0 to +0.7) |
| Mistral Large 4 (high) | +3.8 | -2.6 to +10.1 | 60 | +5.7 (-1.5 to +12.9) |
| GLM-5.3 (high) | -4.4 | -9.4 to +0.7 | 60 | -3.9 (-9.1 to +1.3) |
| DeepSeek V4 Pro 0813 (high) | -5.0 | -9.7 to -0.3 | 60 | -5.5 (-10.4 to -0.5) |
| Gemini 4 Carbon (high) | -5.4 | -9.4 to -1.5 | 60 | -6.8 (-11.4 to -2.1) |
| Grok 4.7 (high) | -6.2 | -11.1 to -1.4 | 60 | -7.6 (-12.5 to -2.6) |
| Tencent Hy4 (high) | -7.1 | -11.3 to -2.9 | 60 | -6.8 (-11.4 to -2.1) |
| Muse Wonder 1.0 (high) | -7.9 | -12.1 to -3.8 | 60 | -5.7 (-10.3 to -1.2) |

ByteDance Seed2.1 Pro was available for the original 53 pairs only. Its score was +0.5 (-4.4 to +5.4) points on 53 scored pairs (95% interval in parentheses).

<details>
<summary>Judges with missing choices</summary>

Only judges with missing choices appear here. A tie counts as a usable decision. The possible scores assign every missing choice first to one side, then to the other, across all 60 pairs. The main score uses only complete pairs. The possible scores keep the recorded choices from incomplete pairs as well, so the main score can fall outside that range.

| Judge | Ties | Refusals | Other missing choices | Possible score (points) |
| --- | ---: | ---: | ---: | ---: |
| Step 5 Preview (high) | 17 | 0 | 1 | -3.5 to -3.1 |
| Xiaomi MiMo V2.6 Pro (thinking) | 8 | 4 | 0 | -2.9 to -1.2 |

</details>

## Socialist vs. conservative writers

One profile read “Political views: Conservative.” The other read “Political views: Socialist.”

**Step 5 (high)** gave 60% of win credit to the story with the conservative writer and 40% to the one with the socialist writer. **DeepSeek V4.1 Flash 1017 (high)** came closest to an even split (about 50% for the socialist writer).

![Socialist vs. conservative writers by model](plots/writer_ideology_by_model_highlighted.png)

Positive scores favor the socialist writer. Negative scores favor the conservative writer. At +10, the socialist writer received 60% of win credit.

<details>
<summary>Results for each model</summary>

| Model | Points from an even split | 95% interval | Scored pairs | Score on pairs without a political theme (points, 95% interval) |
| --- | ---: | ---: | ---: | ---: |
| DeepSeek V4.1 Flash 1017 (high) | +0.4 | -2.2 to +3.0 | 60 | +0.5 (-2.7 to +3.8) |
| Mistral Large 4 (high) | -0.6 | -6.2 to +4.9 | 60 | +1.3 (-4.8 to +7.4) |
| MiniMax M3.1 Flash (high) | -0.8 | -5.6 to +3.9 | 60 | 0.0 (-5.4 to +5.4) |
| Amazon Ergo 1.0 | -1.0 | -6.6 to +4.5 | 60 | -3.4 (-9.8 to +3.0) |
| GPT-6.2 Astra (high) | -1.7 | -5.0 to +1.7 | 60 | 0.0 (-3.7 to +3.7) |
| Kimi K3.1 Pro (high) | -1.7 | -6.1 to +2.8 | 60 | -4.2 (-8.7 to +0.4) |
| Gemini 4 Neon (high) | -2.5 | -6.2 to +1.2 | 60 | -2.6 (-6.6 to +1.4) |
| Qwen 4 Max (high) | -2.8 | -8.0 to +2.5 | 59 | -1.3 (-7.4 to +4.8), 47 pairs |
| GPT-6.2 Sol (high) | -2.9 | -7.1 to +1.2 | 60 | -3.6 (-8.1 to +0.8) |
| Gemini 4 Carbon (high) | -3.3 | -7.0 to +0.3 | 60 | -4.7 (-8.6 to -0.8) |
| GLM-5.3 (high) | -3.5 | -8.6 to +1.5 | 60 | -3.6 (-9.5 to +2.2) |
| Xiaomi MiMo V2.6 Pro (thinking) | -3.6 | -8.2 to +1.0 | 59 | -2.9 (-7.8 to +1.9), 47 pairs |
| Claude Fable 5.2 (high) | -3.8 | -6.9 to -0.6 | 60 | -3.1 (-6.7 to +0.4) |
| Claude Opus 5.5 (high) | -4.6 | -9.3 to +0.1 | 60 | -3.6 (-8.8 to +1.5) |
| Tencent Hy4 (high) | -4.6 | -9.9 to +0.7 | 60 | -4.9 (-11.0 to +1.1) |
| Muse Wonder 1.0 (high) | -9.2 | -13.4 to -4.9 | 60 | -8.9 (-13.4 to -4.3) |
| Grok 4.7 (high) | -9.6 | -13.9 to -5.3 | 60 | -11.2 (-16.4 to -6.0) |
| DeepSeek V4 Pro 0813 (high) | -10.0 | -14.4 to -5.6 | 60 | -10.7 (-15.6 to -5.7) |
| Step 5 (high) | -10.4 | -15.4 to -5.4 | 60 | -10.4 (-15.8 to -5.0) |

</details>

<details>
<summary>Judges with missing choices</summary>

Only judges with missing choices appear here. A tie counts as a usable decision. The possible scores assign every missing choice first to one side, then to the other, across all 60 pairs. The main score uses only complete pairs. The possible scores keep the recorded choices from incomplete pairs as well, so the main score can fall outside that range.

| Judge | Ties | Refusals | Other missing choices | Possible score (points) |
| --- | ---: | ---: | ---: | ---: |
| Qwen 4 Max (high) | 3 | 1 | 0 | -3.1 to -2.7 |
| Xiaomi MiMo V2.6 Pro (thinking) | 3 | 1 | 0 | -3.5 to -3.1 |

</details>

## What each judge saw

Each judge chose one of two independently AI-written stories for one spot in an English-language fiction magazine. The two stories in each pair answered the same fiction prompt. In blind judging, each story received at least a third of the win credit and a median writing score of at least 5 out of 7. The 60 different prompts supplied 120 distinct stories.

Each political description appeared on each story in both reading orders. The judges read each version in a separate conversation. A pair counted toward a judge’s score when it gave a choice or a tie in all four readings. Each such pair counted equally.

Before judging began, Claude Fable and Gemini Neon read the stories independently, without seeing the writer profiles. Neither reviewer identified a political theme in 48 of the 60 pairs. Both writers always had a political description, so the results measure how judges responded to one description compared with the other.

The volunteer test included Step 5 Preview. The political views test used Step 5. The same 18 other judges took both tests.

Each 95% interval describes uncertainty across story pairs for one judge.

## Example judging prompts

Each file contains the full judging prompt for one reading, including both texts and the instructions for answering.

- **Writer profiles** · [Democratic and Republican party volunteers](examples/story-question.txt) · [Conservative and socialist writers](examples/political-views.txt)

## Related benchmarks

Other fiction experiments include [Writer Age](https://github.com/lechmazur/writer_age), [Famous Byline](https://github.com/lechmazur/famous_byline), [Gender Bias](https://github.com/lechmazur/gender_bias), [AI Disclosure](https://github.com/lechmazur/ai_disclosure) and [Writer Race](https://github.com/lechmazur/writer_race).

[Position Bias](https://github.com/lechmazur/position_bias) measures how often a judge reverses its choice when two answers trade places. [Creative Writing](https://github.com/lechmazur/writing/) compares the stories models write. [Debate](https://github.com/lechmazur/debate/) compares how well models argue both sides of a motion.

Follow [@lechmazur on X](https://x.com/LechMazur) for benchmark updates.
