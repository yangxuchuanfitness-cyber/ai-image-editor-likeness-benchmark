# AI Image Editor Face-Preservation Benchmark (108 Single-Run Edits)

An open, reproducible single-run benchmark measuring how well leading AI photo-editing models preserve a real person's facial identity across background swaps, outfit changes, and hairstyle edits—**without cherry-picking 10th-try outputs**.

- **Full visual side-by-side raw outputs (108 edits):** https://pixmint.ai/likeness-test
- **Interactive 3-model side-by-side workspace:** https://pixmint.ai/image-to-image

---

## Why Single-Run?

Most AI image editor demos showcase cherry-picked outputs after 5–10 retries. In production workflows (portraits, e-commerce fashion lookbooks, and AI video storyboard keyframes), users care about **first-run reliability**: does the model keep the exact person's bone structure, skin texture, hat/glasses, and framing when you ask it to change only one element?

---

## Methodology

- **Subjects:** 12 fictional portraits split into two difficulty tiers:
  - **Tier A — Clean chest-up portraits (6 subjects, 54 edits):** Sharp focus, face occupies ≥10% of the frame, even daylight/studio lighting.
  - **Tier B — Hard real-world photos (6 subjects, 54 edits):** Hats/caps, side profiles, glasses, low-light/cluttered backgrounds, or smaller distant faces.
- **Edit Tasks (3 per subject):**
  1. Background swap (studio / café / outdoor scene)
  2. Outfit swap (fabric, cut, and lighting matched to original pose)
  3. Hairstyle edit (highest-drift category because hair frames facial contour)
- **Models Evaluated (3 models × 36 edits = 108 total single-run edits):**
  - **OpenAI GPT Image 2.5 / 2.6**
  - **Google Nano Banana 2**
  - **ByteDance Seedream (5.0 / 5.5 series)**
- **Scoring:** Automated dlib face-embedding distance (`< 0.6` standard identity threshold; `< 0.35` strict visual likeness) + manual visual audit for reframing, accessory removal, and plastic over-smoothing.

---

## Key Findings

| Metric / Observation | GPT Image 2.5 / 2.6 | Nano Banana 2 | Seedream 5.x |
| --- | --- | --- | --- |
| **Tier A: Clean chest-up portraits (54 edits)** | 18/18 passed strict check | 18/18 passed strict check | 18/18 passed strict check |
| **Instruction adherence ("change only X")** | Strongest — rarely removes hats or reframes | High realism; occasionally shifts pose/accessories if not explicitly locked | Fast composition drafts; occasional subtle smoothing on hard profiles |
| **Skin micro-texture (35mm documentary realism)** | Clean, balanced | Most natural pores & film grain | Crisp editorial look |
| **Hairstyle edit average face-distance shift** | ~0.21–0.23 (lowest visual drift) | ~0.21–0.23 (crisp strands) | ~0.21–0.23 |
| **Best production role** | Default faithful photo edits & accessory lock | Documentary realism & natural skin | Rapid multi-composition drafts |

### 3 Practical Rules to Prevent the "Cousin Effect"

1. **Never stack full-frame edits on top of a generated output.** Always restart from the original source photo (or paint a local brush mask) so tiny facial drifts do not compound.
2. **State explicit negative constraints.** Write *"Keep the exact same face, expression, head angle, hat, glasses, and camera framing unchanged"* instead of only describing the new scene.
3. **Keep the reference face ≥10% of the frame.** Distant faces under 30 px and heavy low-light motion blur caused the largest identity drift across all three models.

---

## Repository Structure

- [`benchmark_summary.csv`](./benchmark_summary.csv) — Structured summary table of edit categories, difficulty tiers, and model observations.
- [`prompts/face-lock-prompts.md`](./prompts/face-lock-prompts.md) — Production prompt templates for background swaps, wardrobe changes, hairstyle edits, flat-lay fashion lookbooks, and AI video keyframes.

---

## Related Workflows (Built on These Findings)

All 108 raw side-by-side outputs—including the 1 provider-blocked run—are published at [pixmint.ai/likeness-test](https://pixmint.ai/likeness-test). The same models can be compared side by side in one workspace at [Pixmint](https://pixmint.ai):

- **Nano Banana 3 Online (Up to 8K + Native Transparent PNG):** https://pixmint.ai/nano-banana-3
- **3-Model Side-by-Side Image Editor:** https://pixmint.ai/image-to-image
- **Flat-Lay to On-Model Fashion Studio (4:5 Shopify / 4:3 Etsy):** https://pixmint.ai/fashion
- **In-Image Text Translation (18 Languages):** https://pixmint.ai/translate-text-in-image
- **Consistent Character Turnarounds & AI Video Keyframes (16:9 / 9:16):** https://pixmint.ai/ai-video-keyframes

## License

MIT — feel free to cite the findings or reuse the prompt templates with attribution.
