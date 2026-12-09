# Real-time Hebrew voice assistant – isolated SIP proof of concept

## Status
Planning / infrastructure assessment only. This branch is isolated from both deployment branches.
Nothing in this folder is wired into the production IVR, and no live service is changed.

## Goals
- Natural turn-taking in Hebrew, with interruption / barge-in.
- One continuous conversation per caller/session, retaining the current caller identity model.
- Start audio playback as soon as the first safe speech chunk is ready.
- Keep menu mapping unchanged: 0 central assistant, 1 assistants, 2 AI tools, 3 tools, 4 personal area, 5 management.
- Keep existing authentication, authorization, encrypted secrets and database controls unchanged.
- Use self-hostable open-source components where their model and voice licenses permit it.

## Proposed topology

Yemot business PBX / SIP route
    -> public SIP endpoint (SIP signaling + RTP media)
    -> LiveKit SIP service + LiveKit server + Redis
    -> real-time voice agent (Pipecat or LiveKit Agents; choose after a minimal latency test)
       -> Hebrew ASR: Ozen / another verified Hebrew model
       -> LLM: a small Qwen instruct model, self-hosted if hardware permits
       -> Hebrew TTS: BlueTTS only after confirming model/voice license and Hebrew male voice quality
    -> stream audio back over SIP

The existing Flask services remain the control plane and data store. They should not handle RTP media.

## Infrastructure findings
- The existing yemot-smart-search Render service is a Free Web Service. Render Web Services expose one public HTTP(S) port through the Render load balancer; this is not a suitable public SIP/RTP endpoint.
- LiveKit self-hosted SIP requires a public SIP signaling port (normally 5060 UDP/TCP) and a public RTP UDP port range (default 10000–20000). LiveKit media also requires its configured RTC UDP/TCP ports.
- Google Colab is suitable for short model experiments only. It is not a persistent SIP/RTP host and must not be used as the production phone gateway.
- A separate always-on Linux host / VM with a public IP and configurable firewall is required for a self-hosted, fully open-source route. This may incur infrastructure cost even when all software is free.

## Components to validate before selecting
1. SIP compatibility: PBX must route the selected extension/trunk to a public SIP URI or support a SIP registration / trunk arrangement accepted by the gateway.
2. Audio negotiation: test G.711 A-law / mu-law (common in telephony), packetization, DTMF, echo and one-way-audio behavior.
3. ASR: test Hebrew accuracy and first-partial-transcript latency using telephone-band audio, not studio recordings.
4. TTS: verify Hebrew male voice, pronunciation, streaming/chunk API, and model/voice license.
5. LLM: benchmark a small model on the target host; keep response latency and Hebrew quality acceptable.
6. Barge-in: stop queued TTS immediately when caller speech begins; don't confuse background noise with interruption.
7. Persistence: use existing caller/session identity and transcript storage only after confirming schema; never log SIP passwords or raw credentials.

## Security and rollout rules
- Never commit SIP username/password, PBX secrets, API keys, or private phone numbers.
- Store any required credentials only in the deployment secret manager / environment variables.
- Do not change the current security configuration.
- Do not change the live main menu or production branches during the POC.
- First run a local / Colab model benchmark, then a private SIP test call, then a small controlled pilot. Production cutover requires explicit approval.

## Exact user-side information needed later (do not send secrets in chat)
Ask the PBX provider for:
- Whether an extension can route an incoming call to an external SIP URI (IP:port / domain), or whether the gateway must register as a SIP client.
- Supported SIP transports: UDP, TCP or TLS.
- Supported codecs (prefer G.711 A-law and/or mu-law).
- Whether the provider can route only extension 0 / a test extension to the new gateway.
- Whether the PBX uses a static public IP allowlist or SIP username/password authentication.

Only share non-secret capability answers. SIP credentials, if needed, must be entered directly into the secure host's secret settings, never pasted into chat or committed to Git.

## Current next step
Choose a suitable always-on Linux host that allows inbound UDP and a public IP. Before paying for anything, check whether the user already has an eligible machine / server or whether the PBX provider offers a test SIP destination. No live deployment is performed by this POC branch.