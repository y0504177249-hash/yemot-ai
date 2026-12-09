# Real-time Hebrew voice assistant – isolated SIP proof of concept

## Status
Planning / infrastructure assessment only. This branch is isolated from both deployment branches.
Nothing in this folder is wired into the production IVR, and no live service is changed.

## Goals
- Natural Hebrew conversation with turn detection, interruptions (barge-in), and preemptive generation.
- One continuous conversation per caller/session, retaining the current caller identity model.
- Start audio playback as soon as the first speech chunk is ready; no claim of literally zero latency.
- Keep menu mapping unchanged: 0 central assistant, 1 assistants, 2 AI tools, 3 tools, 4 personal area, 5 management.
- Keep existing authentication, authorization, encrypted secrets and database controls unchanged.
- Use self-hostable open-source components where their code, model, and voice licenses permit it.

## Proposed topology

Yemot business PBX / SIP route
    -> public SIP endpoint (SIP signaling + RTP media)
    -> LiveKit SIP service + LiveKit server + Redis
    -> LiveKit Agents (primary orchestration; native SIP / telephony workflow)
       -> Hebrew ASR: Ozen-v1 (Apache-2.0; validate on telephone-band audio)
       -> LLM: Qwen3-0.6B (Apache-2.0; benchmark Hebrew quality and latency)
       -> Hebrew TTS: BlueTTS BlueV3 (MIT code; bundled voices list includes male voices; verify exact model/voice asset terms)
    -> stream audio back over SIP

Pipecat remains an alternative orchestration framework, but LiveKit Agents is the preferred first experiment because the SIP call path, agent dispatch, turn-taking, interruption and preemptive generation are documented together.
The existing Flask services remain the control plane and data store. They should not handle RTP media.

## Infrastructure findings
- The existing yemot-smart-search Render service is a Free Web Service. Render Web Services expose a public HTTP(S) port through the Render load balancer; that is not a suitable public SIP/RTP endpoint.
- LiveKit self-hosted SIP requires a public SIP signaling port (normally 5060 UDP/TCP) and a public RTP UDP port range (default 10000–20000). LiveKit media also requires configured RTC UDP/TCP ports.
- Google Colab is suitable for short model experiments only. It is not a persistent SIP/RTP host and must not be used as the production phone gateway.
- A separate always-on Linux host / VM with a public IP and configurable firewall is required for a self-hosted, fully open-source route. Software can be free; hosting and bandwidth may still cost money.

## Why these components
- LiveKit Agents has controls for turn detection, endpointing, interruption handling and preemptive generation. These reduce perceived pauses, but do not make latency literally zero.
- LiveKit SIP is self-hostable; its documented default SIP port is 5060 and SIP RTP range is 10000–20000. These must be reachable from the internet.
- Ozen-v1 model card declares Apache-2.0 weights. Hebrew recognition still needs evaluation on compressed telephone audio and noisy callers.
- Qwen3-0.6B model card declares Apache-2.0. It is a small baseline only; its Hebrew answer quality must be benchmarked before production.
- BlueTTS repository declares MIT code, Hebrew support, streaming output, and male voice names including adam, daniel, david, jonathan, ethan, michael and ariel. Confirm the exact model bundle / voice asset terms and listen to samples before choosing.

## Components to validate before selecting
1. SIP compatibility: PBX must route a selected test extension to a public SIP URI or support a SIP registration / trunk arrangement accepted by the gateway.
2. Audio negotiation: test G.711 A-law / mu-law, packetization, DTMF, echo and one-way-audio behavior.
3. ASR: test Hebrew accuracy and first partial-transcript latency using telephone-band audio, not studio recordings.
4. TTS: verify Hebrew male voice, pronunciation, chunked streaming, and model/voice license.
5. LLM: benchmark a small model on the target host; keep response latency and Hebrew quality acceptable.
6. Barge-in: stop queued TTS promptly when caller speech begins; avoid treating background noise as interruption.
7. Persistence: use existing caller/session identity and transcript storage only after confirming schema; never log SIP passwords or raw credentials.

## Security and rollout rules
- Never commit SIP username/password, PBX secrets, API keys, or private phone numbers.
- Store any required credentials only in the deployment secret manager / environment variables.
- Do not change the current security configuration.
- Do not change the live main menu or production branches during the POC.
- First run local / Colab model benchmarks, then a private SIP test call, then a small controlled pilot. Production cutover requires explicit approval.

## Exact user-side information needed later (do not send secrets in chat)
Ask the PBX provider for:
- Can the PBX route only a test extension / branch to an external SIP URI (IP:port or domain), or must the gateway register as a SIP client?
- Which SIP transports are supported: UDP, TCP or TLS?
- Which codecs are supported: G.711 A-law and/or mu-law?
- Can the PBX route a test extension to a new SIP destination without changing the main phone number or other branches?
- Does the provider use IP allowlisting or SIP username/password authentication?

Only share non-secret capability answers. SIP credentials, if needed, must be entered directly into the secure host's secret settings, never pasted into chat or committed to Git.

## Current next step
Choose a suitable always-on Linux host that allows inbound UDP and has a public IP. Before paying for anything, check whether the user already has an eligible machine / server or whether the PBX provider offers a test SIP destination. No live deployment is performed by this POC branch.
## Candidate free hosting: Oracle Cloud Always Free (not provisioned)
- Oracle documents an Always Free Ampere A1 allowance equivalent to 2 OCPUs and 12 GB RAM, plus up to 200 GB block storage and public networking resources in the home region.
- Capacity is not guaranteed; the console may report Out of host capacity. Oracle may reclaim an idle Always Free VM when CPU, network and (for A1) memory remain below its stated thresholds over a 7-day period.
- This is a candidate for a SIP gateway and lightweight agent orchestration, not a guarantee that all Hebrew ASR + LLM + TTS models will run with acceptable latency on the same VM.
- Do not upgrade to Pay As You Go or create paid resources without the user's explicit approval. Set budget / compartment safeguards before any paid experimentation.
- Before provisioning, confirm the account's home region has A1 capacity, a public IPv4 can be assigned, and SIP/RTP UDP ingress can be opened in both the VCN security rules and host firewall.