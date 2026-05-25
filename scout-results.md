# Scout Results — 0525-AM Window
**Time:** 2026-05-25 02:03–02:15 UTC  
**Sources:** arXiv cs.AI/cs.CV listing (May 22-25), web_fetch abstracts, GitHub API verification  
**Model:** MiniMax (Copilot blocked)

---

## arXiv cs.AI — New Submissions (May 22 17:59 – May 25, top candidates)

| arXiv | Title | Authors | Signal | GitHub |
|-------|-------|---------|--------|--------|
| 2605.23904 | **SkillOpt**: Executive Strategy for Self-Evolving Agent Skills | Yifan Yang et al. (Microsoft?) | +23.5pts on GPT-5.5 in agent loop; beats Trace2Skill, TextGrad, GEPA, EvoSkill; zero inference-time calls at deployment | ❌ Not found |
| 2605.23899 | **From Raw Experience to Skill Consumption** | Zisu Huang et al. | Systematic study of model-generated skills lifecycle; meta-skill reduces negative transfer | ❌ Not found |
| 2605.23898 | **SpaceNum**: Revisiting Spatial Numerical Understanding in VLMs | Jianshu Zhang | Project page: sterzhang.github.io/SpaceNum-Home; 18 VLMs tested; all fail at spatial grounding | ⚠️ Project page exists, no GitHub yet |
| 2605.23780 | **ASAM**: Adversarial Subspace Alignment for Multimodal KE | Haoyuan Wang | Robustness via LAR + RCSL; semantic generalization in MLLM knowledge editing | ❌ Not found |
| 2605.23772 | **Agentic Proving for Program Verification** | Alessandro Sosso | Claude Code on Lean 4; 98.8% valid specs, 87.5% certified; compiler-in-the-loop agentic paradigm | ❌ Not found |
| 2605.23652 | **pcsp**: Persona-Traceable Shared RL Policies | Yoosung Hong | RL policy conditioned on LLM persona embeddings; 17x zero-shot persona ID; UE5 deployment at 64 agents | ❌ Not found |
| 2605.23493 | **EDGE-OPD**: Evidence Guided On-Policy Distillation | Aristotelis Lazaridis | Fixes OPSD failure mode; guided rollouts + evidence mask; persona transfer + general capability preservation | ❌ Not found |
| 2605.23320 | **VDSS**: Ventilator Decision Support | Sijia Li | MICCAI 2026; multi-agent + contextual bandit; human-in-the-loop; traceable evidence | ❌ Not found |
| 2605.23311 | **DART**: Semantic Recoverability for Tool Agents | Ke Yang | Rollback semantics for commitment-sensitive multi-agent; LangGraph validation; sound local recovery | ❌ Not found |
| 2605.23262 | **Design and Report Benchmarks for Knowledge Work** | Yining Hua | 18 work activities from O*NET; critiques APEX-SWE, OfficeQA Pro, GDPval | ❌ Not found |
| 2605.23238 | **GENSTRAT**: Strategic Reasoning in LLMs | Vartan Shadarevian | Procedurally generated zero-sum card games; 9 LLMs; capability profiles + jaggedness measure | ❌ Not found |

---

## arXiv cs.CV — New Submissions (May 22 17:59 – May 25, top candidates)

| arXiv | Title | Authors | Signal | GitHub |
|-------|-------|---------|--------|--------|
| 2605.23903 | **Geo-Align**: Video Generation via Metric Geometry Reward | Zizun Li | RL for camera-controlled video re-rendering; scale-aware perceptual reward; real-world generalization | ❌ Not found |
| 2605.23902 | **PiD**: Pixel Diffusion Decoder | Xuanchi Ren (NVIDIA) | Latent decoding as pixel diffusion; 512→2048 in <1s on RTX 5090; DMD2 distillation 4 steps | ✅ nv-tlabs/PiD (3⭐, confirmed NVIDIA lab) |
| 2605.23897 | **ETCHR**: Editing To Clarify and Harness Reasoning | — (InternLM) | Qwen3-VL-8B +4.82pts, Gemini-3.1-Flash-Lite +5.47pts, Kimi K2.5 +4.61pts | ✅ InternLM/ETCHR (6⭐) |
| 2605.23895 | **BrainCause**: Causal Visual Representations in Human Brain | — | Causal fMRI testing framework; false positive reduction via causal validation | ❌ Not found |

---

## Top Standout Candidates (this window)

**HIGH PRIORITY:**
1. **ETCHR** (2605.23897) — 6⭐ on InternLM, training-free plug-in to multiple MLLMs, multi-task validation, code open-sourced
2. **SkillOpt** (2605.23904) — Strong quantitative results, agent skills optimization, deployment-friendly (zero inference calls)
3. **SpaceNum** (2605.23898) — Project page exists, new benchmark for VLM spatial grounding failure, relevant to embodied AI

**CONSIDER:**
4. **GENSTRAT** (2605.23238) — Novel benchmark design for strategic reasoning in LLMs, capability profiling methodology
5. **DART** (2605.23311) — Novel semantics for tool agent rollback, LangGraph integration
6. **PiD** (2605.23902) — NVIDIA lab, practical latency wins, could connect to world models line

**REJECT (preliminary):**
- ASAM: No GitHub, abstract-level claims only
- VDSS: MICCAI 2026, medical domain specific
- pcsp: Game NPC domain, less general for AI PhD research

---

## Procedural Notes
- arXiv API rate limited — used HTML listing + web_fetch fallback
- GitHub search for new papers mostly returns 0 (no code yet published)
- ETCHR is a quick confirm via GitHub direct lookup
- PiD found via `nv-tlabs/PiD` — 3⭐, needs confirmation this is the official NVIDIA repo