# Instructions for AI agents working on this tap

- Each formula lives in `Formula/<name>.rb` and installs a tagged release of its tool.
- For a new release: update `url` and `sha256` (from the release's `.tar.gz`), update
  the Python `resource` blocks if the tool's dependencies changed, then check with
  `brew install --build-from-source`, `brew test` and `brew audit --formula` before
  pushing.
- Never commit tokens or personal details.
