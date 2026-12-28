<picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/signature-phone-dark.svg"><source media="(max-width: 600px)" srcset="assets/signature-phone-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/signature-dark.svg"><img src="assets/signature-light.svg" width="100%" alt="Camly. Ask a camera a question in plain words."></picture>

# Program a camera in plain words

Camly gives your software eyes. Send a picture or connect a camera, ask a question the way you would ask a person, and get a structured answer back with the evidence. No model to train, no GPU.

<p>
<a href="https://platform.camly.ai"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-key-dark.svg"><img src="assets/btn-key-light.svg" height="36" alt="Get a free key"></picture></a>&nbsp;
<a href="https://platform.camly.ai/docs"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-docs-dark.svg"><img src="assets/btn-docs-light.svg" height="36" alt="Docs"></picture></a>&nbsp;
<a href="https://camly.ai/api#try"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-try-dark.svg"><img src="assets/btn-try-light.svg" height="36" alt="Try it, no account"></picture></a>&nbsp;
<a href="https://www.youtube.com/watch?v=2XC77uXtpI8"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btn-film-dark.svg"><img src="assets/btn-film-light.svg" height="36" alt="Watch the 2 minute film"></picture></a>
</p>

<a href="https://platform.camly.ai/docs"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/api-dark.svg"><img src="assets/api-light.svg" width="100%" alt="The Camly API: one question in, one structured answer out. Python code asks whether the marked fire exit is blocked, and the JSON answer comes back with flagged, confidence, description and regions."></picture></a>

- **Ask about the past.** "Did a delivery van stop at the gate this morning?" One look-back searches hours of a camera's archive and returns the best matches, with their pictures.
- **Leave it watching.** A monitor checks the camera on a schedule or on motion, opens an incident when the answer holds, closes it when it clears, and sends a signed webhook with the evidence picture.
- **Any question, a structured answer.** Yes/no events, objects with their boxes, measures such as a fill level in %, text read off a label or a plate, and actions seen in short clips.
- **Your cameras stay yours.** The Camly Bridge runs next to the cameras: the archive stays on site and only the pictures Camly checks leave.

A test key answers for free and gives you simulated cameras, so every example runs with no camera at all. No camera yet? [Send one photo](https://platform.camly.ai/docs/one-photo) and read the answer.

## Already in the tools you use

<table>
<tr>
<td width="50%"><a href="https://github.com/camly-ai/n8n-nodes-camly"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/n8n-dark.svg"><img src="assets/n8n-light.svg" width="395" alt="Camly for n8n: install n8n-nodes-camly from Settings, Community nodes"></picture></a></td>
<td width="50%"><a href="https://github.com/camly-ai/ha-camly"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/home-assistant-dark.svg"><img src="assets/home-assistant-light.svg" width="395" alt="Camly for Home Assistant: add camly-ai/ha-camly as a custom repository in HACS"></picture></a></td>
</tr>
</table>

| Repository | What it is |
|---|---|
| [camly-python](https://github.com/camly-ai/camly-python) | Python client, standard library only: `pip install camly` |
| [camly-js](https://github.com/camly-ai/camly-js) | JavaScript client for Node, no dependencies: `npm install camly-ai` |
| [camly-examples](https://github.com/camly-ai/camly-examples) | Look-back, monitors, webhooks, Raspberry Pi, ESP32-CAM |
| [n8n-nodes-camly](https://github.com/camly-ai/n8n-nodes-camly) | n8n community node, also a tool for n8n AI agents. [Guide](https://platform.camly.ai/docs/n8n) |
| [ha-camly](https://github.com/camly-ai/ha-camly) | Home Assistant integration. [Guide](https://platform.camly.ai/docs/home-assistant) |
| [camly-gemini-extension](https://github.com/camly-ai/camly-gemini-extension) | Camly for Gemini CLI, read-only |

**AI assistants.** Camly has an MCP server, so an assistant can look through a camera and read your incidents: [camly.ai/mcp](https://camly.ai/mcp). **Anything with HTTP.** A plain REST API with signed webhooks: [reference](https://platform.camly.ai/docs/reference).

## Links

[camly.ai/api](https://camly.ai/api) · [Docs](https://platform.camly.ai/docs) · [Blog](https://blog.camly.ai/en/) · [Films](https://www.youtube.com/@Camly-AI) · [Hugging Face](https://huggingface.co/camly-ai) · [DEV](https://dev.to/camly) · [X](https://x.com/camlyai) · [LinkedIn](https://www.linkedin.com/company/camly-ai) · contact@camly.ai
