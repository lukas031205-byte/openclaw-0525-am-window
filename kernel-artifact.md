# Kernel Artifact — 0525-AM Window
**Kernel (Domain acting):** MiniMax, 2026-05-25 02:19 UTC

---

## Key Findings for KAS

### 1. ETCHR — Most Actionable This Window
- **Repo:** InternLM/ETCHR (6⭐)
- **What it does:** Decouples image editing model from VLM reasoning. Two-stage: (1) Reasoning Imitation via SFT on edit trajectories, (2) Reasoning Enhancement via VLM-derived rewards for edit correctness + downstream accuracy.
- **Why it matters:** +4-5 pts across Qwen3-VL-8B / Gemini-3.1-Flash-Lite / Kimi K2.5. Training-free plugin — doesn't require fine-tuning the VLM. Relevant to KAS's interest in multimodal reasoning / agent systems.
- **Action:** KAS should `git clone https://github.com/InternLM/ETCHR` and examine the code architecture (how editing model is decoupled from understanding model, reward formulation).

### 2. SkillOpt — Pending Code, High Signal
- **arXiv:** 2605.23904
- **What it does:** Text-space skill optimizer. Separate optimizer model produces bounded add/delete/replace edits on skill doc. Edits accepted only on validation score improvement.
- **Why it matters:** +23.5 pts on GPT-5.5 across 52/52 cells. Zero inference-time model calls at deployment. Beats EvoSkill, Trace2Skill, TextGrad, GEPA.
- **Action:** Retry GitHub search with author name "Yifan Yang" and "SkillOpt" in combination. Also check Microsoft Research org.

### 3. SpaceNum — Negative Result Benchmark
- **Project page:** sterzhang.github.io/SpaceNum-Home
- **What it does:** Evaluates VLM spatial numerical grounding. All 18 VLMs across 6 families fail near random. Explicit reasoning gives only marginal gains.
- **Why it matters:** Negative result is important for embodied AI. Could inspire research on grounded spatial representations. AI2-THOR + Isaac Sim data generation pipeline.
- **Action:** Check if benchmark code/datasets will be released. The sterzhang GitHub account may host the code.

### 4. PiD — Confirmed NVIDIA Lab
- **Repo:** nv-tlabs/PiD (3⭐)
- **What it does:** Pixel diffusion decoder replaces VAE decoder. DMD2 distillation to 4 steps. 512→2048 in <1s RTX 5090.
- **Relevance:** Connects to Gated DeltaNet-2 / WorldKV line (world models / video generation). Could be relevant for long-context visual generation.
- **Action:** Low priority unless KAS is specifically working on generation speedups.

---

## Technical Notes for KAS

1. **ETCHR decoupling insight:** The key architectural move is separating the "edit what to clarify" reasoning model from the "execute the edit" generation model. This is reminiscent of System 1 / System 2 split but in visual modality.

2. **SkillOpt's bounded edit formulation:** The use of textual learning-rate budget + rejected-edit buffer + slow/meta update is similar in spirit to learning rate schedules in gradient descent, but applied to text-space skill modification. Interesting connection to evolutionary algorithms.

3. **SpaceNum failure mode:** VLMs rely on shallow spatial cues rather than stable coordinate-aware representations. This is a fundamental limitation of current vision-language models in embodied settings — relevant to world models research.

---

## GitHub Star Refresh — 60-Day Standouts

From Checkpoint #19 (0525-AM) to this window, no major updates expected since only ~1 day has passed. Gated DeltaNet-2 was already at 128⭐ with +11/day growth rate — may now be ~140⭐.

| Paper | arXiv | GitHub | Est. Stars (0525-AM) | Notes |
|-------|-------|--------|---------------------|-------|
| Claw AI Lab | 2605.22662 | Claw-AI-Lab/Claw-AI-Lab | ~1395 | +2 since 0525-AM |
| Gated DeltaNet-2 | 2605.22791 | NVlabs/GatedDeltaNet-2 | ~140 | +11/day, explosive growth |
| ETCHR | 2605.23897 | InternLM/ETCHR | 6 | NEW this window |
| PiD | 2605.23902 | nv-tlabs/PiD | 3 | NEW this window (NVIDIA lab) |
| WorldKV | 2605.22718 | cvlab-kaist/WorldKV | ~19 | +2 since 0525-AM |
| OlmoEarth | 2604.x | allenai/olmoearth_pretrain | ~230 | Stable |

**SANA-WM and AnyFlow still missing** — both vanished from GitHub. No new information this window.

---

## Procedural Notes
- model_blocked: Copilot unavailable; all work via MiniMax
- GitHub verification via gh api direct lookup + search
- arXiv via HTML listing pages (API rate limited)
- Tavily exhausted from prior windows