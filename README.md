# LiveKit Ojin Avatar Demo

A LiveKit agent with an Ojin avatar frontend for real-time interactive avatar sessions.

Try it live at https://demo.ojin.ai/livekit/. The full guide is at https://docs.ojin.ai/integrations/livekit.

## Try it with your coding agent

Paste this into a coding agent (Claude Code, Codex, Cursor, ...) that can run shell commands and drive a browser. It clones this repo, sets it up, has you fill in your own keys, starts the demo, checks the avatar appears, cleans up and reports pass or fail per step.

<details><summary>Show the prompt (copy it with the button)</summary>

```text
Set up and smoke-test https://github.com/ojinai/livekit-demo on this machine, then report. Rules: never print, log or commit any secret value; I fill in the keys myself, you only check that the variable names are set.
1. git clone https://github.com/ojinai/livekit-demo && cd livekit-demo
2. Prerequisites: if `git --version`, `uv --version` or `pnpm --version` fails, or `node --version` is below 18.18, stop and tell me how to install it. uv provides Python 3.10 to 3.12 itself, so do not check the system python3.
3. Run `uv sync`, then `cd web && pnpm install && cd ..`.
4. Keys: run `cp .env.example .env` and `touch web/.env.local`. Tell me to fill in .env myself with OJIN_API_KEY, OJIN_CONFIG_ID, LIVEKIT_URL, LIVEKIT_API_KEY, LIVEKIT_API_SECRET and ELEVEN_API_KEY (the default pipeline needs LiveKit Cloud credentials: speech-to-text and the language model run through LiveKit Inference with the LiveKit keys, so no Deepgram or OpenAI key is needed), and to put LIVEKIT_URL, LIVEKIT_API_KEY and LIVEKIT_API_SECRET in web/.env.local as well. In .env each key appears once: set the existing line, do not append a second one. In web/.env.local (empty after touch) create those three lines. Leave OJIN_WS_URL and ELEVEN_VOICE_ID commented out (both are optional; the demo uses a working default voice when ELEVEN_VOICE_ID is unset or empty). Use my own LiveKit Cloud project, not a shared one. OJIN_CONFIG_ID must belong to the same Ojin environment as OJIN_API_KEY (a production key needs a config created in the production dashboard). Wait for me, then check only that each name has a non-empty value, never print the values.
5. Start the agent in the background, logging to a file: `uv run python agent.py dev`. Wait up to 60 seconds (the first start is slow) until the log shows "registered worker". Start the web app in the background, logging to a file: `cd web && PORT=3333 pnpm dev`, and wait until http://localhost:3333 returns 200, for at most 90 seconds and checking every few seconds that the `pnpm dev` process is still running. If it exits early or the 90 seconds pass, record the step as failed with the log tail (no secrets), and go to step 7 to clean up (skip the hang-up if no page is open).
6. Open http://localhost:3333 in a browser (headless Chromium needs --use-fake-device-for-media-stream --use-fake-ui-for-media-stream --autoplay-policy=no-user-gesture-required) and, BEFORE clicking anything, install the frame observer: add a MutationObserver (or a document-level hook) so that every <video> element that appears gets a requestVideoFrameCallback, which you re-register on each callback until a frame with videoWidth of at least 256 is presented (do not use a resize event), recording the maximum videoWidth seen and the time that first frame is presented. Only then click "Start Session". Success needs all of: the agent log contains "OjinSTVClient connected" and does not contain AUTH_FAILED; the page shows a <video> element whose frames reach a videoWidth of at least 256 (the first full-size avatar frame; smaller early frames do not count, and later frames may be smaller). Observe this event-driven, not by polling, using the observer installed before the click; the agent log shows agent_state going listening, thinking, then speaking (the greeting; the first speaking after the click counts). The agent log also contains the conversation transcripts (what the user and the avatar say), so read it only for these signals and do not copy transcript text into your report. If there is no greeting, the usual cause is a text-to-speech error such as an ElevenLabs 403 in the agent log: report it. MODEL_NOT_FOUND or "Model configuration not found" in the agent log usually means OJIN_CONFIG_ID does not belong to the environment of OJIN_API_KEY (also check the ID is a Model Config ID): report it. Time to first frame is the seconds from the click to the first video frame, taken from that recorded first-full-size-frame time. Bound this step: allow up to 300 seconds from the click for the first full-size frame (the first start after a quiet spell is slow), and 60 more seconds for the greeting (agent_state listening, thinking, speaking). If either deadline passes, record step 6 as failed with the missing signals and the agent log tail (no secrets, no transcript text), then go to step 7 to clean up and report fail.
7. Cleanup: if a page is open, click the "Cancel" or "End call" button (aria-label "End call") if present, otherwise close the page. Then stop the agent and the web app and delete the log files. Leave .env and web/.env.local in place for me.
8. Report: pass or fail for each step 1 to 7, the seconds to first frame, and any error text (without secrets). This uses your Ojin, LiveKit and ElevenLabs accounts for a minute or two; that is expected.
```

</details>

## How the plugin is installed

The demo installs Ojin's LiveKit plugin from GitHub (a pinned tag of [ojinai/livekit-agents](https://github.com/ojinai/livekit-agents)) until it ships in LiveKit's own package. The plugin is in review with LiveKit: [livekit/agents#7162](https://github.com/livekit/agents/pull/7162). `uv sync` fetches it, so you need `git`.

## Prerequisites

- Python 3.10–3.12 (`uv` can install a compatible version for you)
- Node.js 18.18+
- [uv](https://docs.astral.sh/uv/getting-started/installation/) package manager
- [pnpm](https://pnpm.io/installation) package manager
- A LiveKit Cloud project: the default pipeline runs speech recognition and the language model through LiveKit Inference, so it needs your LiveKit Cloud credentials (no Deepgram or OpenAI key)

## Credentials

The default agent pipeline uses the following credentials. Create `.env` from
`.env.example` for the agent, and put the three LiveKit values in
`web/.env.local` as well; the web app uses them to create session tokens.

| Environment variable | Used for | Where to get it |
| --- | --- | --- |
| `OJIN_API_KEY` | Connect to Ojin | [Ojin API key instructions](https://docs.ojin.ai/getting-started/authentication.md) |
| `OJIN_CONFIG_ID` | Select the avatar persona | Create a Presence or Portrait configuration in the [Ojin dashboard](https://ojin.ai/dashboard); see [Ojin's config ID guide](https://docs.ojin.ai/models/build-with-python-sdk.md#requirements) |
| `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET` | Connect the agent and web app to a LiveKit project; also authenticate LiveKit Inference, which runs the default speech recognition (Deepgram) and language model (OpenAI) | Create a project in [LiveKit Cloud](https://cloud.livekit.io/); see [LiveKit's quickstart](https://docs.livekit.io/agents/start/voice-ai/) |
| `ELEVEN_API_KEY` | Speech synthesis (TTS) | [ElevenLabs API keys](https://elevenlabs.io/app/developers/api-keys) |

The env examples also include optional settings such as `ELEVEN_VOICE_ID`, an
Ojin realtime endpoint override (`OJIN_WS_URL`, commented out; the default is
`wss://models.ojin.ai/realtime`) and keys for alternate pipelines (`GROQ_API_KEY`, `GOOGLE_API_KEY`). The default
pipeline does not need those optional values.

## Setup

1. Install dependencies:

```bash
# Install Python 3.12 if no compatible version is available
uv python install 3.12

# Install the agent dependencies
uv sync
```

```bash
cd web && pnpm install
```

2. Copy `.env.example` to `.env` and fill in your credentials:

```bash
cp .env.example .env
```

3. Create `web/.env.local` with the same three LiveKit values from `.env`:

```env
LIVEKIT_API_KEY=your_api_key
LIVEKIT_API_SECRET=your_api_secret
LIVEKIT_URL=wss://your-project.livekit.cloud
```

## Running

Start both the agent and the frontend:

```bash
# Terminal 1: Start the agent
uv run python agent.py dev

# Terminal 2: Start the frontend
cd web && pnpm dev
```

The frontend defaults to port 3333. Override it with
`PORT=4444 pnpm dev` if needed.

Each session gets its own room, and the agent joins only rooms this demo
creates (explicit dispatch under the agent name `ojin-avatar-demo`), so it does
not take over other rooms in your LiveKit project. Use your own LiveKit project
anyway.

Open [http://localhost:3333](http://localhost:3333) and click **Start Session** to begin a conversation with the avatar.
