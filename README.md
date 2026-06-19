# Mac-FaceTime: Mac-use AI Voice Agents

Control your entire Mac with AI voice Agents, via:

1. **FaceTime**: Text your Mac asking to start a FaceTime, it starts a session and shares screen. Then, talk naturally to instruct any computer-related task.
2. **iMessage**: Text any other prompt, it will fulfill your task

## FaceTime Demo

<a href="https://www.youtube.com/watch?v=zN96RdE0OSg" target="_blank">
  <picture>
    <img src="https://img.youtube.com/vi/zN96RdE0OSg/maxresdefault.jpg" alt="Project Demo (YouTube)" />
  </picture>
</a>

> Click the image to watch the full demo on YouTube.

## iMessage Demo

https://github.com/user-attachments/assets/77a8fe7f-ca2f-4002-9a24-dcf0cfffc0de

## Overview

The project is organized into three folders:

1. `Agent-S` — Fork of the current SoTA computer-use agent framework
2. `backend` — Flask server to handle iMessage/FaceTime and generate voice transcriptions and replies
3. `frontend` — UI to prompt and view current actions of Agent S

![Mac-FaceTime System Diagram](docs/diagram.png)

## Quick Start

All you need is a single LLM key. Export `OPENAI_API_KEY` (or swap in the key for your preferred provider) and you're ready.

**1. Install dependencies**

```bash
git clone https://github.com/kritayyyy/Mac-FaceTime.git
cd Mac-FaceTime

# Setup Agent-S
cd Agent-S
uv sync

cd ..

# Setup backend
cd backend
uv sync

cd ..

# Setup UI
cd frontend
SHARP_IGNORE_GLOBAL_LIBVIPS=1 npm install --ignore-scripts
npm rebuild sharp
```

**2. Provide your API key**

```bash
# Put this in ~/.zshrc or export it manually
# Grok is recommended and is currently working with no issues
export GROK_API_KEY="xai-your-grok-key"

# There are some issues with OpenAI (it worked at one point though!)
export OPEN_API_KEY="sk-your-openai-key"
```

See the `run_*.sh` files in Agent-S for an idea of what providers are supported and how to add your own.

```bash
# Optional: To enable TTS and STT
export FISH_API_KEY="key"
```

Get your Fish Audio API key here: https://fish.audio/app/api-keys/

**3. Give Agent Permission to Control Keyboard/Mouse**

When you launch for the first time (see final step), you will be prompted to give permissions to `Terminal` or `VS Code`, etc. This is required for the Agent to control your computer.

|                     Accessibility                     |                   Automation                    |                    Disk Access                    |
| :---------------------------------------------------: | :---------------------------------------------: | :-----------------------------------------------: |
| ![Accessibility Permissions](/docs/accessibility.png) | ![Automation Permissions](/docs/automation.png) | ![Disk Access Permissions](/docs/disk-access.png) |

**4. Route FaceTime audio input/output (optional)**

To route audio directly from FaceTime to the AI Agent, install a lightweight MacOS app. This is optional if you want to use iMessage only.

![FaceTime Audio Setup](/docs/facetime-audio.png)

- Install BlackHole App (Install _both_ 2 and 16 channel versions. No config needed): https://github.com/ExistentialAudio/BlackHole
- Restart computer
- In FaceTime menu, `Video->Microphone` set to BlackHole 2ch. And `Video->Output` set to BlackHole 16ch

**5. Launch Mac-FaceTime**

In the base directory:

```bash
# Run everything (UI, backend, Agent S). Change as needed for correct LLM provider
./run.sh
```

## Why Mac-FaceTime?

#### 1. Seamless Remote Control

Why download clunky remote desktop apps when you can simply **FaceTime your Mac**?  
Mac-FaceTime lets you call or message your computer directly through **native Apple interfaces** — no extra setup, no third-party tools, just the simplicity of FaceTime and iMessage.

#### 2. Human-Level Intelligence

Powered by the **Agent S3** framework, Mac-FaceTime achieves **state-of-the-art** performance on common computer-use tasks — surpassing existing systems like OpenAI or Anthropic's Computer-Use Agents.  
It brings **human-level computer interaction** to everyone, accessible from anywhere in the world.

## Tech Stack

- **Backend**: Python, Flask, WebSockets
- **Frontend**: React, TypeScript, Electron, Vite
- **AI**: Agent S3 (SoTA computer-use agent), Fish Audio (TTS/STT)
- **Integration**: iMessage, FaceTime, BlackHole audio routing
