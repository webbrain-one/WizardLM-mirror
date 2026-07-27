## WizardLM: 赋予大型预训练语言模型遵循复杂指令的能力


<p align="center">
🤗 <a href="https://huggingface.co/WizardLM" target="_blank">HF 仓库</a> • 🐦 <a href="https://twitter.com/WizardLM_AI" target="_blank">Twitter</a> • 📃 <a href="https://arxiv.org/abs/2304.12244" target="_blank">[WizardLM]</a>  • 📃 <a href="https://arxiv.org/abs/2306.08568" target="_blank">[WizardCoder]</a>    • 📃 <a href="https://arxiv.org/abs/2308.09583" target="_blank">[WizardMath]</a> <br>
</p>
<p align="center">
    👋 加入我们的 <a href="https://discord.gg/VZjjHtWrKs" target="_blank">Discord</a>
</p>

<p align="center" width="100%">
<a ><img src="imgs/WizardLM.png" alt="WizardLM" style="width: 20%; min-width: 300px; display: block; margin: auto;"></a>
</p>

[![Code License](https://img.shields.io/badge/Code%20License-Apache_2.0-green.svg)](https://github.com/tatsu-lab/stanford_alpaca/blob/main/LICENSE)
[![Data License](https://img.shields.io/badge/Data%20License-CC%20By%20NC%204.0-red.svg)](https://github.com/tatsu-lab/stanford_alpaca/blob/main/DATA_LICENSE)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/release/python-390/)

**非官方视频介绍**

感谢热情的朋友们，他们的视频介绍更加生动有趣。
1. [NEW WizardLM 70b 🔥 巨型模型...惊人性能](https://www.youtube.com/watch?v=WdpiIXrO4_o)
2. [立即获取 WizardLM！能够击败 ChatGPT 的 7B LLM 之王！我被震撼了！](https://www.youtube.com/watch?v=SaJ8wyKMBds)
3. [WizardLM：增强大语言模型遵循复杂指令的能力](https://www.youtube.com/watch?v=I6sER-qivYk)
4. [WizardCoder AI 是 ChatGPT 的新代码孪生兄弟！](https://www.youtube.com/watch?v=XjsyHrmd3Xo)

## 新闻

- 🔥🔥🔥[2023/08/26] 我们发布了 **WizardCoder-Python-34B-V1.0**，在 [HumanEval 基准测试](https://github.com/openai/human-eval)中实现了 **73.2 pass@1**，超越了 **GPT4 (2023/03/15)**、**ChatGPT-3.5** 和 **Claude2**。更多详情请参考 [WizardCoder](https://github.com/nlpxucan/WizardLM/tree/main/WizardCoder)。
- [2023/06/16] 我们发布了 **WizardCoder-15B-V1.0**，在 [HumanEval 基准测试](https://github.com/openai/human-eval)中超越了 **Claude-Plus (+6.8)**、**Bard (+15.3)** 和 **InstructCodeT5+ (+22.3)**。更多详情请参考 [WizardCoder](https://github.com/nlpxucan/WizardLM/tree/main/WizardCoder)。


|  模型  |  权重/检查点  | 论文    | HumanEval  |   MBPP | Demo | 许可证 |
| ----- |------| ---- |------|-------| ----- |  ----- | 
|  WizardCoder-Python-34B-V1.0  |   🤗 <a href="https://huggingface.co/WizardLM/WizardCoder-Python-34B-V1.0" target="_blank">HF 链接</a>   |  📃 <a href="https://arxiv.org/abs/2306.08568" target="_blank">[WizardCoder]</a>  |  73.2   | 61.2 | [Demo](http://47.103.63.15:50085/) |  <a href="https://ai.meta.com/resources/models-and-libraries/llama-downloads/" target="_blank">Llama2</a>  |
|  WizardCoder-15B-V1.0  |   🤗 <a href="https://huggingface.co/WizardLM/WizardCoder-15B-V1.0" target="_blank">HF 链接</a>   |  📃 <a href="https://arxiv.org/abs/2306.08568" target="_blank">[WizardCoder]</a>  |  59.8   |50.6 | -- |  <a href="https://huggingface.co/spaces/bigcode/bigcode-model-license-agreement" target="_blank">OpenRAIL-M</a>  |
|  WizardCoder-Python-13B-V1.0  |   🤗 <a href="https://huggingface.co/WizardLM/WizardCoder-Python-13B-V1.0" target="_blank">HF 链接</a>   |  📃 <a href="https://arxiv.org/abs/2306.08568" target="_blank">[WizardCoder]</a>  |  64.0   | 55.6 | -- |  <a href="https://ai.meta.com/resources/models-and-libraries/llama-downloads/" target="_blank">Llama2</a>  |
|  WizardCoder-Python-7B-V1.0  |   🤗 <a href="https://huggingface.co/WizardLM/WizardCoder-Python-7B-V1.0" target="_blank">HF 链接</a>   |  📃 <a href="https://arxiv.org/abs/2306.08568" target="_blank">[WizardCoder]</a>  |  55.5   | 51.6 | [Demo](http://47.103.63.15:50088/) |  <a href="https://ai.meta.com/resources/models-and-libraries/llama-downloads/" target="_blank">Llama2</a>  |
|  WizardCoder-3B-V1.0  |   🤗 <a href="https://huggingface.co/WizardLM/WizardCoder-3B-V1.0" target="_blank">HF 链接</a>   |  📃 <a href="https://arxiv.org/abs/2306.08568" target="_blank">[WizardCoder]</a>  |  34.8   |37.4 | -- |  <a href="https://huggingface.co/spaces/bigcode/bigcode-model-license-agreement" target="_blank">OpenRAIL-M</a>  |
|  WizardCoder-1B-V1.0  |   🤗 <a href="https://huggingface.co/WizardLM/WizardCoder-1B-V1.0" target="_blank">HF 链接</a>   |  📃 <a href="https://arxiv.org/abs/2306.08568" target="_blank">[WizardCoder]</a>  |  23.8   |28.6 | -- |  <a href="https://huggingface.co/spaces/bigcode/bigcode-model-license-agreement" target="_blank">OpenRAIL-M</a>  |


-  我们的 **WizardMath-70B-V1.0** 模型在 GSM8K 上略优于一些闭源 LLM，包括 **ChatGPT 3.5**、**Claude Instant 1** 和 **PaLM 2 540B**。
-  我们的 **WizardMath-70B-V1.0** 模型在 [GSM8k 基准测试](https://github.com/openai/grade-school-math)中实现了 **81.6 pass@1**，比目前最强的（SOTA）开源 LLM 高出 **24.8** 分，并在 [MATH 基准测试](https://github.com/hendrycks/math)中实现了 **22.7 pass@1**，比 SOTA 开源 LLM 高出 **9.2** 分。

<font size=0.5>
    
| 模型 | 权重/检查点 | 论文  | GSM8k | MATH  |在线 Demo| 许可证|
| ----- |------| ---- |------|-------| ----- | ----- |
| WizardMath-70B-V1.0 | 🤗 <a href="https://huggingface.co/WizardLM/WizardMath-70B-V1.0" target="_blank">HF 链接</a> |  📃 <a href="https://arxiv.org/abs/2308.09583" target="_blank">[WizardMath]</a>| **81.6**  |  **22.7**	|[Demo](http://47.103.63.15:50083/)| <a href="https://ai.meta.com/resources/models-and-libraries/llama-downloads/" target="_blank">Llama 2  </a> |
| WizardMath-13B-V1.0 | 🤗 <a href="https://huggingface.co/WizardLM/WizardMath-13B-V1.0" target="_blank">HF 链接</a> |  📃 <a href="https://arxiv.org/abs/2308.09583" target="_blank">[WizardMath]</a>| **63.9**  |  **14.0** |[Demo](http://47.103.63.15:50082/)| <a href="https://ai.meta.com/resources/models-and-libraries/llama-downloads/" target="_blank">Llama 2 </a> |
| WizardMath-7B-V1.0 | 🤗 <a href="https://huggingface.co/WizardLM/WizardMath-7B-V1.0" target="_blank">HF 链接</a>  |  📃 <a href="https://arxiv.org/abs/2308.09583" target="_blank">[WizardMath]</a>| 	 **54.9**  |  **10.7** | [Demo ](http://47.103.63.15:50080/)|  <a href="https://ai.meta.com/resources/models-and-libraries/llama-downloads/" target="_blank">Llama 2  </a>|
</font>


- [08/09/2023] 我们发布了 **WizardLM-70B-V1.0** 模型。这里是 [完整模型权重](https://huggingface.co/WizardLM/WizardLM-70B-V1.0)。

<font size=0.5>
    
   
| <sup>模型</sup> | <sup>权重/检查点</sup> | <sup>论文</sup> |<sup>MT-Bench</sup> | <sup>AlpacaEval</sup>  | <sup>GSM8k</sup> | <sup>HumanEval</sup>  | <sup>Demo</sup>  | <sup>许可证</sup>|
| ----- |------| ---- |------|-------| ----- | ----- | ----- | ----- | 
| <sup>**WizardLM-70B-V1.0**</sup> | <sup>🤗 <a href="https://huggingface.co/WizardLM/WizardLM-70B-V1.0" target="_blank">HF 链接</a>> </sup>|<sup>📃**即将推出**</sup>| <sup>**7.78**</sup> | <sup>**92.91%**</sup>	 |<sup>**77.6%**</sup>	 | <sup>   **50.6**</sup>| |<sup> <a href="https://ai.meta.com/resources/models-and-libraries/llama-downloads/" target="_blank">Llama 2 许可证 </a></sup> |
| <sup>WizardLM-13B-V1.2</sup> | <sup>🤗 <a href="https://huggingface.co/WizardLM/WizardLM-13B-V1.2" target="_blank">HF 链接</a>> </sup>|  | <sup>7.06</sup> | <sup>89.17%</sup>	 |<sup>55.3%</sup>	 | <sup>36.6   </sup>| [Demo](http://47.103.63.15:50087/) |<sup> <a href="https://ai.meta.com/resources/models-and-libraries/llama-downloads/" target="_blank">Llama 2 许可证 </a></sup> |
| <sup>WizardLM-13B-V1.1</sup> |<sup> 🤗 <a href="https://huggingface.co/WizardLM/WizardLM-13B-V1.1" target="_blank">HF 链接</a>> </sup> |  | <sup>6.76</sup>  |<sup>86.32%</sup>	 | 	 | <sup>25.0   </sup>|  | <sup>非商业用途</sup>|
| <sup>WizardLM-30B-V1.0</sup> | <sup>🤗 <a href="https://huggingface.co/WizardLM/WizardLM-30B-V1.0" target="_blank">HF 链接</a></sup>  | | <sup>7.01</sup> |                    | |  <sup>37.8  </sup>|  | <sup>非商业用途</sup> |
| <sup>WizardLM-13B-V1.0</sup> | <sup>🤗 <a href="https://huggingface.co/WizardLM/WizardLM-13B-V1.0" target="_blank">HF 链接</a>> </sup> |  | <sup>6.35</sup> | <sup>75.31%</sup> |  | <sup> 24.0   </sup> |  | <sup>非商业用途</sup>|
| <sup>WizardLM-7B-V1.0 </sup>|  <sup>🤗 <a href="https://huggingface.co/WizardLM/WizardLM-7B-V1.0" target="_blank">HF 链接</a>> </sup> |<sup> 📃 <a href="https://arxiv.org/abs/2304.12244" target="_blank">[WizardLM]</a>> </sup>|  |  |  |<sup>19.1 </sup>|  | <sup> 非商业用途</sup>|
</font>

### 引用

如果您使用了 WizardLM 的数据或代码，请引用该论文。

```
@article{xu2023wizardlm,
  title={Wizardlm: Empowering large language models to follow complex instructions},
  author={Xu, Can and Sun, Qingfeng and Zheng, Kai and Geng, Xiubo and Zhao, Pu and Feng, Jiazhan and Tao, Chongyang and Jiang, Daxin},
  journal={arXiv preprint arXiv:2304.12244},
  year={2023}
}
```
如果您使用了 WizardCoder 的数据或代码，请引用该论文。

```
@article{luo2023wizardcoder,
  title={WizardCoder: Empowering Code Large Language Models with Evol-Instruct},
  author={Luo, Ziyang and Xu, Can and Zhao, Pu and Sun, Qingfeng and Geng, Xiubo and Hu, Wenxiang and Tao, Chongyang and Ma, Jing and Lin, Qingwei and Jiang, Daxin},
  journal={arXiv preprint arXiv:2306.08568},
  year={2023}
}
```

如果您引用了 WizardMath 的模型、代码、数据或论文，请引用该论文。

```
@article{luo2023wizardmath,
  title={WizardMath: Empowering Mathematical Reasoning for Large Language Models via Reinforced Evol-Instruct},
  author={Luo, Haipeng and Sun, Qingfeng and Xu, Can and Zhao, Pu and Lou, Jianguang and Tao, Chongyang and Geng, Xiubo and Lin, Qingwei and Chen, Shifeng and Zhang, Dongmei},
  journal={arXiv preprint arXiv:2308.09583},
  year={2023}
}
```


❗关于数据集的共同关注点：

最近，我们整个组织的代码、数据和模型的开源政策和规定发生了明显变化。
尽管如此，我们仍然努力争取首先开放模型权重，但数据涉及更严格的审核，目前正由我们的法律团队审查。
我们的研究人员在未经授权的情况下无权公开发布这些数据。
感谢您的理解。

## 招聘

- &#x1F4E3; 我们正在寻找积极进取的学生加入我们担任实习生，共同创造更智能的 AI。请联系 caxu@microsoft.com

<!-- 虽然在我们的 **复杂度平衡测试集** 上，**WizardLM-7B 在高复杂度指令（难度级别 >= 8）中比 ChatGPT 有更多被人类标注者偏好的案例**，但在整个测试集上仍然落后于 ChatGPT，我们也认为 WizardLM 仍处于 **婴儿阶段**。本仓库将 **继续改进 WizardLM**，在更大规模上进行训练，增加更多训练数据，并创新更先进的大模型训练方法。 -->

<b>模型系统提示词使用注意：</b>

为了获得与**我们的 demo 完全一致**的结果，请严格遵循 **"src/infer_wizardlm13b.py"** 中提供的提示词和调用方法来使用我们的模型进行推理。我们的模型采用了 <b>Vicuna</b> 的提示词格式，并支持 **多轮** 对话。

<b>对于 WizardLM</b>，提示词应如下：

```
A chat between a curious user and an artificial intelligence assistant. The assistant gives helpful, detailed, and polite answers to the user's questions. USER: Hi ASSISTANT: Hello.</s>USER: Who are you? ASSISTANT: I am WizardLM.</s>......
```

<b>对于 WizardCoder </b>，提示词应如下：

```
"Below is an instruction that describes a task. Write a response that appropriately completes the request.\n\n### Instruction:\n{instruction}\n\n### Response:"
```

<b>对于 WizardMath</b>，提示词应如下：

**默认版本：**

```
"Below is an instruction that describes a task. Write a response that appropriately completes the request.\n\n### Instruction:\n{instruction}\n\n### Response:"
```

**CoT 版本：** （❗对于 **简单** 的数学问题，我们不建议使用 CoT 提示词。） 

```
"Below is an instruction that describes a task. Write a response that appropriately completes the request.\n\n### Instruction:\n{instruction}\n\n### Response: Let's think step by step."
```

### GPT-4 自动评估

我们采用了 FastChat 提出的基于 GPT-4 的自动评估框架来评估聊天机器人模型的性能。如下图所示，WizardLM-30B 取得了比 Guanaco-65B 更好的结果。
<p align="center" width="100%">
<a ><img src="imgs/WizarLM30b-GPT4.png" alt="WizardLM" style="width: 100%; min-width: 300px; display: block; margin: auto;"></a>
</p>

### WizardLM-30B 在不同技能上的表现

下图比较了 WizardLM-30B 和 ChatGPT 在 Evol-Instruct 测试集上的能力。结果表明，WizardLM-30B 的平均性能达到了 ChatGPT 的 97.8%，在 18 项技能上达到近 100%（或更多）的能力，在 24 项技能上能力超过 90%。

<p align="center" width="100%">
<a ><img src="imgs/evol-testset_skills-30b.png" alt="WizardLM" style="width: 100%; min-width: 300px; display: block; margin: auto;"></a>
</p>

### WizardLM 在 NLP 基础任务上的表现

下表提供了 WizardLMs 与其他 LLMs 在 NLP 基础任务上的对比。结果表明，与相同规模的 LLaMa 模型相比，WizardLMs 一致地表现出更卓越的性能。此外，我们的 WizardLM-30B 模型在 MMLU 和 HellaSwag 基准测试中展现出与 OpenAI 的 Text-davinci-003 相当的性能。

| 模型            | MMLU 5-shot | ARC 25-shot | TruthfulQA 0-shot | HellaSwag 10-shot | 平均    |
|------------------|-------------|-------------|-------------------|-------------------|------------|
| Text-davinci-003 | <u>56.9<u/> | **85.2**    | **59.3**          | <u>82.2<u/>       | **70.9**   |
|Vicuna-13b 1.1   | 51.3        | 53.0        | 51.8              | 80.1              | 59.1       |
|Guanaco 30B   | 57.6        | 63.7        | 50.7              | **85.1**              | 64.3       |   
| WizardLM-7B 1.0      | 42.7        | 51.6        | 44.7              | 77.7              | 54.2       |
| WizardLM-13B 1.0     | 52.3        | 57.2        | 50.5              | 81.0              | 60.2       |
| WizardLM-30B 1.0    | **58.8**    | <u>62.5<u/> | <u>52.4<u/>       | 83.3          | <u>64.2<u/>|

### WizardLM 在代码生成上的表现

下表提供了 WizardLMs 与其他几个 LLMs 在代码生成任务（即 HumanEval）上的综合对比。评估指标为 pass@1。结果表明，与相同规模的 LLaMa 模型相比，WizardLMs 一致地表现出更卓越的性能。此外，我们的 WizardLM-30B 模型超越了 StarCoder 和 OpenAI 的 code-cushman-001。而且，我们的代码 LLM，WizardCoder，表现极其出色，达到了 57.3 的 pass@1 分数，比开源 SOTA 高出约 20 分。


| 模型            | HumanEval Pass@1 |
|------------------|------------------|
| LLaMA-7B         | 10.5             |
| LLaMA-13B        | 15.8             |
| CodeGen-16B-Multi| 18.3             |
| CodeGeeX         | 22.9             |
| LLaMA-33B        | 21.7             |
| LLaMA-65B        | 23.7             |
| PaLM-540B        | 26.2             |
| CodeGen-16B-Mono | 29.3             |
| code-cushman-001 | 33.5             |
| StarCoder        | <u>33.6<u/>      |
| WizardLM-7B 1.0      | 19.1             |
| WizardLM-13B 1.0     | 24.0             |
| WizardLM-30B  1.0   | **37.8**         |
| WizardCoder-15B  1.0 | **57.3**     |

## 征集反馈
我们欢迎大家使用专业且困难的指令来评估 WizardLM，并在 [issue 讨论](https://github.com/nlpxucan/WizardLM/issues) 区域向我们展示表现不佳的示例并提供建议。我们现在专注于改进 Evol-Instruct，希望在 WizardLM 的下一个版本中缓解现有弱点和问题。之后，我们将开源最新 Evol-Instruct 算法的代码和流程，并与大家一起改进。


## Evol-Instruct 概述

[Evol-Instruct](https://github.com/nlpxucan/evol-instruct) 是一种新颖的方法，使用 LLM 代替人类自动大量生成各种难度级别和技能范围的开放域指令，以提高 LLM 的性能。

<p align="center" width="100%">
<a ><img src="imgs/git_overall.png" alt="WizardLM" style="width: 86%; min-width: 300px; display: block; margin: auto;"></a>
</p>

<p align="center" width="100%">
<a ><img src="imgs/git_running.png" alt="WizardLM" style="width: 86%; min-width: 300px; display: block; margin: auto;"></a>
</p>

## 免责声明

与本项目相关的资源（包括代码、数据和模型权重）仅限于学术研究目的，不得用于商业目的。由任何版本的 WizardLM 生成的内容受随机性等不可控变量的影响，因此，本项目无法保证输出的准确性。本项目不对模型输出内容承担任何法律责任，也不对因使用相关资源和输出结果而造成的任何损失承担责任。

## Star 历史

[![Star History Chart](https://api.star-history.com/svg?repos=nlpxucan/WizardLM&type=Timeline)](https://star-history.com/#nlpxucan/WizardLM&Timeline)
