# LLM Screenshot Renaming

Plan for having a local LLM look at new screenshots and give them descriptive filenames, falling back to the current naming scheme when no LLM is available.

## Goal

`scripts/rename-screenshot.sh` currently renames new screenshots to `YYYY-MM-DD-screenshot_<epoch>.<ext>`. Keep the `YYYY-MM-DD-` prefix and replace `screenshot_<epoch>` with a short slug describing the content:

- With LLM: `2026-12-01-github-pr-review-comments.png`
- Fallback: `2026-12-01-screenshot_1764600000.png` (current behaviour)

## Model Choice

Use [Ollama](https://ollama.com) running locally with a small vision model (e.g. `qwen2.5vl:3b`) rather than a cloud API:

- **Privacy:** screenshots often contain sensitive content (Slack, customer data, credentials) and should not leave the machine.
- **No secrets:** Folder Actions run with a minimal environment, so an `ANTHROPIC_API_KEY` exported in `zshrc` isn't visible to the script.
- **Easy fallback:** availability is just whether a request to `localhost:11434` succeeds.

## Implementation

### `describe_screenshot` helper

Add to `scripts/rename-screenshot.sh`:

```bash
# Folder Actions run with a minimal PATH
export PATH="/opt/homebrew/bin:$PATH"

OLLAMA_URL="http://localhost:11434/api/generate"
OLLAMA_MODEL="qwen2.5vl:3b"
PROMPT="Describe this screenshot in 3-6 words for use as a filename. Reply with only the words."

# Prints a kebab-case slug describing the image, or nothing on failure
describe_screenshot() {
  local img="$1"
  command -v jq >/dev/null || return 1

  local tmp
  tmp=$(mktemp -d) || return 1

  # Downscale so the request is small and inference is fast
  sips -Z 1024 "$img" --out "$tmp/small.png" >/dev/null 2>&1 || { rm -rf "$tmp"; return 1; }
  base64 -i "$tmp/small.png" > "$tmp/img.b64"

  jq -n --arg model "$OLLAMA_MODEL" --arg prompt "$PROMPT" --rawfile img "$tmp/img.b64" \
    '{model: $model, prompt: $prompt, images: [$img], stream: false}' \
    | curl -sf --max-time 30 "$OLLAMA_URL" -d @- \
    | jq -r '.response // empty' \
    | tr '[:upper:]' '[:lower:]' \
    | tr -cs 'a-z0-9' '-' \
    | sed 's/^-*//; s/-*$//' \
    | cut -c1-60

  rm -rf "$tmp"
}
```

### Rename loop

Replace the `newname=` line with:

```bash
  slug=$(describe_screenshot "$f")
  if [ -n "$slug" ] && [ ! -e "$dir/${datestamp}-${slug}.${ext}" ]; then
    newname="${datestamp}-${slug}.${ext}"
  else
    newname="${datestamp}-screenshot_${epoch}.${ext}"
  fi
```

### How failures are handled

- **Fallback:** `curl -sf` fails if Ollama isn't running, `--max-time` caps a slow model, and an empty or junk reply becomes an empty slug. Each case falls back to the current naming.
- **Unsafe names:** the slug is cleaned down to `[a-z0-9-]` and capped at 60 characters, so model output can't produce a broken filename.
- **Name clashes:** if the slug name already exists, the timestamped name is used instead.
- **No re-trigger loops:** renamed files no longer match `^Screenshot `, so the existing pattern guard stops the Folder Action from processing them again.
- **Large images:** the image is downscaled with `sips` and passed via `--rawfile` instead of `--arg`, which avoids `ARG_MAX` limits on large Retina screenshots.

## Setup Changes

- Add `ollama` (and `jq`, if not already installed elsewhere) to `config/dev-tools.json`.
- Run Ollama as a background service with `brew services start ollama`.
- Pull the model once with `ollama pull qwen2.5vl:3b`.
- Consider adding the service start and model pull to `macos_screenshot` in `lib/commands/macos.sh` or a new `dev` step.

## Trade-offs

- **Delay:** the file keeps its default name for a few seconds before the rename. Inference on Apple Silicon usually takes 2–10 seconds.
- **Cloud alternative:** `claude -p` or the Anthropic API would give better descriptions, but the script would need credentials passed explicitly (e.g. Keychain via `security find-generic-password`), and screenshots would leave the machine. Check with #help-security before sending work screenshots to an outside service.
