# Prompt Seeds API

**Human-curated creative ingredients for AI prompts, storytelling, worldbuilding, game development and image generation.**

Prompt Seeds (also called prompt-seeds) is a REST API that returns creative seeds: dynamics, motifs, moods and color palettes. The core endpoints use hand-curated values rather than generative AI. Optional AI-powered endpoints build on those values to provide character, location and monster impressions or gradual transitions.

**[Find Prompt Seeds API on RapidAPI](https://rapidapi.com/D%C3%A9sir%C3%A9eNordlund/api/prompt-seeds-api)** · [OpenAPI specification](openapi.json)

## What can I use Prompt Seeds for?

- Creative writing and story inspiration: introduce unexpected emotional tones, tensions and motifs.
- AI prompt engineering: add external creative ingredients to language or image model prompts.
- RPG and worldbuilding tools: inspire characters, places and creatures.
- Game development and visual design: explore themes and color palettes.

## REST API endpoints

All endpoints below use GET. Subscribe through RapidAPI and use the request URL and authentication headers shown in its endpoint console.

| Path | Purpose |
| --- | --- |
| `/v1/draw` | Complete, coherent creative seeds |
| `/v1/dynamics` | Forces and tensions |
| `/v1/motifs` | Visual scenes and subjects |
| `/v1/mood` | Emotional tone |
| `/v1/palette` | Colors and accent color |
| `/v1/motifs/categories` | Available motif categories |
| `/v1/ai/transition` | Gradual transition between two values |
| `/v1/ai/character` | A character's first impression |
| `/v1/ai/location` | A location's first impression |
| `/v1/ai/monster` | A monster's first impression |

AI endpoints require an AI-enabled subscription. The draw endpoints return curated values without AI generation. The `count` parameter supports 1–10 results (default 1). Motifs and complete draws can be filtered by comma-separated categories, such as `nature,surreal`.

## Example: a complete creative seed

Request: `GET /v1/draw?count=1`

```json
{
  "results": [{
    "dynamics": "confidence, charisma, creative leadership",
    "motifs": "owl on a branch, dark trunks, pale light shafts",
    "mood": "hopeful, luminous",
    "palette": {
      "colors": ["midnight blue", "black", "indigo", "teal", "pale gold"],
      "accent": "yellow"
    }
  }]
}
```

This is an illustrative response from the API specification. The four values in a complete draw belong together; values from separate calls are not necessarily related.

## Quick start

1. Open [Prompt Seeds API on RapidAPI](https://rapidapi.com/D%C3%A9sir%C3%A9eNordlund/api/prompt-seeds-api).
2. Choose a subscription and open the Draw endpoint.
3. Use RapidAPI's generated request URL and headers. Keep your API key private.
4. Use the returned JSON as creative input to your application or AI workflow.

### C# example

```csharp
using var client = new HttpClient();
var url = Environment.GetEnvironmentVariable("PROMPT_SEEDS_DRAW_URL")
    ?? throw new InvalidOperationException("Set the RapidAPI Draw request URL.");
var key = Environment.GetEnvironmentVariable("RAPIDAPI_KEY")
    ?? throw new InvalidOperationException("Set your RapidAPI key.");
using var request = new HttpRequestMessage(HttpMethod.Get, url);
request.Headers.Add("X-RapidAPI-Key", key);
request.Headers.Add("X-RapidAPI-Host", new Uri(url).Host);
using var response = await client.SendAsync(request);
response.EnsureSuccessStatusCode();
Console.WriteLine(await response.Content.ReadAsStringAsync());
```

Set `PROMPT_SEEDS_DRAW_URL` to the full Draw endpoint URL shown in RapidAPI, including any query parameters.

## MCP and AI agents

Prompt Seeds is also available through RapidAPI's MCP integration. Visit the [RapidAPI listing](https://rapidapi.com/D%C3%A9sir%C3%A9eNordlund/api/prompt-seeds-api) for the available connection instructions.

## About this repository

This is the public documentation repository for Prompt Seeds API, not its implementation or source dataset. Access the hosted service through RapidAPI. The OpenAPI specification describes the API contract; use the gateway URL and authentication shown in RapidAPI rather than the origin server.
