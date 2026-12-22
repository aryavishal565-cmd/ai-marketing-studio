# AI MARKETING STUDIO — Free Starter

A responsive, static website dashboard for a small AI-assisted marketing agency.

## Included
- 8 AI employee role cards and a team brief chat
- Content and caption generator
- Meta ads campaign planner (planning only)
- SEO starter planner
- Poster layout generator that exports editable SVG
- Browser-based image slideshow reel creator (WebM recording where supported)
- One-page website builder that exports HTML
- Local content calendar and saved task/draft counts
- Optional Gemini API text generation

## Run locally
1. Unzip the project.
2. Open `index.html` in Chrome, Edge, Safari or Firefox.
3. No build step or package installation is required.
4. For best video export support use desktop Chrome/Edge. iOS Safari may have MediaRecorder limitations.

## Enable live AI text generation
1. Create an API key in Google AI Studio: https://aistudio.google.com/app/apikey
2. Open Settings & API in the dashboard.
3. Paste the key and select a model currently available to your account.
4. Save and test the connection.
5. Free quota, model availability, region and rate limits are controlled by Google and may change. The app falls back to built-in demo templates when no key is configured.

## Important security note
This is a static, single-user starter. The key is stored in localStorage and browser requests are made directly to the provider. Do not publish this version with a private key embedded or use it for multiple users. For a public production site, create a backend proxy, store API keys in server environment variables, add authentication, rate limits, logging and abuse protection.

## What is not automatically free / not fully connected
- Meta ads spend is always separate from this app. The Meta Ads page prepares campaign plans; it does not publish or manage campaigns.
- Meta Marketing API requires a Meta developer app, business/ad account permissions, review/approval where applicable and access tokens.
- Advanced AI image generation and text-to-video generally require a separate model/provider, hardware or paid quota. Poster Studio exports editable SVG layouts; it is not a photorealistic image model.
- Reel Studio creates a simple slideshow from uploaded photos in the browser. It does not generate cinematic AI motion. It exports WebM where MediaRecorder is supported; use FFmpeg to convert to MP4 if needed.
- Cloud database, user login, scheduling/publishing and analytics integrations are not included in this local starter.

## Suggested production upgrades
1. Backend: Node.js/Express or serverless functions for secure AI calls.
2. Database/auth: Supabase.
3. Workflow automation: self-hosted n8n.
4. Social publishing: official Meta APIs after permissions are granted.
5. Video rendering: FFmpeg on a backend worker.
6. Hosting: static host for frontend plus a secured backend. GitHub Pages can host the static frontend, but never store secrets in its files.
