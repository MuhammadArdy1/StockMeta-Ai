# StockMeta-Ai
StockMeta AI — Browser-based image captioning

HOW TO USE
1. Upload the StockMeta_AI_V3 folder contents to Cloudflare Pages.
2. Ensure index.html is at the root of the deployed site.
3. Open the website, upload an image, choose 5–49 tags, and tap Analyze image.

TECHNICAL NOTES
- Uses Transformers.js 3.7.2 and Xenova/vit-gpt2-image-captioning from Hugging Face.
- No Gemini API, no API key, and no server-side AI API calls.
- The model downloads from the Hugging Face model CDN on first use. Internet is required for that download.
- Image captioning runs in the browser. It may be slow or memory-intensive on some Android phones.
- The title is based on the model caption. Tags are generated using local keyword rules and synonym mappings, not a generative language model. Always review tags for accuracy before submitting to Adobe Stock.
- This is a prototype. Browser caching may retain model files, but offline operation is not guaranteed.
