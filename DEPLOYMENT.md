# Deploy ExaMast AI

## Vercel

1. Extract the ZIP. Do not upload the ZIP inside another folder.
2. The selected project root must directly contain `package.json`, `backend.js`, `vercel.json`, `api/`, and `public/`.
3. Set Framework Preset to **Other**.
4. Leave Build Command and Output Directory empty.
5. Add server-side Environment Variables in Vercel Project Settings:
   - `GEMINI_API_KEY`
   - `GEMINI_MODEL=gemini-3.1-flash-lite-preview`
   - `HF_TOKEN` (optional, required for image generation)
   - `HF_TOKENS` (optional comma-separated failover tokens)
   - `EXAMAST_CREATOR_PASSWORD`
   - `MAQBOOL_ONLY_PASSWORD`
   - `COOKIE_SECRET`
   - `IMAGE_RATE_LIMIT=20`
   - `IMAGE_RATE_WINDOW_MS=60000`
6. Do not add `PORT` on Vercel.
7. Redeploy without using an old build cache.

The project intentionally contains no `.env` file or secret values. `api/index.js` is the Vercel function adapter, while `backend.js` is shared by Vercel and local `npm start`.
