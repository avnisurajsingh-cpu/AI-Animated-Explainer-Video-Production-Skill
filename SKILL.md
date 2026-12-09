---
name: animated-explainer-video-pipeline
description: Build, debug, and operate an end-to-end automated 2D cartoon explainer video production pipeline for the user's existing HINDI ANIMATED GYAAN YouTube project, using the supplied gorilla-cartoon reference video as the visual and storytelling target. Use when asked to implement research, scripting, assets, voice-over, animation, lip-sync, rendering, QA, or YouTube publishing.
---

# Animated Explainer Video Pipeline

## Mission

Work inside the user's EXISTING YouTube automation repository and implement a reliable, reusable 2D cartoon explainer production pipeline inspired by the supplied reference video. Do not create a new unrelated project and do not stop at a plan: inspect the repository, identify what already works, implement the highest-value missing pieces, run real tests, and report evidence.

The user's broader channel target is **2 YouTube Shorts + 2 long-form videos per day**. Support both:
- Shorts: vertical 9:16, target 1080x1920, 30 fps.
- Long-form: horizontal 16:9, target 1920x1080, normally 30 fps.
The reference itself is a vertical 9:16 video, 720x1280, 30 fps, about 56.13 seconds, H.264/AAC MP4.

## Critical working rules

1. **Inspect before changing.** Start by checking the current working directory, git status, project instructions, package scripts, README, env example, and existing pipeline. Do not assume prior status is still current.
2. The known project location from the user's workflow is `~/youtube-project/youtube-automation-agent-master`. If unavailable, locate the existing repository; do not silently create a replacement.
3. **Preserve existing working code.** Make minimal, reversible changes. Back up files before risky edits. Never overwrite `.env`, credentials, user artwork, or generated assets.
4. **One terminal command at a time** when guiding the user to run commands manually. Prefer executing commands yourself when the environment allows it. Give one exact copy-paste command, wait for output, then continue.
5. Never claim a feature works because code exists, a mock ran, or a dry-run passed. Distinguish: implemented, locally tested, API tested, mock-only, simulated, and production verified.
6. Never expose API keys. Do not print secrets from `.env`; inspect only variable names or masked values.
7. Do not incur paid API usage without explicit user approval. Check provider pricing/limits and existing credentials first.
8. If a provider/API is unavailable, implement a provider interface and a clearly labelled local fallback. Never disguise placeholder output as real generated content.
9. Do not make copyrighted characters or copy another creator's exact artwork. Use the user's own Bunty artwork where available and create original supplementary props.
10. **Bunty artwork lock:** preserve the supplied artwork exactly. Do not redesign, restyle, recolor, change proportions, facial expression, outlines, or details. Only perform requested background removal, layer separation, rigging, and animation preparation. Reassembled layers must match the original.
11. Ask a question only when blocked by an essential decision. Otherwise choose sensible defaults and keep working.
12. Maintain a concise progress report with approximate completion percentage, what is genuinely complete, what remains, and the next concrete action. Percentages are estimates, not test results.

## Reference-video target

Read `references/reference-video-analysis.md` and inspect `references/reference_video.mp4` plus `references/reference_contact_sheet.jpg` when available.

Visual target:
- Hand-drawn 2D cartoon gorilla character with thick dark outlines and expressive poses.
- Mostly clean white background with sparse, simple scene illustrations.
- Bright, limited palette; simple flat fills and minimal shading.
- Large readable headings and emphasized keywords/numbers.
- Reusable illustrated props: money, currency, phone, bank, penalty counter, shop, cart, rent sign, bananas, etc.
- Composition changes frequently to keep the frame lively; use character poses, props, text, and simple scene changes.
- Funny, explanatory storytelling with visual metaphors and quick punchlines.
- Character identity and line quality should remain consistent across shots.

Do not trace or copy the reference character. Treat it as style/format inspiration only. For this user's channel, use their approved original Bunty character artwork.

## End-to-end workflow

Execute in this order, reusing existing modules wherever possible:

### Phase 0 — Repository audit
- Identify runtime, package manager, entry points, modules, scripts, environment variables, storage paths, and current tests.
- Map existing capabilities to the checklist in `checklists/acceptance-checklist.md`.
- Run safe existing tests/build checks.
- Produce a concise audit table: working / partial / missing / unverified.
- Do not start broad refactoring.

### Phase 1 — Topic research and fact verification
- Research topics using available web/search providers only if configured and permitted.
- Score candidate topics for audience relevance, curiosity gap, visual potential, clarity, freshness, and source quality.
- Collect source URLs and factual claims in a research record.
- Verify every statistic, date, quote, and strong factual claim with reliable sources. If not verifiable, remove or qualify it.
- Avoid fabricated virality claims. Treat scores as editorial estimates, not predictions.
- Output one selected topic plus 3 alternatives and a short reason for selection.

### Phase 2 — Hindi script
- Write natural spoken Hindi/Hinglish appropriate for the channel.
- Structure: 0–5 second hook; setup; escalating examples; surprising insight/payoff; concise ending/CTA.
- Avoid robotic translation, filler, repetitive hooks, and unsupported claims.
- Shorts: generally 30–60 seconds unless user specifies otherwise.
- Long form: target 5–10 minutes unless user specifies otherwise.
- Add speaker direction, emotion, pause, emphasis, and pronunciation notes.
- Save script and source notes as project artifacts.

### Phase 3 — Scene plan and storyboard
- Split the narration into timed scenes and individual beats.
- Every beat must specify: narration text, start/end time, character, pose/expression, action, props, background, on-screen text, camera movement, sound cue, and transition.
- Keep on-screen text short and readable on mobile.
- Sync timings to actual generated voice audio, not estimated word counts alone.
- Use the JSON schema in `templates/scene-plan.schema.json` as the contract.

### Phase 4 — Character and asset system
- Inventory existing approved character assets before generating anything.
- Reuse approved Bunty artwork and existing project assets.
- Build reusable transparent PNG/SVG assets for props, backgrounds, and expressions only where needed.
- Keep a manifest with asset IDs, file paths, dimensions, transparency, license/source, and version.
- Generate separate poses/expressions only when consistent with the approved character design.
- Validate transparent edges, dimensions, and correct layer alignment.

### Phase 5 — Voice-over
- Prefer the project's already-configured voice provider. Inspect current code and environment first.
- Use one consistent narrator voice unless the script requires multiple characters.
- Generate clean Hindi/Hinglish narration with natural pacing, pauses, emphasis, and pronunciation.
- Save audio plus transcript and word/sentence timestamps when supported.
- Normalize audio and remove excessive silence without damaging expressive pauses.
- Do not use an unapproved paid provider or send private material to an external service without permission.

### Phase 6 — Animation and lip-sync
- Prefer the simplest maintainable engine compatible with the repository. Do not add Blender/OpenToonz/Live2D merely because they are listed as options.
- Consider a layered 2D/puppet system, SVG/PNG transforms, Remotion, or existing animation modules based on the actual stack.
- Support position, scale, rotation, opacity, easing, camera pan/zoom, object entrance/exit, pose changes, and transitions.
- Drive mouth shapes from audio timestamps/phoneme or viseme alignment where practical. If exact phoneme alignment is unavailable, use a clearly labelled approximation.
- Use keyframes and reusable motion presets; avoid random movements that distract.
- Preserve character proportions and original artwork.
- Build a short representative test scene before scaling to a full video.

### Phase 7 — Sound and editing
- Mix narration, background music, and sound effects on separate tracks.
- Keep narration intelligible; duck music under speech.
- Use licensed, public-domain, user-owned, or generated sound assets only.
- Add captions/subtitles and emphasize selected words/numbers.
- Ensure scene timing follows the narration.
- Avoid excessive sound effects and visual clutter.

### Phase 8 — Rendering
- Use the repository's existing render path first; use FFmpeg for final assembly/transcoding when suitable.
- Provide presets for 9:16 Shorts and 16:9 long-form.
- Use H.264 MP4, AAC audio, 30 fps by default.
- Render to a temporary path, validate the output with ffprobe, then move it to the final output folder.
- Check duration, dimensions, frame rate, audio stream, file size, and decode errors.
- Do not upscale and claim genuine higher detail; output resolution is not source quality.

### Phase 9 — Quality assurance
- Run automated checks for missing media, blank scenes, invalid durations, out-of-bounds objects, text overflow, missing audio, clipping, and render failure.
- Watch/listen to the rendered video when playback tools are available; otherwise extract representative frames and inspect audio/video metadata.
- Check Hindi spelling, subtitle timing, voice clarity, lip-sync, continuity, character consistency, and factual accuracy.
- Reject failed output and repair it before publishing.
- Maintain a quality report per video.

### Phase 10 — YouTube publishing and scheduling
- Inspect the project's current YouTube integration and OAuth setup.
- Do not upload publicly, schedule, or change channel settings without the user's explicit authorization.
- Implement metadata generation, thumbnail handling, upload status, retry-safe job tracking, and scheduling only within the existing supported architecture.
- Never publish mock or unreviewed output as a completed video.
- Keep a record of video ID, privacy status, scheduled time, and result when an upload is authorized.

## Definition of done

A pipeline is not complete merely because it creates a script or placeholder MP4. At minimum, a real end-to-end test must:
1. Take a topic and generate a sourced script.
2. Produce a scene plan.
3. Use actual character/prop assets.
4. Generate real narration through a configured provider or approved local TTS.
5. Produce animated frames/scenes with visible motion.
6. Synchronize narration and visuals.
7. Render a valid MP4 with video and audio.
8. Pass automated and human visual/audio QA.
9. Save all artifacts and a truthful test report.

YouTube upload is a separate milestone and requires user authorization.

## How to operate

At the start of a task:
- Read `references/reference-video-analysis.md`.
- Read the project `README` and any `AGENTS.md`, `CLAUDE.md`, or local instructions.
- Audit the current repository and report actual findings.
- Then implement the next highest-priority missing stage, test it, and continue.

When asked to "make videos like the reference", do not merely explain the workflow. Work in the repository and implement the missing capability.

At the end of each work session, report:
- What changed (exact files/modules).
- What was tested (exact command and outcome).
- What is working versus mocked/unverified.
- Estimated overall pipeline completion and remaining work.
- One next action.
