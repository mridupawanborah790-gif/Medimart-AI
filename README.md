<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/6030e208-0149-49d6-9031-b2a6a25dbac1

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`

## Medimart AI model integration

Medimart AI is configured to use the MedGemma instruction-tuned model by default for chat and multimodal medical-assistant prompts:

- Default model: `google/medgemma-27b-it`
- Optional override: set `VITE_MEDIMART_AI_MODEL` in `.env.local` to test another compatible model.
- Runtime fallback: if the MedGemma model is unavailable for the configured API key, the app falls back to `gemini-3-flash-preview` so users still receive a response.

Reference: Sellergren, Andrew, Kazemzadeh, Sahar, Jaroensri, Tiam, Kiraly, Atilla, Traverse, Madeleine, Kohlberger, Timo, Xu, Shawn, Jamil, Fayaz, Hughes, Cían, Lau, Charles, et al. "MedGemma Technical Report," arXiv:2507.05201, 2025. MedGemma's pre-trained multimodal variants are intended for medical image reporting and natural-language questions about medical images, but they should be treated as assistive and not clinical-grade without validation and fine-tuning.
