# How Clipy Local Picks Moments

Clipy Local selects useful moments using local interaction evidence and optional AI-generated spoken cues.

## Local interaction evidence
- Click clusters: clicks within 1,500 ms and 28 pixels are grouped.
- Pointer rests: hover dwell is detected after 900 ms.
- Standalone hovers: detected after 2,000 ms.
- Hold-Control highlights: a flare is created after a 120 ms grace period.
- Pen strokes: annotation strokes are treated as pointing gestures.

## Spoken cues
When a transcript and model provider are available, Clipy uses transcript and cursor context to identify demonstratives, problems, demonstrations, questions, and corrections. The model does not see video frames.

## Moment sources
Sources include spoken, fused, flare, draw, click, and hover. The plan supports up to 96 moments.

## Privacy
Rules-only planning is offline and deterministic. Spoken-cue planning uses the configured model provider when a transcript is available.
