---
name: add-project
description: Add a new project to data.yml from zandbox/submitted-data.csv. Downloads thumbnail, video, and images to appropriate locations; converts bibtex to HTML; generates a paper snapshot from the PDF first page; inserts the new entry at the top of the projects list. Usage: /add-project <ProjectName>
---

# Add New Project

The project name is in `args`. It must match the `Name` column in `zandbox/submitted-data.csv` exactly. Work from the repo root `/Users/prof.biu/dev/ucla-hci.github.io`.

## Step 0 — Install gdown if missing

```bash
pip3 show gdown &>/dev/null || pip3 install --break-system-packages -q gdown
```

## Step 1 — Parse the CSV entry

Run this Python snippet to locate the row and print all its fields:

```python
import csv, json, sys

name = "<arg>"  # exact value from args
with open('zandbox/submitted-data.csv') as f:
    rows = {r['Name']: r for r in csv.DictReader(f)}

if name not in rows:
    print(f"Not found. Available names:\n" + "\n".join(rows))
    sys.exit(1)

print(json.dumps(rows[name], indent=2))
```

Review the output with the user before proceeding.

## Step 2 — Derive slugs and filenames

From the row data, compute:

- **`name_slug`**: lowercase Name, strip/replace non-alphanumeric with underscores  
  e.g. `OverrelianceBehaviors` → `overreliancebehaviors`
- **`pub_slug`**: lowercase Publication, remove spaces  
  e.g. `CHI 2026` → `chi2026`, `EACL 2026` → `eacl2026`
- **`img_filename`**: `t_<name_slug>.<ext>` — ext from the Drive file's MIME or URL; default to `jpg`
- **`thumbnail_filename`**: `<pub_slug>_<name_slug>_thumbnail.jpg`

Extract Google Drive file IDs with this helper:

```python
import re

def gdrive_id(url):
    # handles open?id=, /file/d/<id>/, and /folders/<id>/
    m = re.search(r'(?:id=|/d/|/folders/)([a-zA-Z0-9_-]{20,})', url)
    return m.group(1) if m else None
```

## Step 3 — Download thumbnail image → assets/

```bash
gdown "https://drive.google.com/uc?id=<THUMBNAIL_ID>" \
  -O "assets/<img_filename>"```

If gdown fails with an auth error, fall back to:
```bash
curl -L "https://drive.google.com/uc?export=download&id=<THUMBNAIL_ID>" \
  -o "assets/<img_filename>"
```

## Step 4 — Download paper PDF and generate first-page snapshot

Download PDF to the scratchpad:
```bash
SCRATCH="/private/tmp/claude-502/-Users-prof-biu-dev-ucla-hci-github-io/4aaee75b-aadb-4741-8d52-5c00fefebf94/scratchpad"
gdown "https://drive.google.com/uc?id=<PAPER_ID>" \
  -O "${SCRATCH}/<name_slug>_paper.pdf"```

Convert the first page to JPEG using PyMuPDF (available as `fitz`):

```python
import fitz

SCRATCH = "/private/tmp/claude-502/-Users-prof-biu-dev-ucla-hci-github-io/4aaee75b-aadb-4741-8d52-5c00fefebf94/scratchpad"
doc = fitz.open(f"{SCRATCH}/<name_slug>_paper.pdf")
page = doc[0]
pix = page.get_pixmap(matrix=fitz.Matrix(2, 2))  # 2x scale ≈ 150 dpi
pix.save(f"assets/<thumbnail_filename>")
print("Saved assets/<thumbnail_filename>")
```

## Step 5 — Video → compressed, self-hosted in `assets/media/<name_slug>/`

New projects host video and images in the repo (served by GitHub Pages) instead of Vimeo/Flickr.
Download the original video to the scratchpad (gdown, or the local Drive copy — see Notes), then:

```bash
M="assets/media/<name_slug>"; mkdir -p "$M"
ffmpeg -v error -y -i "<downloaded video>" -vf scale=-2:720 -c:v libx264 -crf 26 -preset slow \
  -c:a aac -b:a 96k -movflags +faststart "$M/<name_slug>.mp4"
ffmpeg -v error -y -ss 5 -i "$M/<name_slug>.mp4" -frames:v 1 -q:v 4 "$M/poster.jpg"
ls -la "$M"
```

Report the compressed size. GitHub rejects files over 100 MB; if the mp4 is over ~25 MB, tell the
user and suggest a higher CRF (28–30) before committing — every committed file stays in git history.

## Step 6 — Images → WebP, self-hosted in `assets/media/<name_slug>/`

The Images upload is a zip, a single file, or a Drive folder. Get the images into the scratchpad
(unzip if needed), then convert each to WebP, 1600 px wide max:

```bash
for f in <image files>; do
  cwebp -quiet -q 80 -resize 1600 0 "$f" -o "$M/$(basename "${f%.*}").webp"
done
```

Keep the submitted file names: the slideshow caption is the file name minus any leading `NN_`
and with `_` → space (e.g. `03_HALO_stage1-2_clusters.webp` → "HALO stage1-2 clusters").
Order the `images:` list by file name.

## Step 7 — Convert BibTeX to HTML

Apply the same transforms as `fixbibtex.py`:

```python
def bibtex_to_html(raw):
    return (raw
        .replace('\n', '<br>')
        .replace('\t', '&nbsp; &nbsp; &nbsp; &nbsp;')
        .replace('  ', '&nbsp; &nbsp; &nbsp; &nbsp;')
        .replace('\&', '&amp;'))
```

## Step 8 — Build the authors list

Split the `Authors` field on newlines; each non-empty line is one author entry.

## Step 9 — Build a plain-text citation

Construct a readable citation from available fields (authors, title, publication, year from timestamp). Match the style of nearby entries in data.yml (e.g., "Author1, Author2, and Author3. Year. Title. In Proceedings of ...").

## Step 10 — Insert entry into data.yml

Read `data.yml` with PyYAML, prepend the new entry to `data['projects']`, then write back. Use `ruamel.yaml` if available for round-trip fidelity, otherwise use `yaml.dump` with these options:

```python
import yaml

with open('data.yml') as f:
    data = yaml.safe_load(f)

new_entry = {
    'name': row['Name'],
    'title': row['Title'],
    'authors': [a.strip() for a in row['Authors'].splitlines() if a.strip()],
    'pubs': row['Publication'],
    'img': img_filename,
    'abstract': row['Abstract'],
    'thumbnail': thumbnail_filename,
    'paperUrl': row.get('arXiv link') or 'TODO_ADD_PAPER_URL',
    'bibtex': bibtex_html,
    'citation': citation_text,
    # Self-hosted media (Steps 5–6); paths are site-relative or full URLs:
    'videoFile': f'assets/media/{name_slug}/{name_slug}.mp4',
    'videoPoster': f'assets/media/{name_slug}/poster.jpg',
    'images': sorted(f'assets/media/{name_slug}/{f}' for f in webp_files),
}

data['projects'].insert(0, new_entry)

with open('data.yml', 'w') as f:
    yaml.dump(data, f, allow_unicode=True, default_flow_style=False, sort_keys=False)
```

**Important**: After writing, visually verify the new entry at the top of `projects:` in data.yml looks correct and matches the style of adjacent entries (quoting, indentation). Fix any formatting issues with Edit.

## Step 11 — Report

After completing all steps, tell the user:

1. Which files were saved to `assets/`: thumbnail image, paper snapshot
2. What was saved to `assets/media/<name_slug>/` and its total size (`du -sh`)
3. Run `python3 build.py`, open `index.html#<slug>` locally, and confirm the video plays and the
   slideshow steps through. Note: `python3 -m http.server` ignores Range requests, so seeking
   fails locally; GitHub Pages supports them (returns 206).
4. Which fields in the new data.yml entry still need manual completion:
   - `citation` (if auto-generated, confirm it's correct)
   - `paperUrl` (if no arXiv/DOI link was in the CSV)

## Notes

- If any Download step fails (auth wall, large file), note it and continue with the rest — don't abort.
- Form uploads are usually not link-shared, so gdown fails. They sync locally under
  `~/Library/CloudStorage/GoogleDrive-xac@g.ucla.edu/My Drive/research/_meta/Meta data and data of your research project (File responses)/`
  in subfolders `Thumbnail image`, `Paper`, `Full video`, `Images` (each `… (File responses)`), named `<original> - <submitter>.<ext>`. Copy from there.
- The live form responses are in the Google Sheet `1YvIXjA-bhpoYuP50ym3PbDC6GHPJm_FVRMOUb4KOAjY` (tab "Form Responses 1"); `zandbox/submitted-data.csv` is a stale export.
- If `video` or `images` fields are empty in the submission, omit the corresponding fields from the data.yml entry rather than adding TODO placeholders.
- Older projects still use `video`/`videoSite` (Vimeo) and `albumEmbedCode` (Flickr); `build.py` falls back to those when `videoFile`/`images` are absent.
- The `img` field is the project card icon shown on the homepage; `thumbnail` is a screenshot of the paper's first page shown in the project detail view.
- Keep the data.yml entry order consistent with existing entries (all string values quoted if they contain colons or special chars).
