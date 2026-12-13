---
name: recording-transcription
description: Transcribe recordings, meetings, interviews, lectures, and podcasts into clean text, speaker labels, and SRT or WebVTT subtitles using open-weight Whisper and transcription models through EmpirioLabs AI.
---

# Recording Transcription

Use the EmpirioLabs AI `transcribe_audio` tool to turn recordings, meetings, lectures, and podcasts into accurate text transcripts, speaker-labeled dialogues, or timed SRT and WebVTT subtitles.

## Workflow

1. Confirm the recording URL or input provided by the user.
2. Call `list_models` if the user asks to compare transcription models or pricing.
3. Call `transcribe_audio` and wait for completion (if a `job_id` is returned, poll `get_job` instead of starting a duplicate job).
4. Present the transcript or subtitle file cleanly, and add a summary or action items if the user asked for them.
