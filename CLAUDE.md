# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**BasicFetch** is a web crawling/snapshot tool that captures reproducible snapshots of web pages before extraction. The tool records HAR files, saves rendered DOM, and takes scroll screenshots.

### Core Functionality

The tool performs these steps:
1. Launch Chromium with HAR recording enabled
2. Navigate to URL and wait for `networkidle`
3. Take initial above-the-fold screenshot
4. Auto-scroll by viewport height, waiting for idle state after each scroll
5. Capture screenshot at each scroll position
6. Stop when page height stops growing or max scroll steps reached
7. Save DOM HTML and metadata JSON

### Output Structure

```
run-YYYYmmddTHHMMSSZ/
  dom.html          # Full rendered DOM
  site.har          # Network activity recording
  screenshots/      # Sequential scroll captures
    0001.png
    0002.png
    ...
  meta.json         # Metadata (URL, timestamps, viewport, scroll count)
```

## Development Status

Currently contains only specification/reference implementation in README.md. No actual implementation exists yet.

## Reference Implementation

The README.md contains a Python reference implementation using Playwright that demonstrates:
- HAR recording with embedded content (`record_har_content="embed"`)
- Network idle detection (`wait_for_load_state("networkidle")`)
- Auto-scrolling with height detection to handle infinite scroll
- Sequential screenshot capture
- Metadata tracking (timestamps, viewport dimensions, scroll steps)

Default parameters:
- Viewport: 1280x2000
- Max scrolls: 25
- Idle timeout: 1000ms
- Output directory: "output/"

## Future Implementation Notes

When implementing this tool:
- Consider language/framework choice (Python/Playwright is reference, but could use Node.js, TypeScript, etc.)
- Ensure HAR content is embedded to capture full network activity
- Handle edge cases: infinite scroll, dynamic content, lazy loading
- Consider adding configurability for viewport sizes, timeouts, and scroll limits
- May need rate limiting or politeness delays for production use
