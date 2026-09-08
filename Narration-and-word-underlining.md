# Narration and word underlining

## Choose a voice and speed

Open **Reading & audio settings**. Local AI narration offers three original synthetic voices:

| Narrator | Description |
| --- | --- |
| Claire | Gentle American; default, with a soft tone and subtle whimsical lilt |
| Grace | Warm American |
| Helen | Refined American |

Use **Preview voice** to compare them. Close settings to reach the main pause/resume and stop controls. No person's reference recording is supplied or cloned.

Playback defaults to **1.3×**. Speed changes preserve pitch and reuse the recordings. Existing settings received the requested 1.3× change once; subsequent choices remain saved.

## Follow the words

The currently spoken word has an **underline in the same color as the text**. There is no word background fill and no text-color change. The active passage has its own broader indicator.

Local Wav2Vec2 alignment estimates each word's position in the actual recording. The player follows those saved timings using the audio clock, so the underline follows speed changes and pause/resume. Tiny gaps between connected words retain the preceding underline to avoid flicker; longer pauses clear it. Stop, replay, and lesson or voice changes clear stale underlining.

Word styling preserves the original text and does not announce every word to screen readers. It requires a browser supporting the CSS Custom Highlight API. Older browsers retain passage highlighting. Browser voices can underline words only when they emit word-boundary events.

Acoustic boundaries are estimates, especially for numbers, acronyms, and unusual pronunciations. Newly generated audio may start before its timing file is ready; the underline joins when the timings arrive. Timing preparation never blocks playback.

## Prepare audio for quick playback

The course includes 28 equation cards across 22 lessons. **Read equation** speaks the card's title and plain-language notation explanation using the selected voice, with word underlining. Equation explanations are included in manual lesson preparation and the background audio plan; unchanged main lesson recordings are reused. The main **Play lesson** control continues to read the teaching paragraphs.

Use the audio icon immediately left of the settings cogwheel to open **Audio preparation** at the top of Reading & audio settings. This section contains background progress and **Prepare lesson audio**. The lesson's playback status is shown beneath its numbered heading in the main reading area, including when the sidebar is compact.

The launcher automatically prepares Claire's course narration: currently **815 unique clips**, including all **451 lesson-reading segments** first, followed by static practice, feedback, recall prompts, lab instructions, explanations, default scenario results, and previews. It also saves word timings. Already saved recordings bypass the speech model's generation queue, and the player fetches the next segment ahead of time. The expanded course takes substantially longer to prepare than the original six lessons; the Audio preparation section in settings reports progress for the current content inventory.

For a particular lesson or another narrator, select **Prepare lesson audio**. It prepares reading, practice, and lab recordings and word timings and can be canceled. Selecting Play or changing lessons or voices cancels this manual preparation. Read-aloud controls are available for lab instructions, results, explanations, and spaced recall prompts. A lab query or scenario change also stops active result narration and clears its stale word highlight before the new result is shown.

Other voices, changed course text, and dynamic experiment results may require initial generation. Quick cached playback does not imply instant synthesis for new text. The expanded plan remains a preparation inventory: narrator service readiness and completion of all 815 clips are separate states, and the full course has not been acoustically reviewed.

## Local storage and processing

| Location | Contents |
| --- | --- |
| `.models/` | Downloaded Qwen and word-alignment models |
| `.audio/voices/` | Synthetic narrator reference WAVs |
| `.audio/course/` | Durable prepared course WAVs |
| `.audio/timings/` | Saved acoustic word timings |
| `.audio/cache/` | Other generated speech; approximately 1 GB temporary cache |
| `.service/` | Service logs and preparation progress |

These folders are ignored by Git. Durable course recordings survive temporary-cache cleanup. Voice and text changes use separate recording identities so old versions are not reused for changed content.

Qwen VoiceDesign creates the references during setup; the Qwen Base model generates narration on the GPU. Word alignment runs on the CPU. Normal local narration uses downloaded models offline and sends no text to a cloud speech service. Stop the services with `stop.bat` to unload them.

See [Troubleshooting](https://github.com/bobbyjayblack/llm-101/wiki/Troubleshooting) if audio or underlining is unavailable.
