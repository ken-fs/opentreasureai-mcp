# OpenTreasure MCP server

Read-only MCP server for [OpenTreasure](https://opentreasureai.com/), a multi-model AI video, image, audio, and text workspace with upfront credit pricing, non-expiring credit packs, and automatic failed-run refunds.

Ask your AI assistant things like "how many credits does a 5-second Wan 3.0 or Seedance 2.0 video cost on OpenTreasure?" or "which live AI image models support 4K?" and it can look up exact live specs and prices here instead of guessing.

- Endpoint: `https://opentreasureai.com/mcp` (Streamable HTTP)
- No API key, no sign-in
- Read-only: lists models, tool pages, upfront credit estimates, and pricing; cannot upload files, sign in, or spend credits

Listed in the official MCP Registry as `com.opentreasureai/catalog`.

## Tools

| Tool | What it returns | Arguments |
|---|---|---|
| `list_models` | Live AI video (Seedance 2.6, Seedance 2.6 Flash, Kling 4.5, PixVerse V7, HappyWan, HappyWan Prime, Wan 3.0, Seedance 2.5, Seedance 2.5 Flash, Seedance 2.0, Seedance 2.0 Fast, Seedance 2.0 Mini, MAGI-2.5, MAGI-2, MiniMax H3 Max), image (Nano Banana 3, Nano Banana 2, Nano Banana Pro, GPT Image 2.5), audio (Suno v6.1, ElevenLabs v4 Turbo, Sound Effects v2), and text (DeepSeek V4.1 Flash, V4 Pro) models with specs and starting credits. | `category` (optional: `video`, `image`, `text`, `audio`) |
| `search_tools` | Search OpenTreasure tool and model pages by keyword or category. | `query`, `category`, `limit`, `offset` |
| `get_tool` | Full details, workflow steps, FAQs, and related links for one page by slug or URL (e.g. `kling-4-5`, `seedance-2-6`, `happywan`, `nano-banana-3`). | `slug` |
| `estimate_cost` | Exact upfront credit cost and approximate USD price for a video, image, or text model at a given resolution and duration. | `model`, `resolution`, `duration` |
| `get_pricing` | Free signup credits (30 free AI image credits via Google sign-in — 3× 2K images at 10 cr or 2× Pro at 15 cr; image generation from 8–20 cr), video generation starting from the one-time $1.99 First Top-Up (250 credits), monthly/yearly plans (Plus $9.99/1,100, Pro $24.99/3,600, Studio $49.99/7,500 with 365-day rollover), non-expiring credit packs ($1.99 First Top-Up, $4.99 Mini, Starter $12.99/1,200, Creator $29.99/3,200, Studio $69.99/7,200), and refund guarantees. | none |

## Connect

**Claude Code**

```bash
claude mcp add --transport http opentreasure https://opentreasureai.com/mcp
```

**Claude Desktop, Cursor, Windsurf and other clients** that take a JSON config:

```json
{
  "mcpServers": {
    "opentreasure": {
      "url": "https://opentreasureai.com/mcp"
    }
  }
}
```

Clients that only speak stdio can go through [mcp-remote](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "opentreasure": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://opentreasureai.com/mcp"]
    }
  }
}
```

## Try it with curl

```bash
curl -s https://opentreasureai.com/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"estimate_cost","arguments":{"model":"wan-3.0","resolution":"480p","duration":5}}}'
```

The same catalog is also available as plain JSON at `https://opentreasureai.com/api/v1/catalog`, and discovery metadata at `https://opentreasureai.com/mcp/server-card` and `https://opentreasureai.com/.well-known/ai-catalog.json`.

## HappyWan prompts and templates

Prompt templates for [HappyWan](https://opentreasureai.com/happywan) and [HappyWan Prime](https://opentreasureai.com/happywan-prime), with the real prompts they come from, are in **[happywan-prompts.md](happywan-prompts.md)**:

- 5-second templates for text to video, start from a photo, and two reference photos (`@Image1`, `@Image2`), each with tested examples
- four 45-second one-take templates (story, chase, food, pet)
- six tested 45-second prompts we ran ourselves (verified live on OpenTreasure as of 2026-12-24): one prompt, one run, sound included, no editing

Three of the 45-second ones:

### Snow day

[![Snow day, a 45-second HappyWan clip](https://opentreasureai.com/showcase-v3/happywan-45s-snow-day.jpg)](https://opentreasureai.com/happywan)

HappyWan · 720p · 16:9 · 45 s with sound · one run, not edited · took about 38 minutes · [watch the clip](https://opentreasureai.com/showcase-v3/happywan-45s-snow-day.mp4)

```text
One continuous 45-second shot, no cuts. A snow day in a small New England town, fresh snow on every roof. 0-10s: the camera follows two kids in bright winter coats racing a red sled down a hill, snow spraying, both screaming with joy. 10-22s: at the bottom their dad ambushes them with a snowball, they fight back and he falls backwards into a snowbank, laughing. 22-34s: the three of them build a snowman together, the little girl pushes in a carrot nose and shouts "He's perfect!". 34-45s: they stomp into a warm wooden house, mom hands out mugs of hot cocoa with marshmallows by a crackling fireplace, and the camera slowly pulls back through the frosty window as snow keeps falling. Sound: crunching snow, kids laughing, wind, fireplace crackle, soft acoustic music.
```

[Run this prompt on HappyWan](https://opentreasureai.com/happywan)

### Christmas puppy

[![Christmas puppy, a 45-second HappyWan Prime clip](https://opentreasureai.com/showcase-v3/happywan-prime-45s-christmas-puppy.jpg)](https://opentreasureai.com/happywan-prime)

HappyWan Prime · 720p · 9:16 · 45 s with sound · one run, not edited · took about 9 minutes · [watch the clip](https://opentreasureai.com/showcase-v3/happywan-prime-45s-christmas-puppy.mp4)

```text
One continuous 45-second vertical shot, no cuts. Christmas morning in a cozy American living room, a decorated tree with warm fairy lights, snow falling outside the window. 0-10s: two kids in matching red pajamas run down the stairs and slide to a stop in front of the tree, gasping. 10-22s: their dad sets down a big box with a red bow; the box wobbles and a tiny bark comes from inside. 22-34s: the girl lifts the lid and a golden retriever puppy pops its head out, she screams "A puppy!" and her brother covers his mouth, both of them tearing up with joy. 34-45s: the puppy licks their faces as they hug it on the rug, mom laughs behind the camera, and the camera slowly pulls back to show the whole family by the glowing tree. Sound: kids laughing, puppy barks, crackling fireplace, soft Christmas music.
```

[Run this prompt on HappyWan Prime](https://opentreasureai.com/happywan-prime)

### Night market

[![Night market, a 45-second HappyWan Prime clip](https://opentreasureai.com/showcase-v3/happywan-prime-45s-night-market.jpg)](https://opentreasureai.com/happywan-prime)

HappyWan Prime · 720p · 9:16 · 45 s with sound · one run, not edited · took about 10 minutes · [watch the clip](https://opentreasureai.com/showcase-v3/happywan-prime-45s-night-market.mp4)

```text
One continuous 45-second vertical shot, no cuts. A busy night market, warm string lights and steam everywhere. 0-10s: handheld camera weaves through the crowd toward a small food stall, sizzling sounds getting louder. 10-22s: the cook, a cheerful middle-aged man in a white apron, slaps dough onto a hot griddle, flips a scallion pancake high into the air and catches it, the crowd cheers. 22-34s: he cracks an egg onto it, brushes on sauce, folds it with quick hands and slides it into a paper bag, smiling at the camera: "Careful, it's hot!". 34-45s: a hand takes the bag, takes a big bite, the crust crackles, and the camera pulls back as the stall glows in the middle of the moving crowd. Sound: griddle sizzle, crowd chatter, cheering, light street music.
```

[Run this prompt on HappyWan Prime](https://opentreasureai.com/happywan-prime)

## Latest guides & viral templates (updated 2026-12-29)

- Live model pages & head-to-head benchmarks: [Seedance 2.6 vs Kling 4.5 vs HappyWan](https://opentreasureai.com/seedance-2-6-vs-kling-4-5-vs-happywan) · [Seedance 2.6 Prompts](https://opentreasureai.com/blog/seedance-2-6-prompts) · [New Year 2027 Guide](https://opentreasureai.com/new-year-2027) · [Kling 4.5](https://opentreasureai.com/kling-4-5) · [What Is PixVerse V7?](https://opentreasureai.com/blog/what-is-pixverse-v7) · [PixVerse V7 vs Seedance 2.5 vs HappyWan](https://opentreasureai.com/blog/pixverse-v7-vs-seedance-2-5-vs-happywan) · [What Is Kling 4.5?](https://opentreasureai.com/blog/what-is-kling-4-5) · [HappyWan vs Wan 3.0 vs Seedance 2.5](https://opentreasureai.com/blog/happywan-vs-wan-3-0-vs-seedance-2-5)
- Image generation starts at **8–10 credits** (Nano Banana 3 from 8 cr, Nano Banana 2 & GPT Image 2.5 Medium at 10 cr, Nano Banana Pro at 15 cr, GPT Image 2.5 High at 20 cr) — new Google accounts start with **30 free AI image credits** (up to 3 free 2K images, no card required). Video generation starts from the one-time **$1.99 First Top-Up (250 credits)** with no subscription.
- Holiday & New Year full-length 720p viral video templates (each includes **2 free 9:16 keyframe previews at 0 credits** powered by OpenAI GPT Image before paying): [Leaving My Old Self in 2026](https://opentreasureai.com/leaving-my-old-self-in-2026), [Goodbye 2026 Hello 2027](https://opentreasureai.com/goodbye-2026-hello-2027), [B&W Christmas Lights Portrait](https://opentreasureai.com/bw-christmas-lights-portrait), [3D Pixar Snow Globe Video](https://opentreasureai.com/pixar-snow-globe-video), [Elf on the Shelf Moving](https://opentreasureai.com/elf-on-the-shelf-moving)

## About this repo

The MCP server runs on opentreasureai.com itself; this repository only holds the documentation, the `server.json` metadata, and the HappyWan prompts we tested.

## License

MIT
