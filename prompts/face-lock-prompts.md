# Face-Lock Prompt Templates (Verified Across 108 Single-Run Edits)

These templates follow the exact structure that minimized facial drift across GPT Image 2.5/2.6, Nano Banana 2, and Seedream 5.x.

## 1. Background Swap (Strict Identity & Accessory Lock)
```text
Replace only the background with a sunlit minimalist cafe interior with soft window light and shallow depth of field.
Keep the subject's exact face, facial bone structure, skin texture, expression, hairstyle, hat/glasses, clothing, body pose, and camera framing completely unchanged.
Match the ambient light on the edges of the hair and shoulders naturally. Photorealistic 35mm photography.
```

## 2. Outfit Swap (Portrait / Lookbook)
```text
Change only the subject's jacket to a tailored charcoal wool blazer over a white crew-neck tee.
Preserve the exact same person, face, head angle, hairstyle, hands, background, and lighting direction.
Keep natural fabric folds and realistic shoulder drape matching the original posture.
```

## 3. Hairstyle Edit (Minimizing Contour Drift)
```text
Change only the hairstyle to a shoulder-length layered bob with soft natural texture.
Do not alter the face shape, eyes, nose, lips, eyebrows, skin pores, age, clothing, pose, or background.
Keep realistic stray hairs and natural lighting consistent with the original photo.
```

## 4. Flat-Lay Garment to 4:5 On-Model Fashion Shot
```text
Dress a studio fashion model in the exact garment from the reference photo.
Preserve the exact neckline, sleeve length, print/pattern placement, buttons, stitching, and fabric drape.
Clean neutral light-gray studio backdrop, soft editorial daylight, full 4:5 vertical framing.
```

## 5. AI Video First Frame / Last Frame Continuity
```text
Generate a 16:9 medium close-up shot of the exact same character from the reference image, wearing the identical outfit and accessories.
Maintain identical facial proportions, hair silhouette, and color grading so this frame transitions smoothly as a matched keyframe in Kling, Runway, or Veo.
```

---
Test these templates side by side across GPT Image 2.6, Nano Banana 2, and Seedream 5.5 at https://pixmint.ai/image-to-image.
