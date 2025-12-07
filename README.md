# Image Generation Cloudflare Worker

A Cloudflare Worker that generates images using AI models via Cloudflare's AI platform.

## Quick Start

### 1. Install Dependencies

```bash
npm install
# or
pnpm install
```

### 2. Login to Cloudflare

```bash
npx wrangler login
```

### 3. Set API Key Secret

Set your API key as a secret (this will prompt for the key):

```bash
npx wrangler secret put API_KEY
```

**Important:** The API key you set here will be used for authentication. Make sure to use a strong, random key.

### 4. Deploy to Cloudflare

```bash
npm run deploy
# or
pnpm deploy
# or directly
npx wrangler deploy
```

After deployment, you'll get a URL like: `https://img-gen.YOUR_SUBDOMAIN.workers.dev`

## Usage

Send a POST request to your worker URL:

```bash
curl -X POST https://img-gen.YOUR_SUBDOMAIN.workers.dev \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "a beautiful sunset over mountains"}' \
  --output image.jpg
```

**Request Format:**
- Method: `POST`
- Header: `Authorization: Bearer YOUR_API_KEY`
- Header: `Content-Type: application/json`
- Body: `{ "prompt": "your image description" }`

**Response:**
- Content-Type: `image/jpeg`
- Body: JPEG image binary data

## Development

Run locally for testing:

```bash
npm run dev
# or
pnpm dev
# or
npx wrangler dev
```

This will start a local development server. Make sure to set the `API_KEY` secret first.

## Available AI Models

The worker currently uses `@cf/stabilityai/stable-diffusion-xl-base-1.0`. You can change it in `worker.js` (line 32) to any of these models:

- `@cf/blackforestlabs/ux-1-schnell` - Fast generation
- `@cf/bytedance/stable-diffusion-xl-lightning` - Lightning fast
- `@cf/lykon/dreamshaper-8-lcm` - High quality
- `@cf/runwayml/stable-diffusion-v1-5-img2img` - Image to image
- `@cf/runwayml/stable-diffusion-v1-5-inpainting` - Inpainting
- `@cf/stabilityai/stable-diffusion-xl-base-1.0` - Base model (current)

## Project Structure

```
img-gen/
├── worker.js          # Main worker code
├── wrangler.toml      # Cloudflare Workers configuration
├── package.json       # Dependencies and scripts
└── README.md         # This file
```

## Security Notes

- The API key is stored as a Cloudflare secret (encrypted)
- Only POST requests to `/` are allowed
- Bearer token authentication is required
- Invalid requests return appropriate HTTP status codes

