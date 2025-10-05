# Pre‑Crawl Snapshot (Minimal)

**Goal:** Given a URL, capture a reproducible snapshot *before* extraction: record **HAR**, save **rendered DOM**, and take **scroll screenshots**.

## Outputs
```
run-YYYYmmddTHHMMSSZ/
  dom.html
  site.har
  screenshots/
    0001.png
    0002.png
  meta.json
```

## Core Steps
1) Launch Chromium context **with HAR recording**.  
2) Navigate → wait `networkidle`.  
3) Screenshot above-the-fold.  
4) Scroll by viewport; after each scroll: wait idle → screenshot; stop when height stops growing or max steps reached.  
5) Save `dom.html` and `meta.json` and close.

## Reference (Playwright / Python)
```python
from pathlib import Path
import json, time
from playwright.sync_api import sync_playwright

def capture(url, out="output", max_scrolls=25, idle_ms=1000, viewport=(1280, 2000)):
    ts = time.strftime("%Y-%m-%dT%H-%M-%SZ", time.gmtime())
    host = url.split("//")[-1].split("/")[0].replace(":", "_")
    run = Path(out) / f"run-{ts}-{host}"
    shots = run / "screenshots"
    shots.mkdir(parents=True, exist_ok=True)

    meta = {"url": url, "startedAt": ts, "viewport": {"w": viewport[0], "h": viewport[1]}, "scrollSteps": 0}
    with sync_playwright() as p:
        browser = p.chromium.launch()
        ctx = browser.new_context(
            viewport={"width": viewport[0], "height": viewport[1]},
            record_har_path=str(run / "site.har"),
            record_har_content="embed"
        )
        page = ctx.new_page()
        page.goto(url, wait_until="load")
        page.wait_for_load_state("networkidle")
        page.screenshot(path=str(shots / "0001.png"))

        last_h = page.evaluate("document.body.scrollHeight")
        for i in range(2, max_scrolls + 2):
            page.evaluate("window.scrollBy(0, window.innerHeight)")
            page.wait_for_timeout(idle_ms)
            page.wait_for_load_state("networkidle")
            page.screenshot(path=str(shots / f"{i:04d}.png"))
            h = page.evaluate("document.body.scrollHeight")
            if h <= last_h: break
            last_h = h
            meta["scrollSteps"] = i - 1

        (run / "dom.html").write_text(page.content(), encoding="utf-8")
        meta["finishedAt"] = time.strftime("%Y-%m-%dT%H-%M-%SZ", time.gmtime())
        (run / "meta.json").write_text(json.dumps(meta, indent=2), encoding="utf-8")
        ctx.close(); browser.close()

# Example:
# capture("https://www.nytimes.com", "output")
```
