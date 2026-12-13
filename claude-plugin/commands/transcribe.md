---
description: Transcribe a recording, meeting, interview, or podcast URL into text, speaker labels, or SRT subtitles with EmpirioLabs AI.
---

Transcribe the recording URL the user provides using EmpirioLabs AI `transcribe_audio` (Deepgram Nova 3, Whisper, or another requested transcription model).
Include speaker labels or SRT/WebVTT timestamps when requested. If `transcribe_audio` returns a `job_id`, poll `get_job` until done.
