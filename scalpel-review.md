# Scalpel Review — 0525-AM Window
**Reviewer:** Scalpel (Domain acting as Scalpel — MiniMax model)  
**Time:** 2026-05-25 02:16 UTC  
**Context:** Scout scan of arXiv cs.AI/cs.CV May 22-25, 15 papers total

---

## Scalpel Assessment

### INCLUDE

**1. ETCHR** (2605.23897) — InternLM/ETCHR ⭐6

**Verdict: INCLUDE**
- **Novelty:** Decoupled image editing + understanding model addresses both language-side and generation-side gaps in MLLM reasoning. Two-stage recipe (Reasoning Imitation + Reasoning Enhancement) is methodologically sound.
- **Evidence:** +4.82 pts Qwen3-VL-8B, +5.47 pts Gemini-3.1-Flash-Lite, +4.61 pts Kimi K2.5. Consistent gains across 5 task families. Code开源。
- **Relevance for PhD:** Directly relevant to VLM reasoning, chain-of-thought, multimodal agents. Could inspire research on decoupled visual reasoning systems. Training-free plugin architecture is a interesting research direction.
- **Concerns:** 6⭐ is early-stage; no evidence of community adoption yet. But InternLM is a known lab.

**2. SkillOpt** (2605.23904)

**Verdict: INCLUDE (low confidence pending GitHub)**
- **Novelty:** First systematic controllable text-space optimizer for agent skills. External optimizer model turns scored rollouts into bounded edits on skill doc. Bounded edits + validation score acceptance criterion is a clean formulation.
- **Evidence:** +23.5 pts GPT-5.5 direct chat, +24.8 Codex, +19.1 Claude Code. 52/52 cells best or tied. Transfer experiments show cross-model scale and cross-environment value.
- **Relevance for PhD:** Strong signal for agent systems research. The text-space skill optimization paradigm is a fresh angle vs weight-space only. Directly connects to AI agent PhD interest.
- **Concerns:** No GitHub found. Microsoft-affiliated authors suggest may be industry. But the results are strong enough to warrant inclusion as "pending code."
- **Action:** Flag for Kernel to retry GitHub verification with author name search.

**3. SpaceNum** (2605.23898)

**Verdict: INCLUDE (as benchmark dataset/evaluation paper)**
- **Novelty:** First systematic study of VLM spatial numerical grounding. Two settings (dynamic transitions + static layouts) in AI2-THOR and Isaac Sim. 3,800 samples, 18 VLMs across 6 families.
- **Evidence:** All models fail near random. Explicit reasoning provides only marginal gains. Error analysis reveals shallow spatial cues vs coordinate-aware reasoning.
- **Relevance for PhD:** Important negative result for embodied AI / VLM research. Could motivate new research on grounded spatial reasoning. Benchmark contribution with clear贡缺.
- **Concerns:** No GitHub yet. Project page exists (sterzhang.github.io/SpaceNum-Home). Could be worth checking periodically.

---

### CONSIDER

**4. GENSTRAT** (2605.23238)

**Verdict: CONSIDER**
- **Novelty:** Procedurally generated zero-sum imperfect-information card games for evergreen strategic reasoning evaluation. Capability profile across 6 axes + jaggedness measure. 36,000 matches, 9 LLMs.
- **Evidence:** Newer frontier models score higher. gpt-5 and claude show more volatility than gemini-3.1-pro. Capability profile methodology is the contribution.
- **Relevance for PhD:** Relevant to LLM evaluation research, strategic reasoning, capability profiling. Methodology could transfer to other domains.
- **Concerns:** No GitHub found. This is a benchmark paper, not a method paper. Lower priority for PhD portfolio unless KAS is interested in LLM evaluation.

**5. DART** (2605.23311)

**Verdict: CONSIDER**
- **Novelty:** Semantic recoverability — formalizes when local rollback is semantically valid after downstream commitment. Addresses controller legality vs semantic validity gap.
- **Evidence:** 3 LLM-driven domains, LangGraph validation, 5-domain safety audit. Correctly recovers all commitment-sensitive cases where baseline fails.
- **Relevance for PhD:** Relevant to agent runtimes, tool use, multi-step reasoning systems. Could connect to KAS's OpenClaw work.
- **Concerns:** No GitHub found. Theoretical contribution may be harder to build on without code.

**6. PiD** (2605.23902)

**Verdict: CONSIDER (pending official repo confirmation)**
- **Novelty:** Pixel diffusion decoder — latent decoding as conditional pixel diffusion. DMD2 distillation to 4 steps. 512→2048 in <1s RTX 5090.
- **Evidence:** NVIDIA research lab, project page exists. 13GB peak memory, 210ms on GB200. Better visual fidelity than cascaded super-resolution.
- **Relevance for PhD:** Practical for world models / video generation pipeline. Could connect to Gated DeltaNet-2 / WorldKV line.
- **Concerns:** `nv-tlabs/PiD` has only 3⭐ — not confirmed this is the official NVIDIA repo. Need Kernel to verify.

---

### REJECT

**7. ASAM** (2605.23780) — REJECT: No GitHub, abstract-level claims only, multimodal KE is crowded space.

**8. VDSS** (2605.23320) — REJECT: MICCAI 2026, medical domain, multi-agent + contextual bandit very niche.

**9. pcsp** (2605.23652) — REJECT: Game NPC domain, less general for AI PhD research. UE5 deployment is impressive engineering but not a research contribution.

**10. EDGE-OPD** (2605.23493) — REJECT: On-policy distillation is incremental; persona transfer + general capability preservation is a narrow claim.

**11. Agentic Proving** (2605.23772) — REJECT: Program verification domain; interesting but narrow for AI PhD unless KAS focuses on formal methods.

---

## Summary

**Include (3):** ETCHR (GitHub✅ 6⭐), SkillOpt (pending GH), SpaceNum (project page)
**Consider (3):** GENSTRAT, DART, PiD
**Reject (5):** ASAM, VDSS, pcsp, EDGE-OPD, Agentic Proving

**Procedural note:** model_blocked = Copilot unavailable; all Scalpel analysis done via MiniMax directly.