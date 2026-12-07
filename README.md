# Benchmark

Benchmark results for [AutoCua](https://github.com/ComputerUseAgent/AutoCua). Each benchmark has its own folder with every AutoCua verdict, so each number can be checked task by task.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/web_benchmarks_dark.svg">
  <img alt="AutoCua on Online-Mind2Web (98.7% with the Browser Use judge prompt) and WebVoyager (99.84% with the Alumnium vanilla judge on GPT-5.5), next to other agents, with each agent's model, judge and judge model." src="assets/web_benchmarks_light.svg">
</picture>

## Online-Mind2Web

AutoCua on [Online-Mind2Web](https://github.com/OSU-NLP-Group/Online-Mind2Web), next to the latest published results from other agents.

- [`mind2web/`](mind2web/): WebJudge with GPT-6 Luna, the official Online-Mind2Web judge. 88.0% (264 / 300).
- [`mind2web_self_judged/`](mind2web_self_judged/): the Browser Use judge prompt, self-judged. 98.7% (296 / 300).

### Where each number comes from

Other teams' numbers are as they published them or as the [official Online-Mind2Web leaderboard](https://huggingface.co/spaces/osunlp/Online_Mind2Web_Leaderboard) lists them, retrieved 1 December 2026.

#### Official judge, WebJudge as Online-Mind2Web recommends it

These results all used WebJudge with the judge model Online-Mind2Web prescribes. The leaderboard's entries used o4-mini. AutoCua used GPT-6 Luna, which [Online-Mind2Web recommends](https://github.com/OSU-NLP-Group/Online-Mind2Web) since o4-mini was retired. In OSU's own check GPT-6 Luna agreed with human graders at least as often as o4-mini (87.4% against 85.7% on average).

| Agent | Model | Pass rate | Judge model | Status | Source |
|---|---|---|---|---|---|
| Hark Handoff | Hark Handoff | 95.3% | o4-mini | Verified | [Official leaderboard](https://huggingface.co/spaces/osunlp/Online_Mind2Web_Leaderboard) |
| Enhans ACT-2 | GPT-5.4 | 92.3% | o4-mini | Verified | [Official leaderboard](https://huggingface.co/spaces/osunlp/Online_Mind2Web_Leaderboard) |
| **AutoCua** | **Gemini 4 Neon** | **88.0% (264 / 300)** | **GPT-6 Luna** | **Self-reported, every verdict in this repo** | [`mind2web/`](mind2web/) |
| Yutori Navigator n1.5 | n1.5-latest | 87.9% | o4-mini | Verified | [Official leaderboard](https://huggingface.co/spaces/osunlp/Online_Mind2Web_Leaderboard) |
| Microsoft Webwright | GPT-5.4 | 86.7% | o4-mini | Verified | [Official leaderboard](https://huggingface.co/spaces/osunlp/Online_Mind2Web_Leaderboard) |
| OpenAI Operator | OpenAI CUA | 58.3% | o4-mini | Verified | [Official leaderboard](https://huggingface.co/spaces/osunlp/Online_Mind2Web_Leaderboard) |
| Browser Use | GPT-4o | 26.0% | o4-mini | Verified | [Official leaderboard](https://huggingface.co/spaces/osunlp/Online_Mind2Web_Leaderboard) |

The leaderboard notes that Hark and Navigator n1.5 included the agent's final answer in what the judge saw. AutoCua's run does the same, because its last action is the v2 `TASK_COMPLETE` step with the answer.

#### Other WebJudge results, not in the chart

These used WebJudge with a different judge model or did not say which one, so they are not the official setup.

| Agent | Model | Pass rate | Judge model | Source |
|---|---|---|---|---|
| Anchor Browser Action Index | GPT-5.6 Luna | 93.3% | Not named | [Anchor Browser blog](https://anchorbrowser.io/blog/action-index) |
| GPT-5.4 | GPT-5.4 | 92.8% | Not published, and listed as not verified | [Official leaderboard](https://huggingface.co/spaces/osunlp/Online_Mind2Web_Leaderboard) |
| Dassi | Gemini 3.8 Flash | 91.3% (274 / 300) | Gemini 3.1 Pro | [omnify-labs/dassi-evals](https://github.com/omnify-labs/dassi-evals) |
| pre.dev agent | Not stated | 78.3% (mean of two runs) | Not named | [pre.dev](https://pre.dev/browser-agents-benchmark.html) |

#### Answer judges in the Browser Use style

These judges grade the final answer and check it against the steps the agent took. The judge model and the prompt differ between teams.

| Agent | Model | Pass rate | Judge | Source |
|---|---|---|---|---|
| Moss Inference | Claude Opus 5.5 | 99.3% (298 / 300) | Claude Opus 5.5 | [Moss blog](https://www.moss.dev/blog/browser-tasks-in-moss-inference) |
| Aside | GPT-5.5 | 99.0% (297 / 300) | GPT-5.4, per-task data public | [at-inc/aside-benchmarks](https://github.com/at-inc/aside-benchmarks) |
| **AutoCua** | **Gemini 4 Neon** | **98.7% (296 / 300)** | **Browser Use judge prompt word for word, Claude Fable 5.2 + Opus 5.5** | [`mind2web_self_judged/`](mind2web_self_judged/) |
| Browser Use Cloud (`bu-max`) | Not stated | 97.0% (291 / 300) | Browser Use judge prompt, Claude model not named | [browser-use/online-mind2web](https://github.com/browser-use/online-mind2web) |
| Dassi | Gemini 3.8 Flash | 96.3% (289 / 300) | Their own answer judge on Gemini 3.5 Flash Lite | [omnify-labs/dassi-evals](https://github.com/omnify-labs/dassi-evals) |

The two kinds of judge are not the same test, so compare numbers within one table only. Verified means the leaderboard maintainers checked a team's submitted results. Self-reported means the team ran and graded the benchmark itself. Every run was made at a different time on live websites. Browser Use later reported 98% (August 2026) without task-level data, so the chart uses their public 97% run.

### AutoCua's run

Online-Mind2Web has 300 tasks on 136 live websites. AutoCua's browser agent ran all 300 tasks in one run on 29 and 30 November 2026 with Gemini 4 Neon. Two judges scored the same 300 runs.

| Judge | Passed | Pass rate | Easy | Medium | Hard | Per-task verdicts |
|---|---|---|---|---|---|---|
| **WebJudge with GPT-6 Luna (official)** | 264 / 300 | **88.0%** | 92.5% | 88.7% | 82.3% | [`mind2web/`](mind2web/) |
| Browser Use judge prompt | 296 / 300 | 98.7% | 100.0% | 98.6% | 97.5% | [`mind2web_self_judged/`](mind2web_self_judged/) |

**88.0% is the official number for this run.** WebJudge is the automatic judge that comes with Online-Mind2Web. It scores each task from the agent's actions and the step screenshots. The last action is the v2 `TASK_COMPLETE` step, which carries AutoCua's final answer.

**98.7% is from the Browser Use judge prompt.** This is the Claude judge prompt that Browser Use published with their 97% `bu-max` result in [browser-use/online-mind2web](https://github.com/browser-use/online-mind2web). We used it word for word, so this run can be compared with theirs under the same judge. It reads AutoCua's final answer and the step trace.

#### What is in each folder

- [`mind2web/`](mind2web/) has WebJudge's full output for every task (`results/<task_id>/judge.json`), plus `scores.csv` and `summary.json`.
- [`mind2web_self_judged/`](mind2web_self_judged/) has every task in Browser Use's published format (`results/<task_id>/result.json` with the `judge` verdict), the agent's steps (`action_trace.json`), plus `scores.csv` and `summary.json`.
- [`assets/`](assets/) has the chart at the top in light and dark versions.

In the public files each step keeps its url, action and status. The agent's free-text thought for each step is left out (set to `null`).

## WebVoyager

AutoCua on [WebVoyager](https://github.com/MinorJerry/WebVoyager): 608 tasks on 15 live websites, one run from 5 to 7 December 2026 with Gemini 4 Neon.

- [`webvoyager/`](webvoyager/): the Alumnium vanilla judge on GPT-5.5, self-judged. 99.84% (607 / 608), with the 11 dropped tasks listed and explained.

### Where each number comes from

Other teams' numbers are as they published them, retrieved 7 December 2026. Each team ran its own subset of WebVoyager's 643 tasks with its own judge, at a different time on live websites, so the numbers are not one shared test. All of them are self-reported.

| Agent | Model | Pass rate | Tasks | Judge | Judge model | Source |
|---|---|---|---|---|---|---|
| **AutoCua** | **Gemini 4 Neon** | **99.84% (607 / 608)** | **The 619-task Alumnium set, 11 dropped** | **Alumnium vanilla** | **GPT-5.5** | [`webvoyager/`](webvoyager/) |
| browser-control (Om Labs) | Claude Fable 5 | 99.19% (610 / 615) | The Alumnium set, 4 more dropped | Alumnium vanilla | GPT-5.5 | [omxyz/webvoyager](https://github.com/omxyz/webvoyager) |
| Alumnium | Claude Sonnet 4.6 + GPT-5 Nano | 98.5% (601 / 610) | 610 tasks | Alumnium vanilla | GPT-5 | [Alumnium blog](https://alumnium.ai/blog/webvoyager-benchmark/) |
| Surfer 2 (H Company) | o3, Claude Sonnet 4.5, GPT-4.1, Holo1.5 7B | 97.1% (pass@1) | 590 tasks (Magnitude's set) | Original prompt, majority of 3 calls | GPT-4o | [Technical report](https://arxiv.org/abs/2510.19949) |
| Magnitude | Claude Sonnet 4 | 93.9% (554 / 590) | 590 tasks | Original prompt, some verdicts changed by human review | Claude Sonnet 4 | [magnitudedev/webvoyager](https://github.com/magnitudedev/webvoyager) |

Alumnium vanilla is the WebVoyager judge prompt with the two lines Alumnium added about the current year. Original is the WebVoyager prompt as published. AutoCua runs on Gemini and is judged by a model from another company.

## Licence and credits

- The results in this repo are licensed under [CC BY 4.0](LICENSE).
- The task texts come from Online-Mind2Web by the OSU NLP Group (CC BY 4.0). Online-Mind2Web is derived from Mind2Web, so please cite both (below).
- The Browser Use judge prompt is from [browser-use/online-mind2web](https://github.com/browser-use/online-mind2web), MIT License, Copyright (c) 2026 Browser Use.
- The WebJudge prompts inside `judge.json` (`system_msg`) are from the Online-Mind2Web code, MIT License, Copyright (c) 2025 OSU Natural Language Processing.
- The WebVoyager task texts come from [WebVoyager](https://github.com/MinorJerry/WebVoyager) (Apache-2.0), some as updated in [omxyz/webvoyager](https://github.com/omxyz/webvoyager).
- Other agents' numbers belong to the teams that published them and are linked in the tables above.

Full notices are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Citation

If you use these results, please cite Online-Mind2Web and Mind2Web, and WebVoyager for the WebVoyager results.

```bibtex
@article{xue2025illusionprogressassessingcurrent,
  title={An Illusion of Progress? Assessing the Current State of Web Agents},
  author={Tianci Xue and Weijian Qi and Tianneng Shi and Chan Hee Song and Boyu Gou and Dawn Song and Huan Sun and Yu Su},
  year={2025},
  eprint={2504.01382},
  archivePrefix={arXiv},
  primaryClass={cs.AI},
  url={https://arxiv.org/abs/2504.01382},
}

@inproceedings{deng2023mind2web,
  author = {Deng, Xiang and Gu, Yu and Zheng, Boyuan and Chen, Shijie and Stevens, Sam and Wang, Boshi and Sun, Huan and Su, Yu},
  booktitle = {Advances in Neural Information Processing Systems},
  pages = {28091--28114},
  title = {Mind2Web: Towards a Generalist Agent for the Web},
  volume = {36},
  year = {2023}
}

@article{he2024webvoyager,
  title={WebVoyager: Building an End-to-End Web Agent with Large Multimodal Models},
  author={He, Hongliang and Yao, Wenlin and Ma, Kaixin and Yu, Wenhao and Dai, Yong and Zhang, Hongming and Lan, Zhenzhong and Yu, Dong},
  journal={arXiv preprint arXiv:2401.13919},
  year={2024}
}
```
