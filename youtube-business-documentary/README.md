# US Business & Economics Documentary Channel

## Channel position
US-focused business and economics documentaries built around one question: **where does the money actually go?**

Tone: intelligent, investigative, calm, visual, and accessible. Avoid hype, fake certainty, and finance-bro language.

## Core content pillars
1. Everyday businesses people misunderstand
2. Hidden economics behind familiar products/services
3. Industries with unusual incentives or market structures
4. Corporate strategy, pricing, consolidation, and competition
5. Consumer money flows and who captures the margin

## Production standard
- 8–12 minute videos initially
- US English narration
- Evidence-first research with source URLs retained in the research pack
- Every material statistic must have a traceable source
- Separate verified facts from inference
- Include counterpoints and conflicting evidence
- Human approval before publishing

## Automation architecture
### 01 — Research Agent
Webhook → normalize topic → Tavily web research → evidence-focused research prompt → OpenAI research analyst → structured research pack → webhook response.

### 02 — Production
Webhook → research pack → OpenAI documentary scriptwriter → script extraction → ElevenLabs voiceover → binary MP3 response.

The current voice configuration is designed for the selected **David — Deep Audiobook & Documentary** voice: Eleven Multilingual v2, stability 0.50, similarity boost 0.77, style 0.00, speaker boost on, MP3 44.1 kHz / 128 kbps.

## Required n8n environment variables
- `TAVILY_API_KEY`
- `OPENAI_API_KEY`
- `OPENAI_RESEARCH_MODEL` (optional; default in template: `gpt-5-mini`)
- `OPENAI_SCRIPT_MODEL` (optional; default in template: `gpt-5-mini`)
- `ELEVENLABS_API_KEY`
- `ELEVENLABS_VOICE_ID`
- `ELEVENLABS_MODEL_ID` (optional; default: `eleven_multilingual_v2`)
- `ELEVENLABS_OUTPUT_FORMAT` (optional; default: `mp3_44100_128`)

## Import order
1. Import `01-research-agent.json` into n8n and add the API environment variables.
2. Test with a single topic and inspect the returned research pack before writing a script.
3. Import `02-script-to-voiceover.json`.
4. Send the approved research pack to the production webhook.
5. Listen to the generated narration before moving into the visual/video stage.

## Next build
Add the visual asset planner, stock/search asset retrieval, scene timeline JSON, subtitle generation, final render, QA gate, and YouTube metadata/publishing stage. Keep the publish step human-approved.
