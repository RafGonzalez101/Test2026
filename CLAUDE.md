# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Design Portfolio 2027** is a static site. There is no build step, package manager, framework, or backend.

## Development

```bash
python3 serve.py                     # serve on http://127.0.0.1:8123 (root-relative)
```

`serve.py` is a minimal static server (it passes the script's own directory to `SimpleHTTPRequestHandler` so it works without relying on the process CWD). `.claude/launch.json` points the Claude Code preview tool at this script. There is no lint, test, or build command.
