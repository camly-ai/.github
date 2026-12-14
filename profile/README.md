## Camly: AI agents that watch your cameras

Program a camera in plain words, from your own software. Camly keeps watching it and calls you back with a structured answer and the evidence.

- **Ask a camera about the past.** "Did a delivery van stop at the gate this morning?" One look-back searches hours of a camera's archive and returns the best matches, with their pictures.
- **Leave it watching.** A monitor checks the camera on a schedule or on motion, opens an incident when the answer holds, closes it when it clears, and sends a signed webhook with the evidence picture.
- **Any question, a structured answer.** Yes/no events, objects with their boxes, measures (a fill level in %), text read off a label or a plate, and actions seen in short clips.
- **Your cameras stay yours.** The Camly Bridge runs next to the cameras: the archive stays on site and only the pictures Camly checks leave.

```bash
pip install camly        # Python
npm install camly-ai     # JavaScript
```

| Repository | What it is |
|---|---|
| [camly-python](https://github.com/camly-ai/camly-python) | Python client, standard library only |
| [camly-js](https://github.com/camly-ai/camly-js) | JavaScript client for Node, no dependencies |
| [camly-examples](https://github.com/camly-ai/camly-examples) | Look-back, monitors, webhooks, Raspberry Pi, ESP32-CAM |
| [n8n-nodes-camly](https://github.com/camly-ai/n8n-nodes-camly) | n8n community node: start workflows on camera incidents |

A test key answers for free and gives you simulated cameras, so every example runs with no camera at all.

[Get a key](https://platform.camly.ai) · [Docs](https://platform.camly.ai/docs) · [camly.ai/api](https://camly.ai/api) · [Blog](https://blog.camly.ai/en/) · contact@camly.ai
