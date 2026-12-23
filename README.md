# Agentic AI for Earth Observation: A Survey of Tools, Verification, Learning and Evaluation

**Paper:** [https://doi.org/10.22541/essoar.15014626/v1](https://doi.org/10.22541/essoar.15014626/v1) (preprint, ESS Open Archive, 21 December 2026) | [How to cite](#citation)

Companion repository for the survey *Agentic AI for Earth Observation: A Survey of Tools, Verification, Learning and Evaluation* by Dr Bibin Wilson (2026). It holds the paper list, every table of the survey in machine-readable form, the figures and the search queries.

## Contents

- [Paper list](#paper-list): all 83 works cited in the survey, newest first, with arXiv and DOI links.
- `references.csv`: the same references with year, type (peer-reviewed, arXiv-only, other), arXiv ID and DOI.
- `references.bib`: the same references as BibTeX (`@misc` entries; check fields before reuse).
- `tables/`: every table in the paper as CSV, with its caption in the first row. Numbers in the tables are as reported by the original authors, not re-run.
- `figures/`: the figures of the paper (PDF and PNG).
- `search/`: the keyword queries behind the literature collection and `search_counts.py`, which counts matching records on arXiv and OpenAlex.

## EO-AgentCard

The survey proposes EO-AgentCard, a reporting checklist for accuracy, geospatial validity and cost (Section 10.3). To add your system, copy [`agentcard/TEMPLATE.md`](agentcard/TEMPLATE.md) to `agentcard/entries/<system-name>.md`, fill it in, add a row to [`agentcard/entries.md`](agentcard/entries.md) and open a pull request.

## Tables

| File | Caption | Rows |
| --- | --- | --- |
| [table-1](tables/table-1.csv) | Table 1. Closest existing surveys and position papers, and what this survey adds. Venues as of December 2026. | 13 |
| [table-2](tables/table-2.csv) | Table 2. Representative Earth observation agents. "-" means none or not reported. SAR = synthetic aperture radar, MCP = Model Context Protocol, RAG = retrieval-augmented generation, SFT = supervised fine-tuning, RL = reinforcement learning. | 21 |
| [table-3](tables/table-3.csv) | Table 3. Benchmarks and environments for EO agents. | 17 |
| [table-4](tables/table-4.csv) | Table 4. Earth-Bench Auto-Planning accuracy as reported in one paper's comparison [30], on 176 Earth-Bench tasks held out from training; 12 other Earth-Bench tasks were used to build the training data. Baselines are prompt-only and call tools through code. | 5 |
| [table-5](tables/table-5.csv) | Table 5. Reported effect of adding training, memory, verification or harness evolution to a fixed setup. Rows show the size of effect a mechanism can give in its own paper; they are not a ranking. | 9 |
| [table-6](tables/table-6.csv) | Table 6. Proposed contract fields and the check a verifier applies to each. Thresholds, such as the allowed time gap, are task parameters set by the benchmark. | 8 |
| [table-7](tables/table-7.csv) | Table 7. Open problems as research questions, with a measure of progress for each. | 10 |

## Reproducing the search counts

```
python3 search/search_counts.py search/queries.json --since 2023-01-01 --until 2026-12-16
```

The script needs only the Python standard library and network access to export.arxiv.org and api.openalex.org. It counts records published between the two dates.

## Contributing

Corrections, missing papers and new results are welcome as issues or pull requests. Please cite the original paper for every number you add.

## Citation

If this survey or repository helps your work, please cite the paper:

> Wilson, B. (2026). *Agentic AI for Earth Observation: A Survey of Tools, Verification, Learning and Evaluation*. ESS Open Archive. https://doi.org/10.22541/essoar.15014626/v1

```bibtex
@misc{wilson2026agentic,
  title  = {{Agentic AI for Earth Observation: A Survey of Tools, Verification, Learning and Evaluation}},
  author = {Wilson, Bibin},
  year   = {2026},
  month  = dec,
  howpublished = {ESS Open Archive},
  note   = {Preprint},
  doi    = {10.22541/essoar.15014626/v1},
  url    = {https://doi.org/10.22541/essoar.15014626/v1}
}
```

## Paper list

### 2026

- [4] N. Alipour Talemi, J. Boone and F. Afghah, Agentic AI in remote sensing: Foundations, taxonomy, and emerging systems, WACV Workshops (GeoCV) 2026, arXiv 2601.01891. [arXiv](https://arxiv.org/abs/2601.01891)
- [5] M. A. Munir, M. U. Sheikh, A. Shabbir, M. H. Khan, F. Khan, X. X. Zhu, B. Demir and S. Khan, Agentic AI for remote sensing: Technical challenges and research directions, arXiv 2604.24919, 2026. [arXiv](https://arxiv.org/abs/2604.24919)
- [6] M. Hashemi, H. Amiri and A. Züfle, A comprehensive survey of agentic AI for geospatial data, Preprints.org, 2026, doi 10.20944/preprints202601.2236.v2. [DOI](https://doi.org/10.20944/preprints202601.2236.v2)
- [7] J. Pan, L. Yao, Z. Zhang, Y. Zheng, J. Li, X. He, W. Xu, Y. Fu, F. Liu, Z. Liu, J. Yin and X. Huang, From perception to reasoning in remote sensing: A survey and outlook, Preprints.org, 2026, doi 10.20944/preprints202608.1840.v1. [DOI](https://doi.org/10.20944/preprints202608.1840.v1)
- [8] P. Liu and R. Zhuang, Remote sensing agent: Reshaping the paradigm of remote sensing information processing, Remote Sensing, 18(12), 1980, 2026, doi 10.3390/rs18121980. [DOI](https://doi.org/10.3390/rs18121980)
- [10] W. Xu et al., RS-Agent: Automating remote sensing tasks through intelligent agents, Science China Information Sciences, 2026, arXiv 2406.07089. [arXiv](https://arxiv.org/abs/2406.07089)
- [13] Hu et al., RingMo-Agent: A unified remote sensing foundation model for multi-platform and multi-modal reasoning, arXiv 2507.20776, 2026. [arXiv](https://arxiv.org/abs/2507.20776)
- [14] P. Feng et al., Earth-Agent: Unlocking the full landscape of Earth observation with agents, ICLR 2026, arXiv 2509.23141. [arXiv](https://arxiv.org/abs/2509.23141)
- [15] Aoran Xiao et al., GeoMMBench and GeoMMAgent: Toward expert-level multimodal intelligence in geoscience and remote sensing, CVPR 2026, arXiv 2604.08896. [arXiv](https://arxiv.org/abs/2604.08896)
- [18] Boyang Mu, Zhiwei Wei, Mugen Peng and Wenjia Xu, HiRS-Agent: A hierarchical multi-agent system for reliable long-horizon remote sensing task solving, ACM Multimedia 2026, arXiv 2608.30672. [arXiv](https://arxiv.org/abs/2608.30672)
- [19] Z. Sun, Y. Zhou and J. Yang, An LLM-based multi-agent system for remote sensing analysis (ExpertsRS), Big Earth Data, 2026, doi 10.1080/20964471.2025.2600178. [DOI](https://doi.org/10.1080/20964471.2025.2600178)
- [20] Liangtian Liu et al., RS-Claw: Progressive active tool exploration via hierarchical skill trees for remote sensing agents, arXiv 2605.13391, 2026. [arXiv](https://arxiv.org/abs/2605.13391)
- [21] Sijie Zhao et al., OpenEarth-Agent: From tool calling to tool creation for open-environment Earth observation, arXiv 2603.22148, 2026. [arXiv](https://arxiv.org/abs/2603.22148)
- [22] Zeyuan Wang, D. Hou, C. Yang et al., Bidirectional semantic complementary tool retrieval for remote sensing agents, arXiv 2606.07538, 2026. [arXiv](https://arxiv.org/abs/2606.07538)
- [23] Fengxiang Wang et al., Beyond zooming: Learning multi-tool visual reasoning for ultra-high-resolution remote sensing (GeoLens), arXiv 2607.25993, 2026. [arXiv](https://arxiv.org/abs/2607.25993)
- [26] Fuyuan Liu et al., RSure-Agent: Reliable use of tool observations for remote sensing agents, arXiv 2610.04836, 2026. [arXiv](https://arxiv.org/abs/2610.04836)
- [27] Liang Yao et al., RemoteAgent: Bridging vague human intents and Earth observation with RL-based agentic MLLMs, arXiv 2604.07765, 2026. [arXiv](https://arxiv.org/abs/2604.07765)
- [29] Q. Li, K. Chen, Y. Han and X. Xu, Crop-tool-augmented active perception with reinforcement learning for high-resolution remote sensing visual question answering, Remote Sensing, 18(14), 2288, 2026, doi 10.3390/rs18142288. [DOI](https://doi.org/10.3390/rs18142288)
- [30] Kai Ouyang et al., RS-Claw-Evolution: Environment-feedback-driven evolution for lightweight remote sensing agents in long-horizon tasks, arXiv 2609.22258, 2026. [arXiv](https://arxiv.org/abs/2609.22258)
- [31] Bingxian Wu et al., RSMeM: Knowledge-enhanced memory evolution for remote sensing agents with systematic evaluation, arXiv 2607.24772, 2026. [arXiv](https://arxiv.org/abs/2607.24772)
- [32] Pengyu Dai et al., Experience-driven multi-agent systems are training-free context-aware Earth observers (GeoEvolver), arXiv 2602.02559, 2026. [arXiv](https://arxiv.org/abs/2602.02559)
- [33] Xin Xiao et al., GeoForge: Non-parametric self-evolving agents for Earth-observation reasoning, arXiv 2608.10494, 2026. [arXiv](https://arxiv.org/abs/2608.10494)
- [38] C. H. Kao et al., Towards LLM agents for Earth observation (UnivEARTH), Findings of ACL 2026, pp. 2597–2611, arXiv 2504.12110 (an earlier version appeared at the ICML 2025 TerraBytes workshop). [arXiv](https://arxiv.org/abs/2504.12110)
- [40] S. Ma, Z. Li, S. Li, X. Xu, R. Zhu, T. Boston and J. A. Taylor, EO-Gym: A multimodal, interactive environment for Earth observation agents, arXiv 2605.01250, 2026. [arXiv](https://arxiv.org/abs/2605.01250)
- [41] D'Ercole et al., PhiLiveBench: Benchmarking LLMs in agentic frameworks for Earth observation, arXiv 2612.03735, 2026. [arXiv](https://arxiv.org/abs/2612.03735)
- [42] Dat Tien Nguyen et al., TerraBench: Can agents reason over heterogeneous Earth-system data?, arXiv 2606.13148, 2026. [arXiv](https://arxiv.org/abs/2606.13148)
- [43] Maram Hasan et al., GeoDisaster: Benchmarking orchestrated agents for operational disaster geo-intelligence, arXiv 2606.17246, 2026. [arXiv](https://arxiv.org/abs/2606.17246)
- [44] Y. Yan, R. Sun, C. Zhang and J. Wang, AgentEOS-Bench: Benchmarking LLM agents for multi-satellite Earth observation scheduling, arXiv 2612.07180, 2026. [arXiv](https://arxiv.org/abs/2612.07180)
- [45] Zhutao Lv et al., Earth-Agent-Pro: Towards real-world full-chain Earth observation with agents, arXiv 2609.12533, 2026. [arXiv](https://arxiv.org/abs/2609.12533)
- [46] N. Slonim et al., Google Earth AI Geospatial Reasoning Agent: Capabilities and a systematic evaluation, arXiv 2610.15750, 2026. [arXiv](https://arxiv.org/abs/2610.15750)
- [47] K. Kang et al., RingMoClaw: An experience-inspired multi-agent framework for self-evolving research in remote sensing, arXiv 2609.00814, 2026. [arXiv](https://arxiv.org/abs/2609.00814)
- [48] Ruixun Liu et al., ZoomEarth: Active perception for ultra-high-resolution geospatial vision-language tasks, CVPR 2026, arXiv 2511.12267. [arXiv](https://arxiv.org/abs/2511.12267)
- [70] A. Shabbir, M. U. Sheikh, M. A. Munir, H. Debary, M. Fiaz, M. Z. Zaheer, P. Fraccaro, F. S. Khan, M. H. Khan, X. X. Zhu and S. Khan, OpenEarthAgent: A unified framework for tool-augmented geospatial agents, arXiv 2602.17665, 2026. [arXiv](https://arxiv.org/abs/2602.17665)
- [72] A. Pothuri, Z. Jiang, Z. Xu and D. Yang, GISAgentBench: A practitioner-sourced benchmark for evaluating LLM agents on GIS tasks, arXiv 2608.01645, 2026. [arXiv](https://arxiv.org/abs/2608.01645)
- [73] G. Diaz-Ireland, D. Prieto-Herráez, M. García Peces, J. Velázquez and D. Jain, GeoNatureAgent Benchmark: Benchmarking LLM agents for environmental geospatial analysis across frontier and open-weight foundation models, ACM SIGSPATIAL 2026, doi 10.1145/3841645.3844198, arXiv 2606.12821. [arXiv](https://arxiv.org/abs/2606.12821) · [DOI](https://doi.org/10.1145/3841645.3844198)
- [74] H. Wu, L. Xie, S. Hou et al., LLM4GIS: Methods, applications, and prospects, ISPRS International Journal of Geo-Information, 15(10), 471, 2026, doi 10.3390/ijgi15100471. [DOI](https://doi.org/10.3390/ijgi15100471)
- [75] G. Felicia, N. Bryant, H. Putra, A. Gazali, E. Lobo and E. Rojas, From perception to action: Spatial AI agents and world models, arXiv 2602.01644, 2026. [arXiv](https://arxiv.org/abs/2602.01644)
- [79] J. Tang, Y. Yan, Q. Wang et al. (20 authors, including A. Plaza and Y. Zhang), Intelligent remote sensing agents: A survey, preprint, March 2026, with companion paper list at <https://github.com/PolyX-Research/Awesome-Remote-Sensing-Agents>.
- [80] Y. Wang, M. Lou, Z. Guo and T. Wu, Foundation models and AI agents in geographic science: A review, Preprints.org, 2026, doi 10.20944/preprints202608.1861.v1. [DOI](https://doi.org/10.20944/preprints202608.1861.v1)
- [81] S. Z. Ridoy, A. T. Wasi, K. A. Tonmoy and M. R. Parvez, Geo-spatial and geo-temporal reasoning in vision-language and large language models: A review, IJCNLP-AACL 2026, pp. 1377–1411, ACL Anthology 2026.aacl-long.65.
- [82] S. Xu, L. Yao, S. Chen, Y. Wang, S. Di, F. Liu, B. Yao, H. Guo, X. Liu, C. Liang, Y. Luo and M.-L. Zhang, RemoteEvolver: Expanding Earth observation capabilities through agent harness evolution, arXiv 2611.27110, 2026. [arXiv](https://arxiv.org/abs/2611.27110)
- [83] S. Zhao, Z. Zhou, H. Qi, X. Fu, M. Liu, Z. Zheng, J. Xia, J. Wang, W. Xuan and N. Yokoya, The last remote sensing model built by humans? Casting any Earth observation task as recursive self-improvement, arXiv 2610.18845, 2026. [arXiv](https://arxiv.org/abs/2610.18845)

### 2025

- [16] Zhuoran Liu et al., RescueADI: Adaptive disaster interpretation in remote sensing images with autonomous agents, IEEE TGRS, 2025, arXiv 2410.13384. [arXiv](https://arxiv.org/abs/2410.13384)
- [17] Chaehong Lee et al., Multi-agent geospatial copilots for remote sensing workflows (GeoLLM-Squad), IGARSS 2025, arXiv 2501.16254. [arXiv](https://arxiv.org/abs/2501.16254)
- [24] Huan Ning et al., An autonomous GIS agent framework for geospatial data retrieval, International Journal of Digital Earth, 2025, arXiv 2407.21024. [arXiv](https://arxiv.org/abs/2407.21024)
- [25] Bhattaram et al., GeoFlow: Agentic workflow automation for geospatial tasks, ACM SIGSPATIAL 2025, arXiv 2508.04719. [arXiv](https://arxiv.org/abs/2508.04719)
- [28] Fiaz et al., GeoVLM-R1: Reinforcement fine-tuning for improved remote sensing reasoning, arXiv 2509.25026, 2025. [arXiv](https://arxiv.org/abs/2509.25026)
- [34] Zhengchao Chen et al., CangLing-KnowFlow: A unified knowledge-and-flow-fused agent for comprehensive remote sensing applications, arXiv 2512.15231, 2025. [arXiv](https://arxiv.org/abs/2512.15231)
- [37] A. Shabbir et al., ThinkGeo: Evaluating tool-augmented agents for remote sensing tasks, arXiv 2505.23752, 2025. [arXiv](https://arxiv.org/abs/2505.23752)
- [39] Krechetova and Kochedykov, GeoBenchX: Benchmarking LLMs in agent solving multistep geospatial tasks, SIGSPATIAL Workshops 2025, arXiv 2503.18129. [arXiv](https://arxiv.org/abs/2503.18129)
- [68] T. Akinboyewa, Z. Li, H. Ning and M. N. Lessani, GIS Copilot: Towards an autonomous GIS agent for spatial analysis, International Journal of Digital Earth, 18(1), 2497489, 2025, doi 10.1080/17538947.2025.2497489. [DOI](https://doi.org/10.1080/17538947.2025.2497489)
- [71] A. Bell et al., Earth AI: Unlocking geospatial insights with foundation models and cross-modal reasoning, arXiv 2510.18318, 2025. [arXiv](https://arxiv.org/abs/2510.18318)
- [76] J. Feng et al., A survey of large language model-powered spatial intelligence across scales: Advances in embodied agents, smart cities, and Earth science, arXiv 2504.09848, 2025. [arXiv](https://arxiv.org/abs/2504.09848)

### 2024

- [3] K. Kuckreja et al., GeoChat: Grounded large vision-language model for remote sensing, CVPR 2024.
- [9] H. Guo et al., Remote Sensing ChatGPT: Solving remote sensing tasks with ChatGPT and visual models, IGARSS 2024, arXiv 2401.09083. [arXiv](https://arxiv.org/abs/2401.09083)
- [11] Chenyang Liu et al., Change-Agent: Towards interactive comprehensive remote sensing change interpretation and analysis, IEEE TGRS, 2024, arXiv 2403.19646. [arXiv](https://arxiv.org/abs/2403.19646)
- [12] Y. Zhang, C. Wei, Z. He and W. Yu, GeoGPT: An assistant for understanding and processing geospatial tasks, International Journal of Applied Earth Observation and Geoinformation, 131, 103976, 2024; preprint arXiv 2307.07930. [arXiv](https://arxiv.org/abs/2307.07930)
- [35] S. Singh et al., GeoLLM-Engine: A realistic environment for building geospatial copilots, CVPR Workshops 2024, arXiv 2404.15500. [arXiv](https://arxiv.org/abs/2404.15500)
- [36] S. Singh et al., Evaluating tool-augmented agents in remote sensing platforms (GeoLLM-QA), arXiv 2405.00709, 2024. [arXiv](https://arxiv.org/abs/2405.00709)
- [53] X. Guo et al., SkySense: A multi-modal remote sensing foundation model, CVPR 2024.
- [56] F. Liu et al., RemoteCLIP: A vision language foundation model for remote sensing, IEEE TGRS, 2024.
- [57] Z. Shao et al., DeepSeekMath: Pushing the limits of mathematical reasoning in open language models (GRPO), arXiv 2402.03300, 2024. [arXiv](https://arxiv.org/abs/2402.03300)
- [58] Anthropic, Model Context Protocol specification, version 2024-11-05, 2024, <https://modelcontextprotocol.io/specification/2024-11-05>.
- [60] X. Li et al., Vision-language models in remote sensing: Current progress and future trends, IEEE Geoscience and Remote Sensing Magazine, 2024.
- [61] Y. Zhou et al., Towards vision-language geo-foundation models: A survey, arXiv 2406.09385, 2024. [arXiv](https://arxiv.org/abs/2406.09385)
- [63] S. Liu et al., Grounding DINO: Marrying DINO with grounded pre-training for open-set object detection, ECCV 2024, arXiv 2303.05499. [arXiv](https://arxiv.org/abs/2303.05499)
- [69] Q. Lin, R. Hu, H. Li, S. Wu, Y. Li, K. Fang, H. Feng, Z. Du and L. Xu, ShapefileGPT: A multi-agent large language model framework for automated shapefile processing, arXiv 2410.12376, 2024. [arXiv](https://arxiv.org/abs/2410.12376)
- [77] L. Wang et al., A survey on large language model based autonomous agents, Frontiers of Computer Science, 18(6), 186345, 2024, arXiv 2308.11432. [arXiv](https://arxiv.org/abs/2308.11432)

### 2023

- [1] S. Yao et al., ReAct: Synergizing reasoning and acting in language models, ICLR 2023.
- [2] T. Schick et al., Toolformer: Language models can teach themselves to use tools, NeurIPS 2023.
- [49] Y. Shen et al., HuggingGPT: Solving AI tasks with ChatGPT and its friends in Hugging Face, NeurIPS 2023.
- [50] C. Wu et al., Visual ChatGPT: Talking, drawing and editing with visual foundation models, arXiv 2303.04671, 2023. [arXiv](https://arxiv.org/abs/2303.04671)
- [51] N. Shinn et al., Reflexion: Language agents with verbal reinforcement learning, NeurIPS 2023.
- [54] J. Jakubik et al., Foundation models for generalist geospatial artificial intelligence (Prithvi), arXiv 2310.18660, 2023. [arXiv](https://arxiv.org/abs/2310.18660)
- [59] Q. Wu et al., AutoGen: Enabling next-gen LLM applications via multi-agent conversation, arXiv 2308.08155, 2023. [arXiv](https://arxiv.org/abs/2308.08155)
- [62] A. Kirillov et al., Segment anything, ICCV 2023.
- [64] H. Liu et al., Visual instruction tuning (LLaVA), NeurIPS 2023.
- [65] S. G. Patil et al., Gorilla: Large language model connected with massive APIs, arXiv 2305.15334, 2023. [arXiv](https://arxiv.org/abs/2305.15334)
- [66] G. Wang et al., Voyager: An open-ended embodied agent with large language models, arXiv 2305.16291, 2023. [arXiv](https://arxiv.org/abs/2305.16291)
- [67] Z. Li and H. Ning, Autonomous GIS: The next-generation AI-powered GIS, International Journal of Digital Earth, 2023, arXiv 2305.06453. [arXiv](https://arxiv.org/abs/2305.06453)
- [78] Z. Xi et al., The rise and potential of large language model based agents: A survey, arXiv 2309.07864, 2023. [arXiv](https://arxiv.org/abs/2309.07864)

### 2022

- [52] J. Wei et al., Chain-of-thought prompting elicits reasoning in large language models, NeurIPS 2022.
- [55] Y. Cong et al., SatMAE: Pre-training transformers for temporal and multi-spectral satellite imagery, NeurIPS 2022.

## License

Released under the MIT License. See [LICENSE](LICENSE).
