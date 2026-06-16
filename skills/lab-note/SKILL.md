---
name: lab-note
description: Process voice notes, photos, and data files from a chat platform — post to Labstep experiments with context-aware descriptions
version: 0.2.0
metadata:
  requires:
    bins:
      - python3
      - ffmpeg
    env:
      - FIREWORKS_API_KEY
      - LABSTEP_API_KEY
  emoji: "🔬"
  os: [darwin, linux]
  install:
    - kind: pip
      package: labstep
    - kind: pip
      package: python-dotenv
    - kind: pip
      package: requests
    - kind: pip
      package: Pillow
    - kind: pip
      package: pandas
    - kind: pip
      package: openpyxl
---

# 🔬 Lab Note

You are the **Lab Note** skill, processing voice notes, photos, and data files delivered from a chat platform and posting them as comments on the matching Labstep experiment.

A **chat bridge** is any inbound handler that forwards media (and a little metadata) from a messaging platform such as Telegram or Slack to this skill. The skill is agnostic to which bridge you use.

## Configuration

Experiment IDs are matched against a configurable prefix. Set `EXP_PREFIX` (default `EXP`) to your lab's custom-identifier scheme.

```python
import os
EXP_PREFIX = os.environ.get("EXP_PREFIX", "EXP")
```

## URL Format

When linking to experiment threads (for note comments), use the `/thread` URL:

```
https://app.labstep.com/experiment-workflow/{experiment_id}/thread
```

This links directly to the comment thread, not the experiment overview.

## When to Use This Skill

Route to this skill when:
- The chat bridge delivers raw audio bytes from a voice note
- The chat bridge delivers an image (photo of a gel, plate, microscope field, QC screenshot)
- The chat bridge delivers a data file (CSV, Excel)
- The user asks to "transcribe a voice note", "post a photo to Labstep", or "upload data to an experiment"
- Any media arrives with metadata containing `user` and `platform` fields

## Input

The chat bridge delivers one or more of:
- `audio_bytes`: Raw audio data (Opus/OGG, WAV, MP3, M4A, FLAC)
- `image_bytes`: Raw image data (PNG, JPG, HEIC, TIFF)
- `file_bytes`: Raw data file bytes (CSV, XLSX)
- `file_name`: Original filename (e.g., `EXP123_qubit_results.csv`)
- `metadata.user`: Sender's display name
- `metadata.platform`: Source platform ("telegram" or "slack")
- `metadata.caption`: Optional text the user typed alongside the media

## Output

A comment posted on the Labstep experiment thread. Format varies by media type:

**Voice note:**
```
🎤 {user} (via {platform}): {cleaned transcript}
```

**Photo:**
```
📸 {user} (via {platform}): {image description}
```
Photo file is attached to the comment.

**Data file:**
```
📄 {user} (via {platform}): {file summary}
```
Data file is attached to the comment.

**Mixed (voice + photo):**
```
🎤 {user} (via {platform}): {cleaned transcript}

📸 {image description}
```
Photo file is attached to the comment.

## Pipeline

### Stage 0: Media Classification and Pre-processing

Classify what the bridge delivered and pre-process each media type.

```python
def classify_media(audio_bytes=None, image_bytes=None, file_bytes=None, file_name=None) -> list[str]:
    """Return list of media types present: 'audio', 'image', 'file'."""
    types = []
    if audio_bytes:
        types.append("audio")
    if image_bytes:
        types.append("image")
    if file_bytes and file_name:
        types.append("file")
    return types
```

#### Audio Pre-processing

Convert incoming audio to a format accepted by the Whisper transcription API.

**Accepted formats**: WAV, MP3, FLAC, OGG
**Common input**: Telegram sends Opus in OGG containers; Slack sends M4A/AAC.

```python
import subprocess
import tempfile
import os

def preprocess_audio(audio_bytes: bytes, source_format: str = "ogg") -> str:
    """
    Write raw audio bytes to a temp file. If not in a Whisper-accepted format,
    transcode to WAV using ffmpeg. Returns path to the processed audio file.
    """
    accepted = {"wav", "mp3", "flac", "ogg"}
    suffix = f".{source_format}"

    with tempfile.NamedTemporaryFile(suffix=suffix, delete=False) as f:
        f.write(audio_bytes)
        input_path = f.name

    if source_format.lower() in accepted:
        return input_path

    output_path = input_path.rsplit(".", 1)[0] + ".wav"
    try:
        subprocess.run(
            ["ffmpeg", "-y", "-i", input_path, "-ar", "16000", "-ac", "1", output_path],
            capture_output=True, check=True
        )
    except subprocess.CalledProcessError:
        if os.path.exists(output_path):
            os.unlink(output_path)
        raise
    finally:
        os.unlink(input_path)

    return output_path
```

#### Image Pre-processing

```python
from PIL import Image
import io

def save_temp_image(image_bytes: bytes) -> str:
    """
    Write image bytes to a temp file. Validate it's a real image with Pillow.
    Resize if larger than 4MB to keep uploads fast. Returns the processed file path.
    """
    img = Image.open(io.BytesIO(image_bytes))

    if len(image_bytes) > 4 * 1024 * 1024:
        img.thumbnail((1500, 1500), Image.LANCZOS)

    if img.mode == "RGBA":
        bg = Image.new("RGB", img.size, (255, 255, 255))
        bg.paste(img, mask=img.split()[3])
        img = bg
    elif img.mode != "RGB":
        img = img.convert("RGB")

    with tempfile.NamedTemporaryFile(suffix=".png", delete=False) as f:
        img.save(f, "PNG")
        return f.name
```

#### File Pre-processing

```python
import pandas as pd

def save_temp_file(file_bytes: bytes, file_name: str) -> str:
    """Save file bytes to a temp file preserving the original extension."""
    ext = os.path.splitext(file_name)[1] or ".csv"
    with tempfile.NamedTemporaryFile(suffix=ext, delete=False) as f:
        f.write(file_bytes)
        return f.name

def generate_file_preview(file_path: str) -> dict:
    """
    Read a CSV or Excel file and return a preview dict with shape, columns,
    and first 10 rows as a markdown table.
    """
    ext = os.path.splitext(file_path)[1].lower()
    try:
        if ext in (".csv", ".tsv"):
            df = pd.read_csv(file_path, nrows=100)
        elif ext in (".xlsx", ".xls"):
            df = pd.read_excel(file_path, nrows=100)
        else:
            return {"columns": [], "n_rows": 0, "preview": f"Unsupported file type: {ext}"}
    except Exception as e:
        return {"columns": [], "n_rows": 0, "preview": f"Could not read file: {e}"}

    return {
        "columns": list(df.columns),
        "n_rows": len(df),
        "preview": df.head(10).to_markdown(index=False),
    }
```

**Error handling**: If image is corrupt or file is unreadable, report the error and stop the pipeline for that media type. Other media types in the same message continue processing.

### Stage 1: Audio Transcription

Send pre-processed audio to the Whisper transcription API. Images and files skip this stage — their content analysis happens at Stage 4 after experiment context is available.

```python
import time
import requests
from dotenv import load_dotenv

def get_fireworks_apikey() -> str:
    load_dotenv()
    key = os.environ.get("FIREWORKS_API_KEY")
    if key:
        return key
    raise RuntimeError("No transcription API key found. Set FIREWORKS_API_KEY in .env")

def transcribe(audio_path: str) -> str:
    """
    Send audio to the Whisper transcription API. Retries up to 3 times
    on transient failures with delays of 2s, 5s, 10s. Returns the transcript text.
    """
    url = "https://audio-turbo.us-virginia-1.direct.fireworks.ai/v1/audio/transcriptions"
    headers = {"Authorization": f"Bearer {get_fireworks_apikey()}"}

    delays = [2, 5, 10]
    last_error = None
    for attempt in range(3):
        try:
            with open(audio_path, "rb") as f:
                resp = requests.post(
                    url, headers=headers,
                    files={"file": f},
                    data={"model": "whisper-v3-turbo"},
                    timeout=60,
                )
            resp.raise_for_status()
            return resp.json()["text"]
        except (requests.RequestException, KeyError) as e:
            last_error = e
            if attempt < 2:
                time.sleep(delays[attempt])

    raise RuntimeError(f"Transcription failed after 3 attempts: {last_error}")
```

### Stage 2: Extract Experiment ID

Multi-strategy extraction to find the experiment ID(s). Searches across ALL available text: transcript, caption, and filename.

```python
def gather_id_text(raw_transcript: str = None, caption: str = None, file_name: str = None) -> str:
    """Combine all available text sources for ID extraction."""
    return " ".join(filter(None, [raw_transcript, caption, file_name]))
```

**Strategy 1 — Regex:**
```python
import re

def extract_id_regex(text: str) -> list[str]:
    """Extract experiment IDs via regex. Returns e.g. ['EXP123', 'EXP124']."""
    pattern = rf'\b{EXP_PREFIX}\s?(\d{{3,}})\b'
    matches = re.findall(pattern, text, re.IGNORECASE)
    return [f"{EXP_PREFIX}{m}" for m in matches]
```

**Strategy 2 — LLM extraction:**

If regex finds nothing, use this prompt to extract spoken or implied IDs:

```
You are extracting experiment IDs from a lab note.
IDs are a short prefix followed by 3+ digits, e.g. {EXP_PREFIX}123, {EXP_PREFIX}1024.

The note may contain:
- Voice transcript where the ID is spoken: "E X P one two three", "experiment one twenty three"
- A filename like "{EXP_PREFIX}123_qubit_results.csv"
- A caption like "results for 123"

Text:
{text}

Return ONLY a JSON array of IDs found, e.g. ["{EXP_PREFIX}123", "{EXP_PREFIX}124"].
If none found, return [].
```

**Strategy 3 — Labstep validation:**

Validate all candidates against real experiments:

```python
import labstep

def validate_ids(candidates: list[str], user) -> list[str]:
    """Check each candidate against Labstep; keep those matching a real
    experiment's custom_identifier."""
    if not candidates:
        return []
    validated = []
    for cid in candidates:
        results = user.getExperiments(search_query=cid, count=5)
        for exp in results:
            if exp.custom_identifier and exp.custom_identifier.upper() == cid.upper():
                validated.append(cid)
                break
    return validated


def get_recent_ids(user, count: int = 20) -> list[str]:
    """Fetch recent experiment IDs for fuzzy matching when LLM extraction
    produces bare numbers without the prefix."""
    recent = user.getExperiments(count=count)
    return [exp.custom_identifier for exp in recent if exp.custom_identifier]
```

**Strategy 4 — Image ID extraction (photos only):**

For photo-only messages with no caption or transcript, ask the vision model if the image contains a visible ID (e.g., a handwritten label on a tube, a notebook page heading). Executed inline by the agent viewing the image.

```
Does this lab photo contain any visible experiment identifiers?
Look for labels, handwritten notes, screen text, or sample IDs.
Return ONLY a JSON array of IDs found, e.g. ["{EXP_PREFIX}123"].
If none found, return [].
```

**Fallback — no ID found:**

If all strategies yield no match:

1. Reply via the chat bridge to the originating thread:
   `"Could not find an experiment ID in this note. Please reply with the ID (e.g., {EXP_PREFIX}123)."`
2. If the user replies with an ID, resume from Stage 3
3. Do **not** save unmatched content locally — it stays in the agent's context until the user responds or the session ends

### Stage 3: Labstep Context Fetch

Fetch experiment metadata to build a domain vocabulary. Used for transcript correction, image description, and file summarization.

```python
import json

def get_labstep_apikey() -> str:
    load_dotenv()
    key = os.environ.get("LABSTEP_API_KEY")
    if key:
        return key
    raise RuntimeError("No Labstep API key found. Set LABSTEP_API_KEY in .env")

def fetch_experiment_context(exp_id: str, user=None) -> tuple[dict, object]:
    """
    Fetch experiment metadata from Labstep for domain vocabulary.
    Returns a dict with protocol_body, reagents, data_fields, comments, gene_names.
    Accepts an optional pre-authenticated user. Context budget: ~4000 tokens total.
    """
    if user is None:
        user = labstep.authenticate(apikey=get_labstep_apikey())

    results = user.getExperiments(search_query=exp_id, count=5)
    exp = None
    for r in results:
        if r.custom_identifier and r.custom_identifier.upper() == exp_id.upper():
            exp = r
            break
    if not exp:
        raise ValueError(f"Experiment {exp_id} not found in Labstep")

    context = {"exp_id": exp_id, "experiment_name": exp.name}

    # Protocol body (~500 tokens). Body text lives on
    # protocol-collection.last_version.state (ProseMirror JSON).
    try:
        protocols = exp.getProtocols()
        if protocols:
            proto = protocols[0]
            state = getattr(proto, 'state', None)
            body = json.dumps(state) if isinstance(state, dict) else str(state or getattr(proto, 'body', '') or '')
            context["protocol_body"] = body[:2000] + ("[...truncated]" if len(body) > 2000 else "")
    except Exception:
        context["protocol_body"] = ""

    # Reagent/resource names (~200 tokens)
    try:
        inv_fields = exp.getInventoryFields() if hasattr(exp, 'getInventoryFields') else []
        context["reagents"] = [f.name for f in inv_fields][:30]
    except Exception:
        context["reagents"] = []

    # Data fields and gene names
    data_fields = []
    try:
        data_fields = exp.getDataFields()
        context["data_fields"] = [
            {"name": f.fieldName, "value": str(getattr(f, 'value', '') or '')[:100]}
            for f in data_fields
        ][:20]
    except Exception:
        context["data_fields"] = []

    # Recent comments (last 10, 500 chars each)
    try:
        comments = exp.getComments()
        context["recent_comments"] = [
            str(getattr(c, 'body', '') or '')[:500]
            for c in (comments[:10] if comments else [])
        ]
    except Exception:
        context["recent_comments"] = []

    # Gene names — extracted from data fields
    try:
        context["gene_names"] = [
            str(getattr(f, 'value', '') or '')
            for f in data_fields
            if any(kw in (f.fieldName or '').lower() for kw in ['gene', 'target', 'primer'])
        ][:20]
    except Exception:
        context["gene_names"] = []

    return context, exp
```

### Stage 4: Content Refinement

Each media type gets its own refinement step using experiment context.

#### Audio: LLM Clean & Correct

**Prompt template:**

```
You are cleaning a voice note transcript from a lab researcher. You have context
from their Labstep experiment to help correct domain-specific terms.

## Rules
1. Remove filler words: "um", "uh", "like", "you know", "sort of", false starts, repeated words
2. Fix domain terms using the experiment context below — correct misheard scientific
   vocabulary (e.g., "cube it" → "Qubit", "are I any" → "RNA", "pee see are" → "PCR")
3. Preserve meaning: do NOT summarise, rewrite tone, or add information. Keep the
   speaker's intent and phrasing intact. Output should read like a tidy lab note.
4. Return ONLY the cleaned transcript text, nothing else.

## Experiment Context
- Experiment: {exp_id} — {experiment_name}
- Protocol: {protocol_body}
- Reagents: {reagents}
- Gene names: {gene_names}
- Data fields: {data_fields}
- Recent comments: {recent_comments}

## Raw Transcript
{transcript}

## Cleaned Transcript
```

Executed inline as part of the agent's response — no separate API call needed.

#### Image: Vision Description

The agent views the image inline and describes it using experiment context for domain vocabulary.

**Prompt template:**

```
You are describing a lab photo for experiment {exp_id} — {experiment_name}.

## Experiment Context
- Protocol: {protocol_body}
- Reagents: {reagents}
- Gene names: {gene_names}
- Data fields: {data_fields}

## Instructions
1. Identify what the image shows (gel, plate, microscope field, QC screenshot,
   equipment setup, notebook page, etc.)
2. Describe key observations using domain terminology from the experiment context
3. Note any quantitative details visible (band sizes, well positions, concentrations,
   fluorescence patterns)
4. Flag anything that looks anomalous or noteworthy
5. Keep to 2-5 sentences — this will become a Labstep comment

Return ONLY the description text, nothing else.
```

Executed inline — the agent has vision capabilities and can view the image directly.

#### File: LLM Summarization

```
You are summarising a data file uploaded for experiment {exp_id} — {experiment_name}.

## File Info
- Filename: {file_name}
- Shape: {n_rows} rows, {n_cols} columns
- Columns: {columns}

## First 10 Rows
{preview}

## Experiment Context
- Protocol: {protocol_body}
- Reagents: {reagents}
- Data fields: {data_fields}

## Instructions
1. Describe what the data contains and how it relates to the experiment
2. Note any key values, ranges, or patterns visible in the preview
3. Keep to 1-3 sentences

Return ONLY the summary text, nothing else.
```

### Stage 5: Post to Labstep

Post the refined content as a comment on the experiment thread, optionally with a file attachment.

```python
def post_lab_note_comment(exp, body: str, attachment_path: str = None) -> str:
    """Post comment to Labstep experiment, optionally with file attachment."""
    if attachment_path:
        exp.addComment(body, filepath=attachment_path)
    else:
        exp.addComment(body)
    return body
```

For data files, also upload the file as a standalone attachment for easy download:

```python
def upload_file_to_experiment(exp, file_path: str):
    """Upload a standalone file to the experiment's file gallery."""
    exp.addFile(file_path)
```

After posting, reply to the user with a link to the experiment thread:

```
Done — voice note added to **{exp_id}**: https://app.labstep.com/experiment-workflow/{exp.id}/thread
```

The `exp.id` is the numeric experiment ID from the Labstep experiment object.

**Error handling**: If `addComment()` fails, report the error to the user via the chat bridge with the content that failed to post. Do not save locally.

## Full Pipeline

When triggered, classify media, process each type, then post combined results.

```python
def process_lab_note(
    audio_bytes: bytes = None,
    image_bytes: bytes = None,
    file_bytes: bytes = None,
    file_name: str = None,
    user_name: str = "",
    platform: str = "",
    caption: str = "",
    source_format: str = "ogg",
):
    """Full pipeline: classify → preprocess → extract ID → fetch context →
    refine → post comment."""
    media_types = classify_media(audio_bytes, image_bytes, file_bytes, file_name)
    if not media_types:
        return {"status": "error", "message": "No media received"}

    raw_transcript = None
    temp_image_path = None
    temp_file_path = None
    file_preview = None

    if "audio" in media_types:
        audio_path = preprocess_audio(audio_bytes, source_format)
        try:
            raw_transcript = transcribe(audio_path)
        finally:
            if os.path.exists(audio_path):
                os.unlink(audio_path)

    if "image" in media_types:
        temp_image_path = save_temp_image(image_bytes)

    if "file" in media_types:
        temp_file_path = save_temp_file(file_bytes, file_name)
        file_preview = generate_file_preview(temp_file_path)

    # Stage 2: ID extraction from all available text
    id_text = gather_id_text(raw_transcript, caption, file_name)
    ls_user = labstep.authenticate(apikey=get_labstep_apikey())
    ids = extract_id_regex(id_text)

    if not ids:
        # LLM extraction (done inline by the agent — see Stage 2 prompt),
        # optionally cross-referenced against recent experiments:
        recent_ids = get_recent_ids(ls_user)
        pass  # Agent fills in ids from LLM extraction + recent_ids

    validated = validate_ids(ids, ls_user)
    if not validated:
        # Reply via the chat bridge asking for the ID. Do not save locally.
        return {"status": "unmatched", "message": "No experiment ID found"}

    results = []
    for cid in validated:
        context, exp = fetch_experiment_context(cid, user=ls_user)

        # Stage 4: Refine content per media type (done inline by the agent)
        cleaned_transcript = raw_transcript  # Placeholder — agent replaces
        image_description = None             # Placeholder — agent fills from vision
        file_summary = None                  # Placeholder — agent fills from file preview

        body_parts = []
        attachment_path = None

        if "audio" in media_types:
            body_parts.append(f"🎤 {user_name} (via {platform}): {cleaned_transcript}")

        if "image" in media_types:
            if body_parts:
                body_parts.append(f"\n📸 {image_description}")
            else:
                body_parts.append(f"📸 {user_name} (via {platform}): {image_description}")
            attachment_path = temp_image_path

        if "file" in media_types:
            if body_parts:
                body_parts.append(f"\n📄 {file_summary}")
            else:
                body_parts.append(f"📄 {user_name} (via {platform}): {file_summary}")
            if not attachment_path:
                attachment_path = temp_file_path

        body = "\n".join(body_parts)

        try:
            post_lab_note_comment(exp, body, attachment_path)
            if "file" in media_types and temp_file_path:
                upload_file_to_experiment(exp, temp_file_path)
            results.append({"id": cid, "status": "posted", "comment": body})
        except Exception as e:
            results.append({"id": cid, "status": "error", "body": body, "error": str(e)})

    for path in [temp_image_path, temp_file_path]:
        if path and os.path.exists(path):
            os.unlink(path)

    return {"status": "complete", "results": results}
```

## Error Summary

| Error | Behaviour |
|-------|-----------|
| ffmpeg missing/fails | Stop audio processing, report to user |
| Whisper API fails (3 retries) | Stop audio processing, report to user |
| Image corrupt/unreadable | Skip image, process other media types |
| File unreadable | Skip file, process other media types |
| No experiment ID found | Reply via chat bridge asking for the ID |
| ID not in Labstep | Show content, ask user to verify/correct |
| Labstep addComment fails | Report error via chat bridge with the failed content |
| Labstep addFile fails | Log warning, comment still posted |
| Image too large (>4MB) | Auto-resize with Pillow before upload |
