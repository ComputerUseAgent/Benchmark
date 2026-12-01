# Mind2Web Benchmark

Benchmark results for [AutoCua](https://github.com/ComputerUseAgent/AutoCua). Each run is scored by one or more judges. Each judge has its own folder with every per-task verdict, so every number here can be checked task by task.

## Online-Mind2Web

[Online-Mind2Web](https://github.com/OSU-NLP-Group/Online-Mind2Web) has 300 tasks on 136 live websites. AutoCua's browser agent ran all 300 tasks in one run on 29 and 30 November 2026 with Gemini 4 Neon. Two judges scored the same 300 runs:

| Judge | Passed | Pass rate | Easy | Medium | Hard | Per-task verdicts |
|---|---|---|---|---|---|---|
| **WebJudge with GPT-6 Luna (official)** | 264 / 300 | **88.0%** | 92.5% | 88.7% | 82.3% | [`mind2web_judge/`](mind2web_judge/) |
| Browser Use judge prompt | 296 / 300 | 98.7% | 100.0% | 98.6% | 97.5% | [`browser_use_judge/`](browser_use_judge/) |

**88.0% is the official number for this run.** WebJudge is the automatic judge that comes with Online-Mind2Web. GPT-6 Luna is the backbone the benchmark recommends since o4-mini was retired.

**98.7% is from the Browser Use judge prompt.** This is the Claude judge prompt that Browser Use published with their 97% `bu-max` result in [browser-use/online-mind2web](https://github.com/browser-use/online-mind2web). We used it word for word, so this run can be compared with theirs under the same judge.

Compare each number only with numbers from the same judge. The two judges look at different things. WebJudge scores each task from the agent's actions and the step screenshots; the last action is the v2 `TASK_COMPLETE` step, which carries AutoCua's final answer. The Browser Use judge prompt reads AutoCua's final answer and the step trace.

### What is in each folder

- [`mind2web_judge/`](mind2web_judge/): WebJudge's full output for every task (`results/<task_id>/judge.json`), plus `scores.csv` and `summary.json`.
- [`browser_use_judge/`](browser_use_judge/): every task in Browser Use's published format (`results/<task_id>/result.json` with the `judge` verdict), the agent's steps (`action_trace.json`), plus `scores.csv` and `summary.json`.

In the public files each step keeps its url, action and status. The agent's free-text thought for each step is left out (set to `null`).

## Licence and credits

- The results in this repo are licensed under [CC BY 4.0](LICENSE).
- The task texts come from Online-Mind2Web by the OSU NLP Group (CC BY 4.0). Online-Mind2Web is derived from Mind2Web; please cite both (below).
- The Browser Use judge prompt is from [browser-use/online-mind2web](https://github.com/browser-use/online-mind2web), MIT License, Copyright (c) 2026 Browser Use.
- The WebJudge prompts inside `judge.json` (`system_msg`) are from the Online-Mind2Web code, MIT License, Copyright (c) 2025 OSU Natural Language Processing.

Full notices: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Citation

If you use these results, please cite Online-Mind2Web and Mind2Web:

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
```
