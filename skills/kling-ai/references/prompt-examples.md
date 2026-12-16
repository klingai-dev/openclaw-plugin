# Kling AI prompt and usage examples

## Prompt ideas

- Use Kling 4.5 Preview to create a cinematic explainer on the ancient Egyptian pyramids with narration, music, and SFX.
- Use Kling 4.5 Preview to turn my uploaded outfit photo into a natural, realistic UGC video in a modern home.
- Use Kling 4.0 Omni-Ref with my reference video to recreate the viral Chinese Celestial Palace aesthetic and keep its BGM.
- Use Kling 4.0 Omni-Ref with Girl A and Girl B from my Kling Elements to create a cohesive Japanese story music video.
- Use Kling Image 4.0 to create 3 cinematic concept stills for a claymation explainer on Odysseus's journey.
- Use Kling AI to browse the motion library and preview saved motions; after I select one, apply it to my subject image with an available motion-control model to generate a video.
- Use Kling AI to save the front and side views of my character as my first reusable Element, named “Xiaobai”, to help keep the character consistent in later creations.

Kling 4.5 Preview availability, resolution, and duration limits are strictly governed by live `who_am_i` (active members default to `1080p` + `30s`; non-members can use it within their live `who_am_i` limits, defaulting to `480p` + `10s`; do not pre-block non-members locally). Only when live `who_am_i` omits `kling-video-v4_5_preview`, or when a requested member-only specification or capability (`1080p`, `>10s`, `imageCount > 1`, `draft_to_final_video`, or a server `AUTH.MembershipNeed` rejection) is unavailable to the current account, do not silently swap models or specifications—present two options before submitting: (1) subscribe or upgrade membership at `https://kling.ai/app/membership/membership-plan?r=26`, or (2) confirm continuing within the account's live `who_am_i` limits (such as `480p` / `≤10s` on `kling-video-v4_5_preview`) or downgrading to an available live model such as Kling 4.0 (`kling-video-v4_0`, up to 30s/1080p) or Kling 4.0 Flash (`kling-video-v4_0_flash`, up to 20s/720p).

## Natural-language requests

Text-to-video:

> Create a five-second, 16:9 cinematic video with Kling AI: a vintage motorcycle stops outside a convenience store on a rainy night as the camera slowly pushes in.

Image-to-video:

> Use my attached image for a five-second image-to-video shot. Keep the person's identity, face, and clothing unchanged. Orbit slowly from the left to the front at 720p.

Multi-shot video:

> Create a multi-shot product film: establish the scene wide, move closer to show the product from the side, and end on the brand detail. Use currently supported duration and shot parameters.

Text-to-image:

> Create a 16:9 poster visual with Kling AI: a transparent glass teapot in a minimal white studio with soft side lighting and title space on the right.

Status query:

> Check this Kling AI task once. Do not poll and do not submit another task.

## Prompt structure

Prefer concrete directions in this order:

1. Subject and environment
2. Action or change
3. Camera and shot structure
4. Lighting and visual style
5. Identity or continuity constraints
6. Exclusions only when they prevent a likely failure

Avoid repetitive negative lists. For image-to-video, state what must remain stable and what may move.

## User-facing submission

Before submission, follow the [shared approval rules](tool-workflows.md). After submission, keep the response concise:

```text
Result links may be temporary signed URLs.
If a link expires, query the same task ID again or view the generation in your authorized Kling AI account.
```
