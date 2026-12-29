---
name: "deepgram-voiceover"
description: "Generate the voiceover for an AI WITH SOUMYA video with Deepgram text-to-speech (male UK, US or Indian accent), one clip per script line with measured timings."
---

# deepgram-voiceover

Use at the voiceover stage of a video (after the script is approved at G2) when Soumya wants a Deepgram voice, or asks for a UK, US or Indian accent male voice. Based on the official Deepgram skills at https://github.com/deepgram/skills (text-to-speech skill and api/references/speak.md). Clone it read-only at use time; it has no licence file, so do not copy its files into the project.

## Before anything else
1. The key is `DEEPGRAM_API_KEY`, read from the environment only. Never ask for it in chat, never print it, never write it into code or files. If it is empty, tell Soumya the cloud environment variable only reaches sessions started after he added it.
2. Check the network: `curl -sS -m 15 -o /dev/null -w "%{http_code}" https://api.deepgram.com/v1/projects`. A proxy 403 (curl error 56) means api.deepgram.com and developers.deepgram.com need adding under Allowed domains in the cloud environment. Do not mock results when blocked.
3. Script text is sent to Deepgram. That is fine for public video scripts. Say so once.

## Choosing the voice (never from memory)
- Flux TTS is Deepgram's recommended family for new English builds. Voices are `flux-{voice}-en` on `POST /v2/speak`, in American, British, Irish, Australian, Indian, Singaporean and Filipino accents. Aura-2 voices are `aura-2-{voice}-{lang}` on `POST /v1/speak`. The voices do not overlap, and an Aura name on /v2 is rejected.
- Voice names and their accent and gender come from the live catalog (https://developers.deepgram.com/docs/flux-tts/voices and https://developers.deepgram.com/docs/tts-models). Fetch it, then list real male UK, US and Indian-accent options. Never guess a voice name.
- Audition first: generate a 10 second sample of each shortlisted voice with `tts_deepgram.py --sample` and let Soumya pick. Saying so before spending is part of the credit note below.

## Generate
Use `/mnt/project-files/templates/remotion-longform/tts_deepgram.py` (a drop-in for tts.py: one request per script line, so cue timings are measured from the real audio, then the same silence trimming and pauses, writing public/voice.wav and cues.json). Copy cues.json into src/ for the Remotion render. Options go on the query string, the JSON body carries only `text`. API keys use `Authorization: Token`, never `Bearer`. Defaults used: `encoding=linear16&container=wav&sample_rate=24000`. Speed is 0.5 to 1.5 in 0.05 steps on Flux; pronunciation control is incompatible with speed other than 1.0. Check the HTTP status before parsing, because errors are JSON and success is binary audio.

## Cost and fallback
Deepgram bills per 1,000 characters of input text. Do not quote prices. Print the characters sent (the script does) and tell Soumya to check the usage in the Deepgram console. The offline Kokoro voice (am_michael, tts.py) is the free fallback, and VidIQ Eric remains the channel default unless Soumya picks Deepgram.

## Be honest about
The script was written without live API access and is untested until the first successful run. Say what was tested and what was not, and report any voice you could not confirm.