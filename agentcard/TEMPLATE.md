# EO-AgentCard

Copy this file to `agentcard/entries/<system-name>.md`, fill in every answer, and open a pull request. Write "not reported" where your paper does not give an item. Section 10.3 of the survey explains each item; Section 10.4 defines the geospatial data contract used in part C. Numbers in square brackets refer to the survey's reference list.

**System:**
**Paper (title, venue or arXiv ID):**
**Code or model link:**

## A. Setup

- [ ] Controller model, size and version, and whether it was trained for EO (none, SFT, RL, memory only).
  - Answer: 
- [ ] Tool library: number of tools, how they are exposed (function calls, code, MCP [58]), and whether tools are real or simulated.
  - Answer: 
- [ ] Environment type: frozen, executable on a snapshot, or live (with the snapshot date).
  - Answer: 

## B. Accuracy

- [ ] Final-answer accuracy on at least one shared benchmark (Earth-Bench Lite or full is the current default) as well as any new benchmark.
  - Answer: 
- [ ] Step-level accuracy where ground truth exists.
  - Answer: 
- [ ] Results broken down by modality (optical, SAR, multispectral or hyperspectral, other) and by number of tool calls (1, 2 to 4, 5 to 8, more than 8), so the reliability curve is visible.
  - Answer: 

## C. Validity

- [ ] Rate of geospatial contract violations: coordinate system mismatch, resolution mismatch, wrong units, date mismatch, ignored masks. Report how they were detected; Section 10.4 gives a contract definition and a verifier procedure.
  - Answer: 
- [ ] Rate of silent tool errors reaching the final answer, if measured [26].
  - Answer: 
- [ ] Refusal rate on unanswerable tasks, and accuracy of the refusals [39].
  - Answer: 

## D. Cost

- [ ] Mean tool calls, LLM calls, input and output tokens, and wall-clock time per task.
  - Answer: 
- [ ] Hardware used at inference.
  - Answer: 

## E. Robustness and leakage

- [ ] Whether memory or training data overlaps the evaluation split.
  - Answer: 
- [ ] Performance on a held-out region or sensor, if available.
  - Answer: 
- [ ] Variance across at least three runs with different seeds or sampling temperatures.
  - Answer:
