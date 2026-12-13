---
description: Transcribe audio, meetings, or podcasts with speech to text, speaker diarization, and SRT subtitles using EmpirioLabs AI.
---

Transcribe the audio recording URL the user provides using EmpirioLabs AI `transcribe_audio` (open-weight Whisper or another requested transcription model).
Include speaker diarization labels or SRT/WebVTT timestamps when requested. If `transcribe_audio` returns a `job_id`, poll `get_job` until done.
