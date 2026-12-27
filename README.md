# Face preservation in 108 image editing requests

On November 10, 2026, we ran one request per portrait, task and model in Pixmint. **107 requests produced an image.** Pixmint's own classifier blocked one navy suit edit on a distant subject. The run recorded no refusals from the model providers.

[See the two illustrated comparisons and full results table](https://pixmint.ai/likeness-test) · [Original prompts](prompts/face-lock-prompts.md) · [Results by task](benchmark_summary.csv)

## What we tested

We used 12 fictional portraits, six clear and six difficult, with three edits for each person. We asked for a bright office background, curly auburn hair or a navy suit. Each of the three models received 36 requests. We kept the first attempt for every combination.

| Model | Clear portraits passing | Mean clear distance | Difficult images returned | Difficult portraits passing |
|---|---:|---:|---:|---:|
| GPT Image 2.5 | 18/18 | 0.203 | 18/18 | 11/12 |
| Nano Banana 2 | 18/18 | 0.161 | 18/18 | 12/12 |
| Seedream 5.0 Flash | 18/18 | 0.197 | 17/18 | 10/11 |

A pass required a dlib face distance below 0.50. A smaller distance indicates a closer match. We excluded two difficult inputs from automated scoring because dlib could not detect the faces in the original side profile and sunglasses portrait. We reviewed those images visually. When a face was detectable in the input but missing from the output, we counted that output as a failed check. The blocked request produced no image and is excluded from the likeness score.

## Why the hat matters

[Compare the navy suit edits](https://pixmint.ai/likeness-test#difficult-portraits-54-requests-53-results). Nano Banana 2 passed every eligible difficult check, yet the suit edit removed a cap in one of the portraits we assessed visually. The cap was outside the automated score. Look at the face, clothing, accessories, pose and crop before choosing a result.

[Compare the office edits](https://pixmint.ai/likeness-test#clear-portraits-54-edits). All 54 clear portrait edits passed. The mean distance in the table covers all three tasks, while the example sheet shows only the office edits.

## Using the files

- [The CSV](benchmark_summary.csv) preserves the original column names. The two edit counts refer to requests. Each model column reports the number of images produced and the pass fraction among eligible results. The recommendation field is blank because the test did not establish a universal default.
- [The prompt file](prompts/face-lock-prompts.md) separates the three original instructions from additional writing examples.
- [Open Image to Image](https://pixmint.ai/image-to-image) to try an edit with your own image. The current model selection and examples can change. This experiment covers the three model versions in the table.

## Other tools listed in the original guide

The original [Pixmint](https://pixmint.ai) guide also linked to [Nano Banana 3](https://pixmint.ai/nano-banana-3), [fashion photography](https://pixmint.ai/fashion), [image text translation](https://pixmint.ai/translate-text-in-image) and [video keyframes](https://pixmint.ai/ai-video-keyframes). These tools were outside the 108 requests. The model in the second row of the table was Nano Banana 2.

## License

MIT
