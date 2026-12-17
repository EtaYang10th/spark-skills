# SPARK

> **Evidence Over Plans: Online Trajectory Verification for Skill Distillation**
>
> *Structured Pipelines for Autonomous Runnable tasKs and sKill generation*

<p align="center">
  <img src="https://img.shields.io/badge/ICLR-2027%20Accepted-2e7d32.svg" alt="ICLR 2027 Accepted"/>
  <a href="https://arxiv.org/abs/2605.09192">
    <img src="https://img.shields.io/badge/arXiv-2605.09192-b31b1b.svg" alt="arXiv:2605.09192"/>
  </a>
  <a href="https://arxiv.org/pdf/2605.09192">
    <img src="https://img.shields.io/badge/Paper-PDF-1a56db.svg" alt="Paper PDF"/>
  </a>
  <a href="https://etayang10th.github.io/spark-blog/">
    <img src="https://img.shields.io/badge/Blog-spark--blog-1a56db?logo=github&logoColor=white" alt="SPARK blog"/>
  </a>
  <a href="https://github.com/EtaYang10th/spark-skills">
    <img src="https://img.shields.io/badge/Code-GitHub-24292e?logo=github&logoColor=white" alt="SPARK code"/>
  </a>
  <a href="https://huggingface.co/datasets/EtaYang10th/SPARK_PDI_Trajectory">
    <img src="https://img.shields.io/badge/%F0%9F%A4%97%20Dataset-SPARK__PDI__Trajectory-FFD21E?labelColor=1f1300" alt="Hugging Face Dataset"/>
  </a>
  <a href="https://etayang10th.github.io/m3-bench-blog/">
    <img src="https://img.shields.io/badge/Sibling-M³--Bench-7c3aed?logo=github&logoColor=white" alt="M3-Bench blog"/>
  </a>
  <a href="https://arxiv.org/abs/2606.11435">
    <img src="https://img.shields.io/badge/Survey-Skill%20Eval%20%26%20Evolution-0aa?logo=arxiv&logoColor=white" alt="Skill Evaluation and Evolution survey"/>
  </a>
</p>

<p align="center">
  🎉 <b>Accepted to ICLR 2027.</b>
  <br/>
  <b>Paper:</b> <a href="https://arxiv.org/abs/2605.09192">arXiv:2605.09192</a> · <a href="https://arxiv.org/pdf/2605.09192">PDF</a>
  <br/>
  🔗 <b>Project page / Blog:</b> <a href="https://etayang10th.github.io/spark-blog/">https://etayang10th.github.io/spark-blog/</a>
  <br/>
  🤗 <b>Dataset:</b> <a href="https://huggingface.co/datasets/EtaYang10th/SPARK_PDI_Trajectory">huggingface.co/datasets/EtaYang10th/SPARK_PDI_Trajectory</a>
  <br/>
  🧪 <b>Sibling project — M³-Bench:</b> <a href="https://etayang10th.github.io/m3-bench-blog/">https://etayang10th.github.io/m3-bench-blog/</a> · <a href="https://github.com/EtaYang10th/Open-M3-Bench">code</a> · <a href="https://arxiv.org/abs/2511.17729">arXiv 2511.17729</a>
  <br/>
  📚 <b>Related survey:</b> <a href="https://arxiv.org/abs/2606.11435">Agent Skill Evaluation and Evolution: Frameworks and Benchmarks</a> · <a href="https://arxiv.org/abs/2606.11435">arXiv 2606.11435</a>
</p>

<p align="center">
  <img src="figure/pipeline_overview.png" alt="SPARK pipeline overview" width="880"/>
</p>

SPARK is a research prototype that turns **environment-verified trajectories** into reusable agent skills. It is built around two pipelines that compose naturally:

- **Skill generation** — a teacher agent explores a Dockerized task, and a successful trajectory is distilled into a `SKILL.md`.
- **Task construction** — a natural-language prompt is built-and-verified into a runnable, oracle-validated task.

At the centre sits the **Posterior Distillation Index (PDI)** — a trajectory-level score that measures whether a skill is grounded in posterior execution evidence rather than stale prior plans. SPARK uses PDI both as a retrospective diagnostic and as an online intervention signal during exploration.

---

## Highlights

- **Posterior over prior.** Skills are distilled from what the agent *actually observed* in the environment, not from a pre-written plan.
- **Online PDI intervention.** A memo-based PDI proxy monitors exploration in real time and nudges the teacher when trajectories start to ossify.
- **Transferable, cheap student inference.** On 86 tasks across 11 domains, SPARK-generated skills consistently beat no-skill baselines and outperform human-written ones on most student models — student inference runs at roughly `$0.02` per task, up to **1,000× cheaper** than teacher exploration.
- **Full-trajectory logging.** Every run preserves execution logs, verifier signals, and memo histories for trajectory-level analysis.

<p align="center">
  <img src="figure/main_results.png" alt="SPARK vs baseline vs human-written skills" width="640"/>
</p>

---

## Demo

<p align="center">
  <img src="figure/spark_demo.gif" alt="SPARK skill-generation demo" width="820"/>
</p>

---

## Case studies

Two short animations, regenerated directly from the logged trajectories, illustrate when PDI matters most.

### Case 1 · lean4-proof — Non-PDI skill vs PDI-refined skill

Held-out student (Claude Haiku 4.5): 15 trial-and-error commands with repeated failures under the non-PDI skill, then 5 clean commands reaching `reward = 1.0` on the first `lake env lean -DwarningAsError=true` compile once the PDI-refined skill is in place.

<p align="center">
  <img src="figure/case1_lean4_before_after.gif" alt="Case 1: lean4-proof before vs after" width="880"/>
</p>

### Case 2 · Online PDI intervention — w/ PDI vs observe-only

Top row (green panels) uses online PDI intervention; bottom row (red panels) is the observe-only control. Both rows run on the same two tasks with the same budget. The top row **ends early because the agent already solved the task** (reward 1.0 at attempt 8 / attempt 4); the bottom row exhausts the full attempt budget with 0 successes. Orange circles mark soft interventions, red circles mark strong ones.

<p align="center">
  <img src="figure/exploration_dynamics_pdi_two_tasks.gif" alt="Case 2: online PDI intervention dynamics" width="880"/>
</p>

Both animations are produced by small standalone scripts:

```bash
python scripts/make_case1_lean4_gif.py
python scripts/make_exploration_dynamics_gif.py
```

---

## How it works

The skill-generation loop is `execute → judge → reflect → retry → distill`:

1. The teacher agent interacts with a Dockerized environment for up to `N_max` attempts.
2. Each attempt produces a terminal interaction log and a verifier record.
3. **On success** — the full trajectory is compiled into six evidence blocks and distilled into `SKILL.md`:
   *Task Pattern · Execution Chain · Verification · Lessons · Environment · Raw Support Tail.*
4. **On failure** — a five-section *exploration memo* is **completely rewritten** to carry forward only what is useful:
   *Attempts Log · Commands · Verified Facts · Current Error Pattern · Next Strategy.*
   A PDI proxy can then trigger targeted interventions before the next retry.
5. The distilled skill is evaluated cross-model: a weaker student agent runs the same (or independently constructed) tasks with the injected `SKILL.md`.

The task-construction pipeline follows a `blueprint → repair → critique → oracle-validate` pattern; only tasks that pass deterministic oracle verification are accepted.

---

## Requirements

- Python `3.12`
- [`uv`](https://github.com/astral-sh/uv)
- Docker with a working [Harbor](https://github.com/laude-institute/harbor) setup
- An OpenAI-compatible LLM endpoint *(optional: DashScope / DeepSeek / Zhipu are auto-routed by the helper scripts)*

Both pipelines read `OPENAI_API_KEY` and `OPENAI_BASE_URL` from the environment. A local `.env` file is auto-loaded if present:

```bash
cp .env_example .env
```

If you use the helper shell scripts, also fill in `DASHSCOPE_API_KEY` for the qwen workflows.

---

## Quick start

### 1. Install

```bash
uv sync
```

### 2. Generate a task from a prompt

Use the example spec in `spark_tasks_gen/examples/3d_scan_calc_prompt.json`, or write your own JSON with `prompt`, `available_tools`, `environment_hints`, and `constraints`:

```bash
uv run python run_tasks_gen.py \
  --prompt-file spark_tasks_gen/examples/3d_scan_calc_prompt.json \
  --model gpt-5.4
```

The pipeline runs `blueprint → repair → critique → oracle validation` and writes the accepted task to `spark_tasks_gen/generated_tasks/<task-id>/`.

### 3. Generate skills from tasks

```bash
uv run python run_pipeline.py \
  --agent qwen-coder \
  --model qwen3-coder-next \
  --tasks-dir tasks-no-skills \
  --max-retries 3 \
  --parallelism 4
```

Useful flags:

| Flag | Purpose |
|---|---|
| `--pdi-enabled` | Turn on PDI-guided online intervention. |
| `--pdi-observe-only` | Compute PDI without intervening (diagnostics). |
| `--pdi-method {token_overlap,js_divergence}` | Choose the PDI proxy. |
| `--resume` / `--shuffle` / `--shared-result-dir` | Iterative and multi-model workflows. |
| `--no-dashboard` | CLI-only mode (dashboard defaults to <http://localhost:8765>). |

### 4. Evaluate generated skills

`run_eval_skills.py` runs a three-way comparison on the subset of tasks that already have a generated `SKILL.md`:

| Phase | Setup |
|---|---|
| `baseline` | Original `tasks-no-skills`, no skill injected. |
| `generated` | SPARK's `SKILL.md` injected into a staged task under `save/`. |
| `human` | Human-written skills from SkillsBench. |

```bash
uv run python run_eval_skills.py \
  --agent qwen-coder \
  --model qwen3-coder-next \
  --skill-source-model qwen3-coder-next \
  --tasks-dir tasks-no-skills
```

Staging copies are written under `save/` and removed after each run.

---

## Repository layout

```
code/
├── run_tasks_gen.py              # task construction CLI
├── run_pipeline.py               # skill generation CLI (+ dashboard)
├── run_eval_skills.py            # 3-way skill evaluation CLI
├── spark_tasks_gen/              # prompt → blueprint → critique → oracle
├── spark_skills_gen/             # execute → judge → reflect → distill
│   ├── pipeline.py               # main loop
│   ├── skill_evidence.py         # six evidence blocks
│   ├── summarizer.py             # reflect + distill LLM calls
│   ├── judge.py                  # parse result.json → PASS / FAIL / PARTIAL
│   ├── trajectory.py             # trajectory writer + PDI signals
│   └── dashboard/                # FastAPI live dashboard
├── scripts/                      # convenience wrappers (conda env `spark`)
├── figure/                       # illustrations
└── tasks* / save / spark-jobs    # task sources, staging, Harbor outputs
```

### Outputs

After a typical run you will find:

- generated Harbor tasks — `spark_tasks_gen/generated_tasks/<task-id>/`
- task-generation traces — `spark_tasks_gen/generated_tasks/_artifacts/<task-id>/`
- Harbor execution outputs — `spark-jobs/`
- distilled skills and attempt logs — `spark_skills_gen/skills_gen_result/<model>/<task>/`
- evaluation summaries — `spark_skills_gen/skills_eval_result/<model>/<run-id>/`

---

## Dataset: SPARK PDI Trajectory (Hugging Face)

The full exploration memos, successful trajectories, and distilled `SKILL.md` artifacts used for PDI analysis are released on the Hugging Face Hub:

<p align="center">
  <a href="https://huggingface.co/datasets/EtaYang10th/SPARK_PDI_Trajectory">
    <img src="https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-EtaYang10th%2FSPARK__PDI__Trajectory-FFD21E?labelColor=1f1300" alt="SPARK_PDI_Trajectory on Hugging Face"/>
  </a>
</p>

```bash
# via huggingface_hub
pip install huggingface_hub
huggingface-cli download EtaYang10th/SPARK_PDI_Trajectory --repo-type dataset --local-dir ./spark_pdi_trajectory

# or via git (large files use Git LFS / xet)
git clone https://huggingface.co/datasets/EtaYang10th/SPARK_PDI_Trajectory
```

---

## Getting the SkillsBench tasks

`tasks/` and `tasks-no-skills/` reuse the task suite from [SkillsBench](https://github.com/benchflow-ai/skillsbench) ([paper](https://arxiv.org/abs/2602.12670)). A minimal sparse-checkout:

```bash
git clone --filter=blob:none --no-checkout https://github.com/benchflow-ai/skillsbench.git
cd skillsbench
git sparse-checkout init --cone
git sparse-checkout set tasks tasks-no-skills
git checkout main
```

Then copy the folders into your SPARK workspace:

```bash
cp -r skillsbench/tasks            /path/to/SPARK/code/
cp -r skillsbench/tasks-no-skills  /path/to/SPARK/code/
```

---

## Helper scripts

Local convenience wrappers (they assume a `conda` env named `spark`):

- `bash scripts/run_tasks_gen.sh`
- `bash scripts/run_skills_gen.sh`
- `bash scripts/run_eval_skills.sh`

`run_skills_gen.sh` auto-routes credentials for DashScope / DeepSeek / Zhipu based on the model prefix; the Python entry points above remain the more portable option.

---

## Related work

SPARK focuses on the *creation* end of the skill lifecycle — distilling execution-verified trajectories into reusable `SKILL.md` artifacts. For a broader picture of what comes *after* creation — how skills are evaluated, compressed, and continually improved — see our survey:

> **Agent Skill Evaluation and Evolution: Frameworks and Benchmarks.**
> Kexin Ding, Yang Zhou, Can Jin, Feng Tong, Mu Zhou, Dimitris N. Metaxas. arXiv:2606.11435, 2026.
> [arXiv](https://arxiv.org/abs/2606.11435) · [PDF](https://arxiv.org/pdf/2606.11435)

The survey organizes skill **evolution** into four paradigms — execution feedback, trajectory distillation, compression, and reinforcement learning — and analyzes six categories of skill-centric benchmarks. SPARK's PDI-guided, evidence-over-plans distillation sits squarely in the *execution feedback* and *trajectory distillation* paradigms it describes.

---

## Citation

If SPARK or PDI helps your research, please cite:

```bibtex
@misc{zhou2026spark,
  title         = {Evidence Over Plans: Online Trajectory Verification for Skill Distillation},
  author        = {Zhou, Yang and Dong, Zihan and Wang, Zhenting and Jin, Can and
                   Zhao, Shiyu and Guo, Bangwei and Gu, Difei and Zhang, Linjun and
                   Zhou, Mu and Metaxas, Dimitris N.},
  year          = {2026},
  eprint        = {2605.09192},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  url           = {https://arxiv.org/abs/2605.09192}
}
```

You may also cite the companion survey on skill evaluation and evolution:

```bibtex
@misc{ding2026skillsurvey,
  title         = {Agent Skill Evaluation and Evolution: Frameworks and Benchmarks},
  author        = {Ding, Kexin and Zhou, Yang and Jin, Can and Tong, Feng and
                   Zhou, Mu and Metaxas, Dimitris N.},
  year          = {2026},
  eprint        = {2606.11435},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL},
  url           = {https://arxiv.org/abs/2606.11435}
}
```
