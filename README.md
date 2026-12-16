# Kling AI for Hermes Agent

Portable Agent Plugins v1 package connecting Hermes Agent to Kling AI's official Global remote MCP server (`https://kling.ai/mcp/plugin`, Streamable HTTP + OAuth 2.1), alongside Kling AI's multimodal creative workflow skills.

## What is included

- **Remote MCP Server (`mcp.json`)**: `https://kling.ai/mcp/plugin` (Streamable HTTP, browser OAuth sign-in, no API key in config).
- **Bundled Skills (`skills/`)**:
  - `kling-ai`: Core routing, OAuth/billing confirmation rules, Elements, saved voices, motion library, uploads, task tracking (`query_tasks`), and audio stem downloads.
  - `kling-ai-generate-image`: Image prompt construction, generation, and editing workflows.
  - `kling-ai-generate-video`: Video prompts, storyboards, HDR settings, text-to-video, image-to-video, 480p-to-1080p draft upgrade (`draft_to_final_video`), omni-reference, keyframe, and motion-control workflows.
  - `kling-ai-generate-audio`: Text-to-audio and audio-edit workflows.

## Suggested Prompts

- Use Kling 4.5 Preview to create a cinematic explainer on the ancient Egyptian pyramids with narration, music, and SFX.
- Use Kling 4.5 Preview to turn my uploaded outfit photo into a natural, realistic UGC video in a modern home.
- Use Kling 4.0 Omni-Ref with my reference video to recreate the viral Chinese Celestial Palace aesthetic and keep its BGM.
- Use Kling 4.0 Omni-Ref with Girl A and Girl B from my Kling Elements to create a cohesive Japanese story music video.
- Use Kling Image 4.0 to create 3 cinematic concept stills for a claymation explainer on Odysseus's journey.

## Installation in Hermes Agent

```bash
hermes plugins install kling-ai
hermes plugins enable kling-ai
```

Or connect the remote Global MCP directly:

```bash
hermes mcp add kling-ai --url https://kling.ai/mcp/plugin --auth oauth
```

## Official Resources

- **Official Kling AI Global MCP Guide**: https://kling.ai/app/mcp/guide
- **Official Kling AI Global Plugin Repo**: https://github.com/klingai-tech/claude-plugin
- **Publisher**: KLING AI Pte Ltd (`https://kling.ai/`)

## Security & Billing Disclosure

- **Hosted-only connector**: No local executable code is shipped; every MCP tool call communicates with `https://kling.ai/mcp/plugin` using OAuth credentials authorized by the user.
- **Credit-consuming operations**: Generation tools (`text_to_image`, `image_to_image`, `text_to_video`, `image_to_video`, `omni_ref_video`, `motion_control`, `text_to_audio`, `audio_edit`, etc.) consume Kling account credits when executed. This package declares `"trust": "untrusted"` under `com.nousresearch.hermes` so Hermes gates write-capable calls for explicit user approval.

## License

MIT — see [LICENSE](LICENSE).
